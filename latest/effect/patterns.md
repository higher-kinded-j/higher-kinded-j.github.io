# Effect Path Cookbook

_Recipes for a service that already returns Paths, each one tested code from the order service._

## Find your recipe {#quick-reference}

| You want to | Recipe |
|---|---|
| Check a request whose parts have parts, and name every fault by its path | [A nested request](#nested-validation) |
| Turn a repository's "nothing found" into an error the caller can act on | [From repository to service](#repository-pattern) |
| Ask a second source when the first fails, and report each failure | [Fallback sources](#service-with-fallbacks) |
| Say which step failed, without losing the error that stopped it | [Error enrichment](#error-enrichment) |
| Carry on with a default, and leave a record that you did | [Recovery with logging](#recovery-with-logging) |
| Answer a caller that expects an `Optional` or an exception | [Leaving Paths at the edge](#exposing-to-non-path-consumers) |
| Test a method that returns a Path | [Testing](#testing-patterns) |

For these jobs, the recipe is on the page that teaches them:

| You want to | Go to |
|---|---|
| Check one request's fields, and keep every error | [ValidationPath](path_validation.md#in-use) |
| Chain calls that each need the last one's answer | [Capstone: Placing an Order](capstone.md#the-method) |
| Open a resource and be sure it is closed | [IOPath: Resource Management](path_io.md#resource-management) |
| Describe work now and run it later | [IOPath](path_io.md#in-use) |
| Make independent calls at the same time | [Parallel Composition](composition.md#parallel-composition) |
| Try a failed call again | [Retry on a Path](../resilience/retry.md#path-native-retry) |
| Try again, then ask a backup, then use a default | [Resilience Patterns](advanced_topics.md#resilience-patterns) |
| Stop calling a service that is down | [A Breaker on a Path](../resilience/circuit_breaker.md#path-native-circuit-breakers) |
| Put code that throws, or returns an `Optional` or a future, on a Path | [Coming from `try`/`catch`, `Optional` and `CompletableFuture`](migration_cookbook.md) |
| See the mistakes others make | [Common mistakes](composition.md#common-mistakes), and [Convert at boundaries](conversions.md#convert-at-boundaries) |

---

<!-- source: Hunter S. Thompson, "Fear and Loathing at the Super Bowl", Rolling Stone 155, 28 February 1974; collected in The Great Shark Hunt -->
> *"When the going gets weird, the weird turn pro."*
>
> — Hunter S. Thompson, "Fear and Loathing at the Super Bowl", *The Great Shark Hunt*

Every service gets weird in time: a form inside a form, a rate service that is down on a Monday, a caller that will only take an exception. These recipes are for those days.

~~~admonish example title="See Example Code"
**The code on this page is [CookbookBook.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/book/effect/cookbook/CookbookBook.java) and its [CookbookBookTest.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/example/book/effect/cookbook/CookbookBookTest.java).**
~~~

The recipes use these imports:

<!-- verify -->
```java
import org.higherkindedj.hkt.effect.EitherPath;
import org.higherkindedj.hkt.effect.IOPath;
import org.higherkindedj.hkt.effect.Path;
import org.higherkindedj.hkt.effect.TryPath;
import org.higherkindedj.hkt.effect.ValidationPath;
import org.higherkindedj.hkt.either.Either;
import org.higherkindedj.hkt.nonemptylist.NonEmptyList;
import org.higherkindedj.hkt.trymonad.Try;
import org.higherkindedj.hkt.validated.FieldError;
import org.higherkindedj.hkt.validated.Validated;
```

---

## A nested request {#nested-validation}

A checkout form holds a buyer and an address, and each has fields of its own:

```java
  record BuyerForm(String name, String email) {}

  record AddressForm(String street, String city, String postcode) {}

  record CheckoutForm(BuyerForm buyer, AddressForm deliverTo) {}

  /** The same form once every part of it has passed its check. */
  record Checkout(Customer buyer, Address deliverTo) {}

```

Give each part a method that checks it, and put the parts together the way the form does. A part the client left out arrives as `null`, so each method refuses that first:

```java
  static ValidationPath<NonEmptyList<FieldError>, Checkout> checkout(CheckoutForm form) {
    return Path.fields()
        .field("buyer", buyer(form.buyer()))
        .field("deliverTo", address(form.deliverTo()))
        .apply(Checkout::new);
  }

  static ValidationPath<NonEmptyList<FieldError>, Customer> buyer(BuyerForm form) {
    if (form == null) { // the client left the whole part out
      return Path.invalidNel(FieldError.of("is required"));
    }
    return Path.fields()
        .field("name", required(form.name()))
        .field("email", email(form.email()))
        .apply(Customer::new);
  }

  static ValidationPath<NonEmptyList<FieldError>, Address> address(AddressForm form) {
    if (form == null) {
      return Path.invalidNel(FieldError.of("is required"));
    }
    return Path.fields()
        .field("street", required(form.street()))
        .field("city", required(form.city()))
        .field("postcode", required(form.postcode()))
        .apply(Address::new);
  }

```

Each field's check says only what is wrong, and knows nothing of where it is used. The `Nel` in `validNel` and `invalidNel` is `NonEmptyList`, so a refused form always has a first error:

```java
  static ValidationPath<NonEmptyList<FieldError>, String> required(String raw) {
    return raw == null || raw.isBlank()
        ? Path.invalidNel(FieldError.of("is required"))
        : Path.validNel(raw);
  }

  static ValidationPath<NonEmptyList<FieldError>, EmailAddress> email(String raw) {
    return raw != null && raw.contains("@")
        ? Path.validNel(new EmailAddress(raw))
        : Path.invalidNel(FieldError.of("is not an email address"));
  }

```

`field("buyer", …)` puts `buyer.` in front of every error from inside it. So one run reports faults at any depth, each under the path the client sent:

```java
    CheckoutForm form =
        new CheckoutForm(
            new BuyerForm("Ada", "ada.example.com"), new AddressForm("1 High Street", "York", ""));

    Validated<NonEmptyList<FieldError>, Checkout> refused = checkout(form).run();
    // Invalid(NonEmptyList[buyer.email: is not an email address, deliverTo.postcode: is required])
```

A part the client may leave out becomes an `Optional`, and is still checked when it is there:

```java
  static ValidationPath<NonEmptyList<FieldError>, Optional<Address>> billing(AddressForm form) {
    return form == null ? Path.validNel(Optional.empty()) : address(form).map(Optional::of);
  }

```

`address` can check any address in this way, whatever its field is called. For a part that repeats, such as an order's lines, see [Locating a line](path_validation.md#locating-a-line).

---

## From repository to service {#repository-pattern}

A repository answers "nothing found" with an empty `Optional`. Only the service knows whether that is an error, so it converts the empty `Optional` to one there:

```java
  static EitherPath<OrderError, Order> find(JpaOrders orders, UUID id) {
    return Path.maybe(orders.findById(id)).toEitherPath(OrderError.notFound(id));
  }

  static EitherPath<OrderError, Order> findChangeable(JpaOrders orders, UUID id) {
    return find(orders, id)
        .via(
            order ->
                order.status() == OrderStatus.SHIPPED
                    ? Path.left(OrderError.alreadyShipped(id))
                    : Path.right(order));
  }

```

`findChangeable` starts from `find`, so each rule is written once, and each refusal has a type of its own:

```java
    Either<OrderError, Order> missing = findChangeable(orders, UNKNOWN).run();
    // Left(NotFound[orderId=00000000-0000-0000-0000-000000000009])
    Either<OrderError, Order> shipped = findChangeable(orders, SHIPPED).run();
    // Left(AlreadyShipped[orderId=00000000-0000-0000-0000-000000000002])
```

Leave the repository returning `Optional`. Another caller may treat the same empty answer as good news, such as a check that an order number is free.

---

## Fallback sources {#service-with-fallbacks}

Ask the live rate service, then the stored rate, then use a fixed one. Each failure is worth a warning, even when the next source answers:

```java
  static TryPath<BigDecimal> rate(Rates live, Rates stored, Consumer<String> warn) {
    return ask(live)
        .peekFailure(thrown -> warn.accept("live rate: " + thrown))
        .orElse(() -> ask(stored))
        .peekFailure(thrown -> warn.accept("stored rate: " + thrown))
        .recover(thrown -> FIXED_RATE);
  }

  static TryPath<BigDecimal> ask(Rates rates) {
    return Path.tryPath(Try.attempt(rates::toEuros));
  }

```

`orElse` takes a supplier, so the stored rate is asked for only when the live one fails. With both sources down, `warn` is called twice and the fixed rate is used:

```java
    Try<BigDecimal> fixed = rate(StubRates.down(), StubRates.down(), warn).run();
    // Success(1.15)
```

`peekFailure` sees a failure and leaves it in place. The last `recover` handles every exception, a bug in `Rates` included. Where that matters, [recover only what you expect](migration_cookbook.md#recipe-1-trycatch-to-trypath).

---

## Error enrichment {#error-enrichment}

`PaymentDeclined` says what went wrong, but not which step was running. `mapError` adds the step, and keeps the first error inside the new one. `charge` calls the payment gateway:

```java
  /** Which step failed, for which order, with the error that stopped it still inside. */
  record StepFailed(String step, UUID orderId, OrderError cause) {}

  static <A> EitherPath<StepFailed, A> during(
      String step, UUID orderId, EitherPath<OrderError, A> path) {
    return path.mapError(cause -> new StepFailed(step, orderId, cause));
  }

  static EitherPath<StepFailed, PaymentReceipt> pay(
      JpaOrders orders, PaymentGateway gateway, UUID id) {
    return during("find", id, find(orders, id))
        .via(order -> during("charge", id, charge(gateway, order)));
  }

```

The caller can log the step, and still switch on the cause:

```java
    Either<StepFailed, PaymentReceipt> declined =
        pay(orders, StubGateway.declining("card_expired"), PLACED).run();
    String step = declined.getLeft().step();
    OrderError cause = declined.getLeft().cause();
    // PaymentDeclined[orderId=00000000-0000-0000-0000-000000000001, code=card_expired]
```

~~~admonish warning title="Keep the error, not its text"
Turning the error into a message throws away what the caller needs:

```java
  // The mistake: the text cannot say whether the card was refused or the order was missing
  static EitherPath<String, PaymentReceipt> payFlattened(
      JpaOrders orders, PaymentGateway gateway, UUID id) {
    return find(orders, id)
        .via(order -> charge(gateway, order))
        .mapError(cause -> "payment failed");
  }

```

A refused card and a missing order now give the same `Left`, so no caller can answer one with a 402 and the other with a 404. Write the message at the edge, where the error is shown to someone.
~~~

---

## Recovery with logging {#recovery-with-logging}

`recover` turns a failure into a value, and the failure is then gone. Report it in the same step:

```java
  static <E, A> EitherPath<E, A> orDefault(
      EitherPath<E, A> path, A fallback, String step, Consumer<String> warn) {
    return path.recover(
        error -> {
          warn.accept(step + " failed: " + error + ". Using " + fallback);
          return fallback;
        });
  }

```

The function runs only on a failure, so a success logs nothing. Pass the logger in as a `Consumer<String>`, such as `log::warn`, and a test can collect the warnings in a list.

Use a default only where a wrong answer does little harm. A missing recommendation can become an empty list; a missing price should stay an error.

---

## Leaving Paths at the edge {#exposing-to-non-path-consumers}

Some callers will not take a Path: a framework that expects an `Optional`, or older code that expects an exception. Keep the Path method, and add a thin one beside it:

```java
  // For a caller that expects an Optional: the reason is dropped here, on purpose
  static Optional<Order> findOptional(JpaOrders orders, UUID id) {
    return find(orders, id).toOptionalPath().run();
  }

  // For a caller that expects an exception: it carries the error, not only its text
  static Order getChangeable(JpaOrders orders, UUID id) {
    return findChangeable(orders, id)
        .run()
        .fold(
            error -> {
              throw new OrderRefused(error);
            },
            order -> order);
  }

  static final class OrderRefused extends RuntimeException {
    private final OrderError error;

    OrderRefused(OrderError error) {
      super(error.toString());
      this.error = error;
    }

    OrderError error() {
      return error;
    }
  }

```

`fold` makes both outcomes give an `Order` or throw, so no branch is forgotten. The exception carries the `OrderError`, so an exception handler can still switch on it.

~~~admonish tip title="At the Spring boundary"
A Spring controller needs neither method. It can return the `EitherPath`, and the [starter writes the response](capstone.md#spring-boundary).
~~~

---

## Testing {#testing-patterns}

A method that returns a Path needs no mocks to test its failures, because a failure is a value to compare. The assertions come from [`hkj-test`](../tooling/test_assertions.md) and AssertJ, and the stubs are ordinary classes:

<!-- verify -->
```java
import static org.assertj.core.api.Assertions.assertThat;
import static org.higherkindedj.hkt.assertions.EitherAssert.assertThatEither;
import static org.higherkindedj.hkt.assertions.TryAssert.assertThatTry;
import static org.higherkindedj.hkt.assertions.ValidatedAssert.assertThatValidated;
```

### Test each outcome {#testing-success-and-failure}

In these tests, `orders()` is an in-memory repository. It has two orders, `PLACED` and `SHIPPED`, and none under the id `UNKNOWN`:

```java
  @Test
  @DisplayName("an order that can change is found")
  void findsAnOrderThatCanChange() {
    assertThatEither(findChangeable(orders(), PLACED).run())
        .hasRight(order(PLACED, OrderStatus.NEW));
  }

  @Test
  @DisplayName("a missing order and a shipped one are refused, each for its own reason")
  void refusesAMissingOrShippedOrder() {
    assertThatEither(findChangeable(orders(), UNKNOWN).run()).hasLeft(OrderError.notFound(UNKNOWN));
    assertThatEither(findChangeable(orders(), SHIPPED).run())
        .hasLeft(OrderError.alreadyShipped(SHIPPED));
  }

```

`hasLeft` compares the whole error, so the test also checks which order was refused.

### Test that a failure stops the chain {#testing-error-propagation}

The outcome alone does not show that later steps were skipped. `PaymentGateway` has one method, so a lambda can stand in for it and count its calls:

```java
  @Test
  @DisplayName("a missing order charges no card")
  void chargesNothingForAMissingOrder() {
    AtomicInteger charges = new AtomicInteger();
    PaymentGateway gateway =
        (order, amount) -> {
          charges.incrementAndGet();
          return Either.right(new PaymentReceipt(order.id(), amount, "ch_1"));
        };

    assertThatEither(pay(orders(), gateway, UNKNOWN).run())
        .hasLeft(new StepFailed("find", UNKNOWN, OrderError.notFound(UNKNOWN)));
    assertThat(charges).hasValue(0);
  }

```

### Test every fault in a form {#testing-every-fault}

`hasFieldErrors` takes each error as `path: message`:

```java
    assertThatValidated(checkout(bad).run())
        .hasFieldErrors(
            "buyer.name: is required",
            "buyer.email: is not an email address",
            "deliverTo.street: is required",
            "deliverTo.postcode: is required");
```

### Test a rule over many inputs {#property-based-testing}

An example test covers the cases you thought of. A property states a rule, and [jqwik](https://jqwik.net/) tries it on many combinations of inputs. Here the rule is that an address has one fault for each blank field:

```java
  @Property(tries = 50)
  void reportsOneFaultForEachBlankField(
      @ForAll("fields") String street,
      @ForAll("fields") String city,
      @ForAll("fields") String postcode) {
    long blank = Stream.of(street, city, postcode).filter(String::isBlank).count();

    int faults =
        address(new AddressForm(street, city, postcode)).run().fold(NonEmptyList::size, valid -> 0);

    assertThat(faults).isEqualTo((int) blank);
  }

  @Provide
  Arbitrary<String> fields() {
    return Arbitraries.of("", "  ", "York", "YO1 7HH");
  }
```

### Test a deferred Path {#testing-deferred-effects}

An `IOPath` does nothing until it is run. A test can check that nothing has happened before the run, and that the work is done after it. `runSafe()` gives a `Try`, so an exception is a value here too:

```java
    AtomicInteger asked = new AtomicInteger();
    IOPath<BigDecimal> quote =
        Path.ioCallable(
            () -> {
              asked.incrementAndGet();
              return StubCourier.down().quote(order(PLACED, OrderStatus.NEW));
            });

    assertThat(asked).hasValue(0); // built, and nothing asked

    assertThatTry(quote.runSafe()).isFailure();
    assertThat(asked).hasValue(1); // run, and its exception held
```

~~~admonish tip title="See Also"
- [Composition Patterns](composition.md): `via`, `zipWith` and `recover`, and when to use each
- [Capability Interfaces](capabilities.md): Which Path has which operation
- [Validated Assembly](../monads/validated_assembly.md): `fields()` and `accumulate()` in full
~~~

---

**Previous:** [Coming from try/catch, Optional and CompletableFuture](migration_cookbook.md)
**Next:** [Effects with Optics](focus_integration.md)
