<!-- description: Chain Java steps that may find nothing with MaybePath: a missing value skips the later steps, with no null check and no Optional chain. -->

# MaybePath

_A chain of steps that may find nothing, where nothing needs no reason._

~~~admonish abstract title="MaybePath at a glance"
| | |
|---|---|
| **Holds** | a `Maybe<A>`: a `Just` with the value, or `Nothing` |
| **Replaces** | a chain of null checks, and an `Optional` unwrapped by hand to join a chain with typed errors |
| **Fails with** | `Nothing`, which carries no reason; the steps after it are skipped |
| **Runs when** | at once, on the thread that builds the chain: see [When Does It Run, and Where?](path_types.md#when-does-it-run) |
| **Type page** | [Maybe](../monads/maybe_monad.md) |
| **Choose it when** | a missing value is an ordinary answer and no caller asks why. When a caller must know why, choose [EitherPath](path_either.md); [Path Types Overview](path_types.md) compares the rest |
~~~

~~~admonish info title="What You'll Learn"
- Chain steps that may each find nothing
- Wrap an `Optional`, a nullable value or a `Maybe`
- Fall back to another search, or keep a value only if it passes a test
- Name an error for "nothing there" once a caller needs one
- Use `OptionalPath`, the same over Java's `Optional`
~~~

~~~admonish example title="See Example Code"
**The code on this page is [MaybePathBook.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/book/effect/maybe/MaybePathBook.java) and its [MaybePathBookTest.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/example/book/effect/maybe/MaybePathBookTest.java)** - the page includes them directly, so they are compiled and tested with the library. Longer programs: [BasicPathExample.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/effect/BasicPathExample.java) and [ChainedComputationsExample.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/effect/ChainedComputationsExample.java).
~~~

## In use: how many are on the order? {#in-use}

A screen in the order service shows how many of one item an order holds. The order may not exist, and the order may have no line for that item. Neither is an error to this screen: it shows "none".

The page's code needs these imports from the library:

<!-- verify -->
```java
import org.higherkindedj.hkt.effect.MaybePath;
import org.higherkindedj.hkt.effect.Path;
import org.higherkindedj.hkt.maybe.Maybe;
```

The lookup is a chain of three steps:

```java
  // How many of this item are on that order? No order and no such line are both "nothing"
  static MaybePath<Integer> quantityOn(JpaOrders orders, UUID id, String sku) {
    return Path.maybe(orders.findById(id))
        .via(order -> lineFor(order, sku))
        .map(LineItem::quantity);
  }

  static MaybePath<LineItem> lineFor(Order order, String sku) {
    return Path.maybe(order.lines().stream().filter(line -> line.sku().equals(sku)).findFirst());
  }

```

The repository's `findById` gives an `Optional<Order>`, as a Spring Data repository does, and `Path.maybe` wraps it. `via` runs the search for the line, which may itself find nothing. `map` reads the quantity. A step that finds nothing ends the chain, and the steps after it are skipped, as in an `Optional` chain.

Here is the question asked of an order that holds two lamps, for an item it does not hold, and for an order that does not exist:

```java
    Maybe<Integer> lamps = quantityOn(orders, PLACED, "LAMP").run();
    // Just(2)
    Maybe<Integer> chairs = quantityOn(orders, PLACED, "CHAIR").run();
    // Nothing
    Maybe<Integer> noOrder = quantityOn(orders, UNKNOWN, "LAMP").run();
    // Nothing
```

The last two answers are the same `Nothing`. That is the point of this Path, and its limit: it cannot say which search came back empty. A test holds that a step after `Nothing` does not run:

```java
    MaybePath<Order> missing = Path.maybe(orders().findById(UNKNOWN));

    MaybePath<String> name =
        missing.map(
            order -> {
              calls.incrementAndGet();
              return order.customer().name();
            });

    assertThat(name.run()).isEqualTo(Maybe.nothing());
    assertThat(calls).hasValue(0);
```

`MaybePath` is an *eager* carrier: by the time you hold one, its steps have run. `run()` hands over the `Maybe` and runs nothing:

```java
    MaybePath<Integer> lamps =
        quantityOn(orders(), PLACED, "LAMP")
            .map(
                count -> {
                  calls.incrementAndGet();
                  return count * 2;
                });

    assertThat(calls).hasValue(1); // the step has run, and run() has not been called
    lamps.run();
    lamps.run();
    assertThat(calls).hasValue(1); // run() hands over the Maybe and runs nothing
```

~~~admonish tip title="Plain Java wins here"
For one lookup that ends where it starts, `Optional`'s own `flatMap` and `map` read the same. `MaybePath` earns its place when the lookup joins other Paths: `toEitherPath` names the error once a caller asks why, `zipWith` joins two lookups, and a controller returns it as it is.
~~~

~~~admonish tip title="At the Spring boundary"
With the [Spring Boot starter](../spring/spring_boot_integration.md), a controller method returns the `MaybePath` as it is: a `Just` becomes the response body, and `Nothing` becomes a 404.
~~~

~~~admonish tip title="You can ship now"
`Path.maybe` to wrap a search, `via` to chain a step that may find nothing, and `getOrElse` for the value at the end are enough for a lookup whose caller does not ask why. The rest of the page lists the other operations, then `OptionalPath`, then the fine print.
~~~

## The methods {#the-methods}

| Method | What it does | Shown in |
|---|---|---|
| `Path.just`, `Path.nothing`, `Path.maybe` | make a `MaybePath` from a value, from nothing, or from an `Optional`, a nullable value or a `Maybe` | [Creation](#creation) |
| `map`, `via`, `zipWith` | change the value, chain a step that may find nothing, join two values | [Core Operations](#core-operations) |
| `orElse`, `filter`, `toEitherPath` | try another search, keep a value that passes a test, name an error for nothing | [Recovery](#recovery) |
| `run`, `getOrElse`, `fold` | take the result out | [Extraction](#extraction) |

Each section's code runs in one program, so a value made in one section, such as `found` or `missing`, is used in the next.

### When another Path fits better {#when-to-use}

- When a caller must know why the value is missing: [EitherPath](path_either.md).
- When the code you wrap throws: [TryPath](path_try.md).
- When a method must hand a Java `Optional` on: [OptionalPath](#optionalpath), on this page.

## Creation {#creation}

```java
    // A value, and nothing
    MaybePath<Order> held = Path.just(order);
    MaybePath<Order> none = Path.nothing();

    // From an Optional, as a Spring Data repository returns: an empty one becomes Nothing
    MaybePath<Order> found = Path.maybe(orders.findById(PLACED));
    MaybePath<Order> missing = Path.maybe(orders.findById(UNKNOWN));

    // From a value that may be null: null becomes Nothing
    MaybePath<String> note = Path.maybe(giftNote);

    // From a Maybe that a method already returned
    MaybePath<Integer> wrapped = Path.maybe(Maybe.just(2));
```

`Path.maybe` takes whichever of the three you hold. Given a repository's `Optional<Order>`, it gives a `MaybePath<Order>`, not a path of an `Optional`.

## Core Operations

Each operation acts on the value when there is one, and passes `Nothing` on untouched:

```java
    // map changes the value, when there is one
    Maybe<String> customer = found.map(o -> o.customer().name()).run();
    // Just(Ada)

    // via runs a step that may itself find nothing
    Maybe<BigDecimal> deskPrice = found.via(o -> lineFor(o, "DESK")).map(LineItem::price).run();
    // Just(120.00)

    // zipWith joins two values that do not depend on each other: both must be there
    Maybe<Integer> items =
        quantityOn(orders, PLACED, "LAMP")
            .zipWith(quantityOn(orders, PLACED, "DESK"), Integer::sum)
            .run();
    // Just(3)
    Maybe<Integer> withChairs =
        quantityOn(orders, PLACED, "LAMP")
            .zipWith(quantityOn(orders, PLACED, "CHAIR"), Integer::sum)
            .run();
    // Nothing
```

## Recovery

```java
    // orElse tries another Path when this one holds nothing
    Maybe<Integer> chairsOrLamps =
        quantityOn(orders, PLACED, "CHAIR").orElse(() -> quantityOn(orders, PLACED, "LAMP")).run();
    // Just(2)

    // filter keeps a value only if it passes the test
    Maybe<Integer> bulk = quantityOn(orders, PLACED, "LAMP").filter(count -> count >= 10).run();
    // Nothing

    // toEitherPath names the error for "nothing there", once a caller needs a reason
    Either<OrderError, Order> orError = missing.toEitherPath(OrderError.notFound(UNKNOWN)).run();
    // Left(NotFound[orderId=00000000-0000-0000-0000-000000000009])
```

`toEitherPath` is how a `MaybePath` joins a chain with typed errors: `Nothing` becomes a `Left` of the error you name, and a `Just` becomes a `Right`. The Quickstart's first line is this call. `mapError` does the same from a function.

## Extraction

```java
    MaybePath<Integer> chairCount = quantityOn(orders, PLACED, "CHAIR");

    Maybe<Integer> asMaybe = chairCount.run();
    int orZero = chairCount.getOrElse(0);
    // 0
    String described = describe(chairCount);
```

`fold` takes one function for each case:

```java
  static String describe(MaybePath<Integer> quantity) {
    return quantity.fold(() -> "none on order", count -> count + " on order");
  }

```

[Leaving the railway](effect_path_overview.md#leaving-the-railway) sets these beside the ways out of the other Paths.

## OptionalPath: The Same over `java.util.Optional` {#optionalpath}

`OptionalPath<A>` wraps a Java `Optional<A>`, and `run()` gives the `Optional` back. Choose it where a method must return an `Optional` to code you do not own. Otherwise wrap the `Optional` with `Path.maybe`: `MaybePath` adds `orElse`, `recover` and `mapError`, which `OptionalPath` lacks, and `toMaybePath()` crosses to it.

```java
    // An OptionalPath holds the Optional itself, and run() gives it back
    OptionalPath<Order> stored = Path.optional(orders.findById(PLACED));
    OptionalPath<Order> absent = Path.absent();
    OptionalPath<String> present = Path.present("LAMP");

    Optional<String> name = stored.map(o -> o.customer().name()).run();
    // Optional[Ada]
    String orGuest = absent.map(o -> o.customer().name()).getOrElse("guest");

    // Cross to a MaybePath for orElse, recover and mapError
    MaybePath<Order> crossed = stored.toMaybePath();
```

`Path.optional` wraps an `Optional`, `Path.present` a value and `Path.absent` nothing. `map`, `via`, `getOrElse` and `fold` work as they do on a `MaybePath`. The type's own page is [Optional](../monads/optional_monad.md).

## The fine print {#the-fine-print}

- **`Path.just(null)` throws**, since a `Just` always holds a value. For a value that may be null, use `Path.maybe`.
- **A `map` whose function returns null gives `Nothing`**, so a getter that may return null needs no extra step:

  ```java
      MaybePath<String> held = Path.just("LAMP");

    assertThat(held.map(sku -> (String) null).run()).isEqualTo(Maybe.nothing());
  ```

- **`getOrElse(null)` throws.** A null is not a default; to leave with a nullable value, use `fold`.
- **`Nothing` says nothing about why.** Two searches in one chain give the same `Nothing`, as the [first example](#in-use) shows. Name the error at the step that knows it, with `toEitherPath`.

~~~admonish info title="Hands-On Learning"
Practise creating, changing and combining a `MaybePath` in [Tutorial 01: Effect Path Basics](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/tutorial/effect/Tutorial01_EffectPathBasics.java) (9 exercises).
~~~

~~~admonish tip title="See Also"
- [Maybe](../monads/maybe_monad.md): the type a `MaybePath` holds
- [EitherPath](path_either.md): the same chain when absence needs a reason
- [Coming from try/catch, Optional and CompletableFuture](migration_cookbook.md): an `Optional` chain rewritten step by step
~~~

---

**Previous:** [Path Types Overview](path_types.md)
**Next:** [TryPath](path_try.md)
