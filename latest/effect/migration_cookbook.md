# Coming from `try`/`catch`, `Optional` and `CompletableFuture`

_Find the Java you have, see the same method on a Path, and read what you gain._

## Which recipe do I need? {#quick-reference-which-recipe-do-i-need}

| You have | You want | Recipe |
|----------------|---------------|--------|
| A `try`/`catch` block | The failure as a value, and the fallback beside the call | [Recipe 1: TryPath](#recipe-1-trycatch-to-trypath) |
| An `Optional.flatMap` chain | The same chain, ready to say why nothing was found | [Recipe 2: MaybePath](#recipe-2-optional-chains-to-maybepath) |
| Nested `if (x != null)` | One flat chain | [Recipe 3: MaybePath](#recipe-3-nested-null-checks-to-maybepath) |
| Nested `CompletableFuture.thenCompose` | The same chain, and a `recover` that is given the real exception | [Recipe 4: CompletableFuturePath](#recipe-4-completablefuture-nesting-to-completablefuturepath) |
| A `List<String> errors` filled by hand | Every error collected for you | [Recipe 5: ValidationPath](#recipe-5-accumulating-validation-errors-to-validationpath) |
| A record rebuilt to change one field | The field named, and the rebuilding done for you | [Recipe 6: FocusPath](#recipe-6-deeply-nested-record-updates-to-focuspath) |

~~~admonish example title="See Example Code"
**The code on this page is [MigrationBook.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/book/effect/migration/MigrationBook.java) and its [MigrationBookTest.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/example/book/effect/migration/MigrationBookTest.java).** The test runs every Before and After on the same inputs, and checks that they give the same answers.
~~~

Each recipe is one job from an order service, written both ways. The Afters use these imports:

<!-- verify -->
```java
import org.higherkindedj.hkt.effect.CompletableFuturePath;
import org.higherkindedj.hkt.effect.EitherPath;
import org.higherkindedj.hkt.effect.Path;
import org.higherkindedj.hkt.effect.TryPath;
import org.higherkindedj.hkt.effect.VTaskPath;
import org.higherkindedj.hkt.effect.ValidationPath;
import org.higherkindedj.hkt.either.Either;
import org.higherkindedj.hkt.expression.ForPath;
import org.higherkindedj.hkt.nonemptylist.NonEmptyList;
import org.higherkindedj.hkt.trymonad.Try;
```

---

## Recipe 1: `try`/`catch` to `TryPath` {#recipe-1-trycatch-to-trypath}

Asking a courier for a quote may throw an `IOException`. When it does, the method uses the standard charge. `handling` works out a small extra charge, and throws on an order with no lines, which is a bug.

### Before

```java
  static BigDecimal deliveryBefore(Courier courier, Order order, Consumer<String> warn) {
    try {
      return courier.quote(order).add(handling(order));
    } catch (IOException unreachable) {
      warn.accept("no quote, using the standard charge");
      return STANDARD_DELIVERY;
    }
  }

```

### After

```java
  static TryPath<BigDecimal> delivery(Courier courier, Order order, Consumer<String> warn) {
    return Path.tryPath(Try.attempt(() -> courier.quote(order)))
        .map(quote -> quote.add(handling(order)))
        .recoverWith(
            thrown -> {
              if (thrown instanceof IOException) {
                warn.accept("no quote, using the standard charge");
                return Path.success(STANDARD_DELIVERY);
              }
              // anything else is a bug, so it stays a failure
              return Path.failure(thrown);
            });
  }

```

```java
    Try<BigDecimal> quoted = delivery(StubCourier.quoting(), order, warn).run();
    // Success(5.50)
    Try<BigDecimal> standard = delivery(StubCourier.down(), order, warn).run();
    // Success(4.99)
```

`courier.quote` throws a checked exception. A lambda passed to `Path.tryOf` cannot throw one. A lambda passed to [`Try.attempt`](../monads/try_monad.md) can, and `Path.tryPath` puts its result on a Path.

**What you gain:** the method returns its failure as a value, so a caller can add a step, or another fallback, without a second `try`. The After is no shorter, so a `try` that nobody builds on can stay as it is. To give the caller an error of your own in place of the exception, see [TryPath → EitherPath](conversions.md#trypath--eitherpath).

~~~admonish warning title="`recover` handles every exception"
The Before catches an `IOException` and lets anything else through. `recover` is given every exception, a bug in a later step included:

```java
    TryPath<BigDecimal> hidden =
        Path.tryPath(Try.attempt(() -> StubCourier.quoting().quote(broken)))
            .map(quote -> quote.add(MigrationBook.handling(broken))) // throws: a bug
            .recover(thrown -> STANDARD_DELIVERY); // handles the bug too

    assertThat(hidden.run()).isEqualTo(Try.success(STANDARD_DELIVERY));
```

So the After uses `recoverWith`, and returns any other exception as a failure.
~~~

A caller that needs the plain number has to say what a bug does. `getOrElse` would hide it behind the default. `fold` can throw it again:

```java
  static BigDecimal deliveryOrThrow(Courier courier, Order order, Consumer<String> warn) {
    return delivery(courier, order, warn)
        .run()
        .fold(
            bug -> {
              throw new IllegalStateException("no delivery charge for order " + order.id(), bug);
            },
            charge -> charge);
  }

```

---

## Recipe 2: `Optional` chains to `MaybePath` {#recipe-2-optional-chains-to-maybepath}

This method finds the price of an item on an order. There may be no such order, and the order may have no such line.

### Before

```java
  static BigDecimal priceBefore(JpaOrders orders, UUID id, String sku) {
    return orders
        .findById(id)
        .flatMap(order -> lineFor(order, sku))
        .map(LineItem::price)
        .orElse(BigDecimal.ZERO);
  }

```

### After

```java
  static BigDecimal price(JpaOrders orders, UUID id, String sku) {
    return Path.maybe(orders.findById(id))
        .via(order -> Path.maybe(lineFor(order, sku)))
        .map(LineItem::price)
        .getOrElse(BigDecimal.ZERO);
  }

```

**What you gain:** a chain this short gains little. `via` is `Optional.flatMap` under the name every Path uses. The gain comes when a caller asks which of the two was missing.

### When the chain needs a typed error {#when-the-chain-needs-a-typed-error}

An `Optional` has nowhere to put a reason. `toEitherPath` gives each empty step its own error, here a variant of the sealed `EditError`, and the steps stay where they are:

```java
  static EitherPath<EditError, BigDecimal> priceOrReason(JpaOrders orders, UUID id, String sku) {
    return Path.maybe(orders.findById(id))
        .toEitherPath(EditError.noSuchOrder(id))
        .via(order -> Path.maybe(lineFor(order, sku)).toEitherPath(EditError.noSuchLine(id, sku)))
        .map(LineItem::price);
  }

```

```java
    Either<EditError, BigDecimal> lamp = priceOrReason(orders, PLACED, "LAMP").run();
    // Right(40.00)
    Either<EditError, BigDecimal> rug = priceOrReason(orders, PLACED, "RUG").run();
    // Left(NoSuchLine[orderId=00000000-0000-0000-0000-000000000001, sku=RUG])
```

---

## Recipe 3: nested null checks to `MaybePath` {#recipe-3-nested-null-checks-to-maybepath}

An older client returns an object. It may be null, and so may the depot and the address inside it:

```java
  /** What an older courier client returns: the depot and its address may be null. */
  record Tracking(@Nullable Depot lastSeen) {}

  record Depot(@Nullable Address address) {}

```

### Before

```java
  static String townBefore(Map<UUID, Tracking> trackings, UUID id) {
    Tracking tracking = trackings.get(id);
    if (tracking != null) {
      Depot depot = tracking.lastSeen();
      if (depot != null) {
        Address address = depot.address();
        if (address != null) {
          return address.city();
        }
      }
    }
    return "not known";
  }

```

### After

```java
  static String town(Map<UUID, Tracking> trackings, UUID id) {
    return Path.maybe(trackings.get(id))
        .map(Tracking::lastSeen)
        .map(Depot::address)
        .map(Address::city)
        .getOrElse("not known");
  }

```

**What you gain:** the checks are gone, and so is the chance of missing one. `Path.maybe` makes a null into `Nothing`, a `map` whose function gives null does the same, and the steps after a `Nothing` are skipped. `Optional.ofNullable` and `Optional.map` do this too, so if the chain ends here, an `Optional` is enough. Use the Path when a later step needs [a typed error](#when-the-chain-needs-a-typed-error).

---

## Recipe 4: nested futures to `CompletableFuturePath` {#recipe-4-completablefuture-nesting-to-completablefuturepath}

A client library returns a future from every call:

```java
  /** The order service's calls, from a client library that returns futures. */
  interface Calls {
    CompletableFuture<Order> find(UUID id);

    CompletableFuture<BigDecimal> quote(Order order);

    CompletableFuture<PaymentReceipt> charge(Order order, BigDecimal amount);
  }

```

The order's total needs the order and the courier's quote, and uses the standard charge if the courier fails. `goods` adds up the order's lines.

### Before

```java
  static CompletableFuture<BigDecimal> totalBefore(Calls calls, UUID id) {
    return calls
        .find(id)
        .thenCompose(
            order ->
                calls
                    .quote(order)
                    .exceptionally(thrown -> STANDARD_DELIVERY)
                    .thenApply(delivery -> goods(order).add(delivery)));
  }

```

### After

```java
  static CompletableFuturePath<BigDecimal> total(Calls calls, UUID id) {
    return Path.future(calls.find(id)).via(order -> withDelivery(calls, order));
  }

  static CompletableFuturePath<BigDecimal> withDelivery(Calls calls, Order order) {
    return Path.future(calls.quote(order))
        .recover(thrown -> STANDARD_DELIVERY)
        .map(delivery -> goods(order).add(delivery));
  }

```

**What you gain:** the same method names as every other Path, and a `recover` that is given the exception itself. `exceptionally` is often given a `CompletionException` wrapped round it, depending on which stage failed. `run()` gives the `CompletableFuture` back to a caller that needs one. [CompletableFuture](../monads/cf_monad.md#on-a-completablefuturepath) shows `withTimeout`, `parZipWith` and `toEitherPath()`. To make two independent calls at the same time, see [Parallel Composition](composition.md#parallel-composition).

One answer differs. A Path takes a `null` answer as a failure, so if the courier answers `null` the After uses the standard charge. The Before throws a `NullPointerException`.

### When a later step needs two earlier answers {#when-a-later-step-needs-two-earlier-answers}

The charge needs the order and the quote, so each step nests inside the one before, and a `CompletableFuturePath` would nest in the same way:

```java
  record Paid(Order order, BigDecimal delivery, PaymentReceipt receipt) {}

  static CompletableFuture<Paid> payBefore(Calls calls, UUID id) {
    return calls
        .find(id)
        .thenCompose(
            order ->
                calls
                    .quote(order)
                    .thenCompose(
                        delivery ->
                            calls
                                .charge(order, goods(order).add(delivery))
                                .thenApply(receipt -> new Paid(order, delivery, receipt))));
  }

```

A [`ForPath`](forpath_comprehension.md) keeps every earlier answer in reach, so the steps stay level. It takes no `CompletableFuturePath`, so a [`VTaskPath`](path_vtask.md) waits for each future:

```java
  static VTaskPath<Paid> pay(Calls calls, UUID id) {
    return ForPath.from(waitFor(() -> calls.find(id)))
        .from(order -> waitFor(() -> calls.quote(order)))
        .from(
            // a tuple of the two answers so far: the order, then the quote
            bound -> {
              BigDecimal amount = goods(bound._1()).add(bound._2());
              return waitFor(() -> calls.charge(bound._1(), amount));
            })
        .yield(Paid::new);
  }

  // get() can be interrupted, so a timeout on the path ends on time. join() cannot
  static <A> VTaskPath<A> waitFor(Supplier<CompletableFuture<A>> call) {
    return Path.vtask(
        () -> {
          try {
            return call.get().get();
          } catch (ExecutionException failed) {
            switch (failed.getCause()) { // what the call threw
              case Exception thrown -> throw thrown;
              case Error error -> throw error;
              case null, default -> throw failed;
            }
          }
        });
  }

```

The caller chooses the thread that waits. `pay(calls, id).runAsync()` waits on a virtual thread, which is cheap to block, and gives a future back. `unsafeRun()` waits on the thread that calls it. A failed call arrives as it does in the Before, because `waitFor` takes what the call threw out of the `ExecutionException` that `get()` throws.

A time limit then goes on the whole path:

```java
  static VTaskPath<Paid> payWithin(Calls calls, UUID id, Duration limit) {
    return pay(calls, id).withTimeout(limit);
  }

```

~~~admonish warning title="The limit ends the wait, not the call"
At the limit the path fails with a `TimeoutException`, and the call behind the future goes on. If that call is the charge, the card may still be charged. So do not [retry](../resilience/combined.md) a payment that timed out, unless it carries an idempotency key.
~~~

A future with nothing to return, such as a `CompletableFuture<Void>`, completes with `null`, and a Path refuses that. Turn the `null` into a `Unit` first, with `future.thenApply(done -> Unit.INSTANCE)`.

~~~admonish warning title="A future has already started, and a `VTaskPath` has not"
A method that returns a future has already begun its work. A `VTaskPath` does nothing until it is run, and does it again on each run:

```java
    CompletableFuture<Paid> begun = payBefore(calls, PLACED);
    assertThat(calls.charges).hasValue(1); // charged, and nobody has asked

    VTaskPath<Paid> described = pay(calls, PLACED);
    assertThat(calls.charges).hasValue(1); // nothing more has been charged

    described.runAsync().join(); // runs it, and waits, on a virtual thread
    assertThat(calls.charges).hasValue(2);
```
~~~

---

## Recipe 5: a list of errors to `ValidationPath` {#recipe-5-accumulating-validation-errors-to-validationpath}

A form has three fields, and the customer should hear of every fault at once.

### Before

```java
  record BuyerForm(String name, String email, int quantity) {}

  record Buyer(Customer customer, int quantity) {}

  static Buyer buyerBefore(BuyerForm form) {
    List<String> errors = new ArrayList<>();
    if (form.name().isBlank()) {
      errors.add("a name is required");
    }
    if (!form.email().contains("@")) {
      errors.add("the email address needs an @");
    }
    if (form.quantity() < 1) {
      errors.add("the quantity must be at least 1");
    }
    if (!errors.isEmpty()) {
      throw new IllegalArgumentException(String.join("; ", errors));
    }
    return new Buyer(new Customer(form.name(), new EmailAddress(form.email())), form.quantity());
  }

```

### After

```java
  static ValidationPath<NonEmptyList<String>, String> name(String raw) {
    return raw.isBlank() ? Path.invalidNel("a name is required") : Path.validNel(raw);
  }

  static ValidationPath<NonEmptyList<String>, EmailAddress> email(String raw) {
    return raw.contains("@")
        ? Path.validNel(new EmailAddress(raw))
        : Path.invalidNel("the email address needs an @");
  }

  static ValidationPath<NonEmptyList<String>, Integer> quantity(int raw) {
    return raw < 1 ? Path.invalidNel("the quantity must be at least 1") : Path.validNel(raw);
  }

  // All three run, and every error is kept
  static ValidationPath<NonEmptyList<String>, Buyer> buyer(BuyerForm form) {
    return name(form.name())
        .zipWith3Accum(
            email(form.email()),
            quantity(form.quantity()),
            (name, email, quantity) -> new Buyer(new Customer(name, email), quantity));
  }

```

**What you gain:** each check is a method you can test and use again, and no `if` can forget to add its error. The After builds the `Buyer` only when all three checks have passed.

The `Nel` in `validNel` and `invalidNel` is `NonEmptyList`, so a refused form always has a first error. The errors here are plain text, to match the Before. [ValidationPath](path_validation.md) puts each error under its field, for up to sixteen fields. To go on to steps that need the `Buyer`, [convert to an `EitherPath`](conversions.md#eitherpath--validationpath).

---

## Recipe 6: nested record updates to `FocusPath` {#recipe-6-deeply-nested-record-updates-to-focuspath}

This method corrects the email address on an order. The address sits two records down, and records are immutable, so every record round it is rebuilt.

### Before

```java
  static Order readdressedBefore(Order order, String address) {
    Customer customer = order.customer();
    Customer changed = new Customer(customer.name(), new EmailAddress(address));
    return new Order(
        order.id(), changed, order.lines(), order.placedAt(), order.currency(), order.status());
  }

```

### After

`@GenerateFocus` on each record generates `OrderFocus` and its paths:

```java
  static Order readdressed(Order order, String address) {
    return OrderFocus.customer().email().value().set(address, order);
  }

```

**What you gain:** the code names the field, and the path rebuilds the records round it. A field added to `Order` or `Customer` changes nothing here. [Focus DSL](../optics/focus_dsl.md) has the rest.

### Combining with an Effect Path {#combining-with-effect-path}

Where the order may be missing and the new address may be refused, set the field in the step that has both:

```java
  static EitherPath<EditError, Order> readdress(JpaOrders orders, UUID id, String address) {
    return Path.maybe(orders.findById(id))
        .toEitherPath(EditError.noSuchOrder(id))
        .via(order -> checkEmail(address).map(valid -> readdressed(order, valid)));
  }

  static EitherPath<EditError, String> checkEmail(String address) {
    return address.contains("@") ? Path.right(address) : Path.left(EditError.badEmail(address));
  }

```

[Effects with Optics](focus_integration.md) reaches into a value that is already inside a Path.

~~~admonish tip title="See Also"
- [Path Types Overview](path_types.md): Which Path fits the job in front of you
- [Cookbook](patterns.md): Recipes for a service that already returns Paths
- [Cheat Sheet](../cheatsheet.md): Every Path type's operators on one page
~~~

---

**Previous:** [Composition Patterns](composition.md)
**Next:** [Cookbook](patterns.md)
