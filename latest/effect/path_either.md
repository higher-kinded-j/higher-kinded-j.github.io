<!-- description: Return a typed error from a chain of Java steps with EitherPath: the first error stops the chain, and mapError turns another system's error into your own. -->

# EitherPath

_A chain of steps that stops at the first typed error._

~~~admonish abstract title="EitherPath at a glance"
| | |
|---|---|
| **Holds** | an `Either<E, A>`: a `Right` with the value, or a `Left` with an error of type `E` |
| **Replaces** | a method that throws a checked exception, and the `try`/`catch` its caller writes |
| **Fails with** | the first error a step gives; the steps after it are skipped |
| **Runs when** | at once, on the thread that builds the chain: see [When Does It Run, and Where?](path_types.md#when-does-it-run) |
| **Type page** | [Either](../monads/either_monad.md) |
| **Choose it when** | a caller must know which error stopped the work. For every error at once, choose [ValidationPath](path_validation.md); [Path Types Overview](path_types.md) compares the rest |
~~~

~~~admonish info title="What You'll Learn"
- Chain steps that can each fail with a typed error
- Turn another system's error into your own with `mapError`
- Recover from an error with a value, or with another Path
- Say when an `EitherPath`'s steps run
- Wrap an `Either` in an `EitherPath`, and take it back
~~~

~~~admonish example title="See Example Code"
**The code on this page is [EitherPathBook.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/book/effect/either/EitherPathBook.java) and its [EitherPathBookTest.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/example/book/effect/either/EitherPathBookTest.java)** - the page includes them directly, so they are compiled and tested with the library. Longer programs: [ErrorHandlingExample.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/effect/ErrorHandlingExample.java), [EitherPathBimapExample.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/effect/EitherPathBimapExample.java) and [ServiceLayerExample.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/effect/ServiceLayerExample.java).
~~~

## In use: paying for an order {#in-use}

The order service's pay step finds the order, refuses one that has shipped, and charges the payment gateway.

The page's code needs three imports from the library:

<!-- verify -->
```java
import org.higherkindedj.hkt.effect.EitherPath;
import org.higherkindedj.hkt.effect.Path;
import org.higherkindedj.hkt.either.Either;
```

Three things can go wrong, and the caller needs to know which:

```java
  static EitherPath<OrderError, PaymentReceipt> pay(
      JpaOrders orders, PaymentGateway gateway, UUID id) {
    return find(orders, id)
        .via(EitherPathBook::requireNotShipped)
        .via(order -> charge(gateway, order));
  }

  static EitherPath<OrderError, Order> find(JpaOrders orders, UUID id) {
    return Path.maybe(orders.findById(id)).toEitherPath(OrderError.notFound(id));
  }

  static EitherPath<OrderError, Order> requireNotShipped(Order order) {
    return order.status() == OrderStatus.SHIPPED
        ? Path.left(OrderError.alreadyShipped(order.id()))
        : Path.right(order);
  }

  // The gateway answers with its own refusal: mapError turns it into the service's error
  static EitherPath<OrderError, PaymentReceipt> charge(PaymentGateway gateway, Order order) {
    return Path.either(gateway.charge(order, total(order)))
        .mapError(refused -> CheckoutError.paymentDeclined(order.id(), refused.code()));
  }

```

`OrderError` is the service's sealed error type, and every step of `pay` fails with it. The gateway does not know that type. It answers with an `Either<GatewayDeclined, PaymentReceipt>`, so `charge` wraps the answer with `Path.either`, and `mapError` turns the gateway's refusal into the service's `PaymentDeclined`. That is the place for `mapError`: at the edge, where another system's error enters your code.

~~~admonish note title="`OrderError` so far"
`NotFound` and `AlreadyShipped` came with the Quickstart. This page adds `PaymentDeclined` here and `PaymentUnavailable` under [the fine print](#the-fine-print), grouped as `CheckoutError`, so a `switch` that does not care which can handle both in one arm.
~~~

Here is the step for an order that can be paid, a card the gateway refuses, and an order that has shipped:

```java
    Either<OrderError, PaymentReceipt> paid = pay(orders, gateway, PLACED).run();
    // Right(PaymentReceipt[orderId=00000000-0000-0000-0000-000000000001, amount=40.00,
    //   reference=ch_00000000])
    Either<OrderError, PaymentReceipt> declined = pay(orders, refusing, PLACED).run();
    // Left(PaymentDeclined[orderId=00000000-0000-0000-0000-000000000001,
    //   code=insufficient_funds])
    Either<OrderError, PaymentReceipt> shipped = pay(orders, gateway, SHIPPED).run();
    // Left(AlreadyShipped[orderId=00000000-0000-0000-0000-000000000002])
```

A test draws the third run by running `pay`'s three steps on the shipped order. Each line is a step with the track its value left on: a double line for success, a single line for failure.

<pre class="hkj-railway-diagram" role="img" aria-label="The pay step for an order that has shipped. Find leaves the order on the success track as a Right. requireNotShipped moves to the failure track with a Left holding AlreadyShipped. Charge is skipped.">
find               <span class="hkj-rail-ok">══● Right(Order)</span>
requireNotShipped  <span class="hkj-rail-err">──● Left(AlreadyShipped)</span>
charge             <span class="hkj-rail-err">──  skipped</span></pre>

In words: the rule refused the order, so the gateway was never asked.

`EitherPath` is an *eager* carrier: by the time you hold one, its steps have run. `run()` hands over the `Either` and runs nothing:

```java
    EitherPath<OrderError, PaymentReceipt> paid =
        EitherPathBook.find(orders, PLACED).via(order -> EitherPathBook.charge(gateway, order));

    // Nothing has called run(), and the via step has charged the card
    assertThat(gateway.charges()).isEqualTo(1);

    paid.run();
    assertThat(gateway.charges()).isEqualTo(1);
```

[When Does It Run, and Where?](path_types.md#when-does-it-run) sets this beside the Paths that wait to be run.

~~~admonish tip title="At the Spring boundary"
With the [Spring Boot starter](../spring/spring_boot_integration.md), a controller method returns the `EitherPath` as it is: a `Right` becomes the response body, and a `Left` becomes an error response with the status its error type maps to.
~~~

~~~admonish tip title="You can ship now"
`Path.either` to wrap a result, `via` to chain a step that can fail, and `mapError` at each edge are enough to write a service method whose caller can tell every failure apart. The rest of the page lists the other operations, then the fine print.
~~~

~~~admonish question title="Checkpoint: when is the card charged?" id="check-eitherpath-charged-when"
A method builds `Path.either(gateway.charge(order, amount))` and returns the path. Nothing has called `run()` on it yet. Has the card been charged?
~~~

~~~admonish success title="Answer and why" collapsible=true id="check-eitherpath-charged-when-answer"
**Yes, once.** An `EitherPath` is eager: it holds a result that already exists, so the charge had to happen to build it. Calling `run()` twice charges nothing more. `EitherPathBookTest` holds this. Where this lives: [In use](#in-use).

```java
    EitherPath<GatewayDeclined, PaymentReceipt> charge =
        Path.either(gateway.charge(order, total(order)));

    // Nothing has called run(), and the gateway has been charged once
    assertThat(gateway.charges()).isEqualTo(1);

    charge.run();
    charge.run();
    assertThat(gateway.charges()).isEqualTo(1);
```
~~~

~~~admonish question title="Checkpoint: which error, and what ran?" id="check-eitherpath-first-error"
`pay` is called with an id that no order has. Which error does `run()` give? How many times do `requireNotShipped` and the gateway run?
~~~

~~~admonish success title="Answer and why" collapsible=true id="check-eitherpath-first-error-answer"
**`NotFound`, and neither runs.** The first step gave the error, so both `via` steps were skipped: the error is the first one a step gives, never a later one. `EitherPathBookTest` counts no call of the rule and no charge. Where this lives: [In use](#in-use).
~~~

## The methods {#the-methods}

| Method | What it does | Shown in |
|---|---|---|
| `Path.right`, `Path.left`, `Path.either` | make an `EitherPath` from a value, an error or an `Either` | [Creation](#creation) |
| `map`, `via`, `zipWith` | change the value, chain a step that can fail, join two results | [Core Operations](#core-operations) |
| `recover`, `recoverWith`, `orElse`, `mapError`, `ensure` | replace an error, change its type, or turn a success into one | [Error Handling](#error-handling) |
| `bimap` | change both sides in one call | [Bifunctor Operations](#bifunctor-operations) |
| `run`, `fold`, `getOrElse` | take the result out | [Extraction](#extraction) |
| `peek`, `peekLeft` | act on a side and hand the path on | [Either or EitherPath](#either-or-eitherpath) |

Each section's code runs in one program, so a value made in one section, such as `found` or `missing`, is used in the next.

### When another Path fits better {#when-to-use}

- To collect *all* the errors, not the first: [ValidationPath](path_validation.md).
- When absence is not an error: [MaybePath](path_maybe.md).
- When the steps call other services and should wait to be run: [VResultPath](path_vresult.md), which is this Path's typed error on virtual threads.

## Creation {#creation}

```java
    // A success, and a failure
    EitherPath<OrderError, Order> found = Path.right(order);
    EitherPath<OrderError, Order> missing = Path.left(OrderError.notFound(UNKNOWN));

    // From an Either that a method already returned
    EitherPath<GatewayDeclined, PaymentReceipt> answer =
        Path.either(gateway.charge(order, total(order)));

    // From an Optional or a nullable value, naming the error for "nothing there"
    EitherPath<OrderError, Order> searched =
        Path.maybe(orders.findById(PLACED)).toEitherPath(OrderError.notFound(PLACED));
```

## Core Operations {#core-operations}

```java
    // map changes the value on the success track
    Either<OrderError, OrderStatus> status = found.map(Order::status).run();
    // Right(NEW)

    // via runs a step that can fail, and takes its error if it does
    Either<OrderError, String> reference =
        found.via(o -> charge(gateway, o)).map(PaymentReceipt::reference).run();
    // Right(ch_00000000)

    // zipWith joins two results that do not depend on each other
    Either<OrderError, String> joined =
        searched.zipWith(charge(gateway, order), EitherPathBook::line).run();
    // Right(Ada paid 40.00)

    // When both have failed, zipWith keeps the error of the path it was called on
    EitherPath<OrderError, PaymentReceipt> refusedShipped =
        Path.left(OrderError.alreadyShipped(SHIPPED));
    Either<OrderError, String> stopped =
        missing.zipWith(refusedShipped, EitherPathBook::line).run();
    // Left(NotFound[orderId=00000000-0000-0000-0000-000000000009])
```

`zipWith` keeps one error. To report every invalid field of a request, use [ValidationPath](path_validation.md).

## Error Handling {#error-handling}

```java
    // recover puts a value in place of the error
    Either<OrderError, OrderStatus> assumed =
        missing.map(Order::status).recover(error -> OrderStatus.NEW).run();
    // Right(NEW)

    // recoverWith puts another Path in place of the error, and that Path may fail in its turn
    Either<OrderError, OrderStatus> secondLook =
        missing.recoverWith(error -> find(orders, PLACED)).map(Order::status).run();
    // Right(NEW)

    // orElse does the same, when the error itself is not needed
    Either<OrderError, OrderStatus> fallback = missing.orElse(() -> found).map(Order::status).run();
    // Right(NEW)

    // mapError changes the error's type, and leaves a success as it is
    Either<String, Order> described = missing.mapError(error -> "no such order").run();
    // Left(no such order)

    // ensure keeps a success only if it passes a check
    Either<OrderError, Order> open =
        find(orders, SHIPPED)
            .ensure(o -> o.status() != OrderStatus.SHIPPED, o -> OrderError.alreadyShipped(o.id()))
            .run();
    // Left(AlreadyShipped[orderId=00000000-0000-0000-0000-000000000002])
```

`mapError` changes `E` for every step after it. So it usually sits on the step whose error it translates, as `charge` does, and not on the whole chain.

## Bifunctor Operations {#bifunctor-operations}

An `EitherPath` has two sides to change, which is what "bifunctor" means. `bimap(errorFn, successFn)` is `mapError(errorFn)` and `map(successFn)` in one call, and only the function for the side that is present runs:

```java
    // bimap changes both sides: the gateway's refusal becomes ours, and the receipt its reference
    Either<OrderError, String> both =
        answer
            .bimap(
                refused -> CheckoutError.paymentDeclined(PLACED, refused.code()),
                PaymentReceipt::reference)
            .run();
    // Right(ch_00000000)
```

## Extraction {#extraction}

```java
    EitherPath<OrderError, PaymentReceipt> result = pay(orders, refusing, PLACED);

    // run() gives the Either itself, to return or to switch over
    Either<OrderError, PaymentReceipt> either = result.run();

    // fold gives one value, from whichever side is there
    String message = describe(result);

    // getOrElse gives the success, or a fallback
    BigDecimal taken = result.map(PaymentReceipt::amount).getOrElse(BigDecimal.ZERO);
    // 0
```

`describe` is the `fold` in that listing:

```java
  static String describe(EitherPath<OrderError, PaymentReceipt> result) {
    return result.fold(
        error -> "not paid: " + error, receipt -> "paid, reference " + receipt.reference());
  }

```

## Either or EitherPath {#either-or-eitherpath}

An `Either` holds a result. Return it from a method, store it, or pass it on. To run steps along it, wrap it in an `EitherPath` with `Path.either`, chain the steps, and take the `Either` back with `run()`:

```java
    Either<GatewayDeclined, PaymentReceipt> fromGateway = gateway.charge(order, total(order));

    Either<GatewayDeclined, PaymentReceipt> checked =
        Path.either(fromGateway)
            .peek(receipt -> System.out.println("charged " + receipt.amount()))
            .ensure(
                receipt -> receipt.amount().signum() > 0,
                receipt -> new GatewayDeclined("zero_amount"))
            .peekLeft(refused -> System.out.println("refused: " + refused.code()))
            .run();
```

`Either`'s own `ifRight` and `ifLeft` return nothing, so a chain ends at them. `peek` and `peekLeft` run the same action and hand the path on.

## The fine print {#the-fine-print}

### Resilience: the static step combinators {#resilience-step-combinators}

A retry or a time limit has to wrap work that has not run yet, and an `EitherPath` has already run. So on `EitherPath` the `with*` methods are static, and take the step as a `Supplier` that builds the path:

```java
  // A time limit on the charge: running out of time is a typed error, not an exception
  static EitherPath<OrderError, PaymentReceipt> chargeWithin(
      PaymentGateway gateway, Order order, Duration limit) {
    return EitherPath.withTimeout(
        () -> charge(gateway, order), limit, () -> CheckoutError.paymentUnavailable(order.id()));
  }

  // A retry on the courier's quote: a thrown failure is tried again, as the policy says
  static EitherPath<OrderError, BigDecimal> quote(
      Courier courier, Order order, RetryPolicy policy) {
    return EitherPath.withRetry(() -> Path.right(quoteOrThrow(courier, order)), policy);
  }

```

A time limit that runs out gives the error you name, as a `Left`. The gateway was still asked, so the charge may have been taken:

```java
    EitherPath<OrderError, PaymentReceipt> charged =
        EitherPathBook.chargeWithin(stalled, order(PLACED, OrderStatus.NEW), Duration.ofMillis(20));

    assertThatEither(charged.run()).isLeft().hasLeft(CheckoutError.paymentUnavailable(PLACED));
    // The gateway was asked, and what it did with the charge is not known
    assertThat(stalled.charges()).isEqualTo(1);
```

`withRetry` tries again after a thrown failure. A `Left` is an answer, not a fault, so it comes back after one attempt:

```java
    EitherPath<OrderError, PaymentReceipt> refused =
        EitherPath.withRetry(
            () -> {
              attempts.incrementAndGet();
              return Path.left(OrderError.alreadyShipped(SHIPPED));
            },
            RetryPolicy.fixed(3, Duration.ofMillis(1)));

    assertThatEither(refused.run()).isLeft();
    assertThat(attempts).hasValue(1);
```

That is why the retry here is on the courier's quote and not on the charge: a payment is never retried without a key that makes the second charge safe. `withRetry` also takes a predicate that names which `Left`s to try again, and `withCircuitBreaker` and `withBulkhead` follow the same shape. [Resilience Patterns](../resilience/ch_intro.md) covers all four, and the order to combine them in.

~~~admonish info title="Hands-On Learning"
Practise chaining an `EitherPath` and recovering from its errors in [Tutorial 01: Effect Path Basics](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/tutorial/effect/Tutorial01_EffectPathBasics.java) (9 exercises).
~~~

~~~admonish tip title="See Also"
- [Either](../monads/either_monad.md): the type this Path holds
- [ValidationPath](path_validation.md): every error, where this Path keeps the first
- [VResultPath](path_vresult.md): the same typed error for work that waits to be run
- [Resilience Patterns](../resilience/ch_intro.md): retry, timeout, circuit breaker and bulkhead across the Path family
~~~

---

**Previous:** [The Railway](effect_path_overview.md)
**Next:** [ValidationPath](path_validation.md)
