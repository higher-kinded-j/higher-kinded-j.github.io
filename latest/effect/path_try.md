<!-- description: Wrap Java code that throws with TryPath: an exception from any step is held as a failure, the later steps are skipped, and recovery chooses by exception. -->

# TryPath

_A chain of steps that may throw, with the exception held, not thrown._

~~~admonish abstract title="TryPath at a glance"
| | |
|---|---|
| **Holds** | a `Try<A>`: a `Success` with the value, or a `Failure` with the exception |
| **Replaces** | `try`/`catch` round a call into a library that throws, and the `catch` that returns a default |
| **Fails with** | the exception a step threw; the steps after it are skipped |
| **Runs when** | at once, on the thread that builds the chain: see [When Does It Run, and Where?](path_types.md#when-does-it-run) |
| **Type page** | [Try](../monads/try_monad.md) |
| **Choose it when** | you call code that throws and the exception is error enough. For an error type of your own, choose [EitherPath](path_either.md); [Path Types Overview](path_types.md) compares the rest |
~~~

~~~admonish info title="What You'll Learn"
- Wrap a call that throws a checked or an unchecked exception
- Chain steps so that the first exception skips the rest
- Recover from every exception, or from one kind only
- Change the exception, or leave for a typed error
- Say what a null does inside a `TryPath`
~~~

~~~admonish example title="See Example Code"
**The code on this page is [TryPathBook.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/book/effect/trypath/TryPathBook.java) and its [TryPathBookTest.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/example/book/effect/trypath/TryPathBookTest.java)** - the page includes them directly, so they are compiled and tested with the library. A longer program: [ErrorHandlingExample.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/effect/ErrorHandlingExample.java).
~~~

## In use: a price from a supplier's feed {#in-use}

The order service prices an item from a supplier's feed, which answers with a line of text such as `LAMP,40.00`. Reading the feed can throw an `IOException`. Splitting the line can throw, and so can parsing the number. Written with `try`/`catch`, that is one block round all three, and a `catch` that must decide on the spot what the caller gets.

The page's code needs these imports from the library:

<!-- verify -->
```java
import org.higherkindedj.hkt.effect.Path;
import org.higherkindedj.hkt.effect.TryPath;
import org.higherkindedj.hkt.trymonad.Try;
```

Here the failure is handed on as a value, and the caller decides:

```java
  // The feed answers "LAMP,40.00". Reading it can throw, and so can each step that parses it
  static TryPath<BigDecimal> priceOf(SupplierFeed feed, String sku) {
    return Path.tryPath(Try.attempt(() -> feed.line(sku)))
        .map(line -> line.split(",")[1])
        .map(BigDecimal::new);
  }

```

Each step runs only if the one before it gave a value. An exception thrown by any of them is caught and held as the failure, and the steps after it are skipped. `feed.line` throws a checked exception, which a `Supplier` cannot, so `Try.attempt` takes the call and `Path.tryPath` wraps the result.

Here is the price of an item with a good line, then of three whose lines go wrong at different steps:

```java
    Try<BigDecimal> lamp = priceOf(feed, "LAMP").run();
    // Success(40.00)
    String desk = describe(priceOf(feed, "DESK")); // the line has no comma
    // no price: ArrayIndexOutOfBoundsException
    String rug = describe(priceOf(feed, "RUG")); // "call us" is not a number
    // no price: NumberFormatException
    String chair = describe(priceOf(feed, "CHAIR")); // the feed has no such line
    // no price: IOException
```

`describe` is a `fold`, which takes the failure first:

```java
  static String describe(TryPath<BigDecimal> price) {
    return price.fold(
        thrown -> "no price: " + thrown.getClass().getSimpleName(), amount -> "price " + amount);
  }

```

`TryPath` is an *eager* carrier: the feed is read as the chain is built, and `run()` hands over the `Try` and reads nothing:

```java
    TryPath<BigDecimal> price =
        priceOf(
            sku -> {
              reads.incrementAndGet();
              return "LAMP,40.00";
            },
            "LAMP");

    assertThat(reads).hasValue(1); // the feed has been read, and run() has not been called
    price.run();
    price.run();
    assertThat(reads).hasValue(1); // run() hands over the Try and reads nothing
```

~~~admonish tip title="At the Spring boundary"
With the [Spring Boot starter](../spring/spring_boot_integration.md), a controller method returns the `TryPath` as it is. A `Success` becomes the response body, and a `Failure` becomes an error response: a 500, unless the exception declares a status of its own.
~~~

~~~admonish tip title="You can ship now"
`Path.tryOf` or `Try.attempt` to wrap the call, `map` and `via` for the steps, and `recover` or `getOrElse` at the end are enough to call a library that throws. The rest of the page lists the other operations, then the fine print.
~~~

## The methods {#the-methods}

| Method | What it does | Shown in |
|---|---|---|
| `Path.success`, `Path.failure`, `Path.tryOf`, `Path.tryPath` | make a `TryPath` from a value, an exception, code that may throw, or a `Try` | [Creation](#creation) |
| `map`, `via`, `zipWith` | change the value, chain a step that may fail, join two results | [Core Operations](#core-operations) |
| `recover`, `recoverWith`, `orElse`, `mapException`, `mapError` | replace an exception, choose by its kind, try again, change it, or leave for a typed error | [Error Handling](#error-handling) |
| `run`, `getOrElse`, `fold` | take the result out | [Extraction](#extraction) |

### When another Path fits better {#when-to-use}

- When callers should match on an error type of your own: [EitherPath](path_either.md), which `mapError` leads to.
- When a missing value is no error: [MaybePath](path_maybe.md).
- When the call should wait to be run, or run again: [IOPath](path_io.md) or [VTaskPath](path_vtask.md).

## Creation

```java
    // A success, and a failure
    TryPath<BigDecimal> known = Path.success(new BigDecimal("40.00"));
    TryPath<BigDecimal> failed = Path.failure(new IOException("feed unreachable"));

    // From code that may throw an unchecked exception
    TryPath<BigDecimal> parsed = Path.tryOf(() -> new BigDecimal("40.00"));

    // From code that may throw a checked exception: Try.attempt takes it, Path.tryPath wraps it
    TryPath<String> read = Path.tryPath(Try.attempt(() -> feed.line("LAMP")));
```

## Core Operations

```java
    // map changes the value; an exception its function throws becomes the failure
    Try<BigDecimal> withTax = known.map(price -> price.multiply(new BigDecimal("1.20"))).run();
    // Success(48.0000)

    // via runs a step that returns a TryPath of its own
    Try<BigDecimal> deskPrice = read.via(line -> priceOf(feed, "DESK")).run();

    // zipWith joins two results that do not depend on each other
    Try<BigDecimal> pair = known.zipWith(parsed, BigDecimal::add).run();
    // Success(80.00)
```

## Error Handling

```java
    // recover puts a value in place of any exception
    Try<BigDecimal> orList = priceOf(feed, "RUG").recover(thrown -> LIST_PRICE).run();
    // Success(45.00)

    // recoverWith chooses by exception: a missing line has a list price, a bad line stays a failure
    TryPath<BigDecimal> missingOnly =
        priceOf(feed, "CHAIR")
            .recoverWith(
                thrown ->
                    thrown instanceof IOException
                        ? Path.success(LIST_PRICE)
                        : Path.failure(thrown));
    // Success(45.00)

    // orElse tries another computation, which runs only after a failure
    Try<BigDecimal> otherItem = priceOf(feed, "RUG").orElse(() -> priceOf(feed, "LAMP")).run();
    // Success(40.00)

    // mapException changes the exception and stays a TryPath
    String wrapped =
        describe(priceOf(feed, "RUG").mapException(thrown -> new IllegalStateException(thrown)));
    // no price: IllegalStateException

    // mapError leaves for an EitherPath, with an error of your own type
    Either<PriceUnknown, BigDecimal> typed =
        priceOf(feed, "CHAIR").mapError(thrown -> new PriceUnknown("CHAIR")).run();
    // Left(PriceUnknown[sku=CHAIR])
```

To use more than one recovery, chain the narrowest first. `recover` gives a success for every failure, so a recovery after it sees only a failure of the recovery function itself:

```java
    TryPath<BigDecimal> price =
        priceOf(feed(), "RUG")
            .recover(thrown -> LIST_PRICE)
            .recoverWith(
                thrown -> {
                  later.incrementAndGet();
                  return Path.failure(thrown);
                });

    assertThat(price.run()).isEqualTo(Try.success(LIST_PRICE));
    assertThat(later).hasValue(0); // recover left nothing for recoverWith to see
```

## Extraction

```java
    TryPath<BigDecimal> rugPrice = priceOf(feed, "RUG");

    Try<BigDecimal> asTry = rugPrice.run();
    BigDecimal orDefault = rugPrice.getOrElse(LIST_PRICE);
    // 45.00
    String described = describe(rugPrice);
```

[Leaving the railway](effect_path_overview.md#leaving-the-railway) sets these beside the ways out of the other Paths.

## The fine print {#the-fine-print}

- **A success always holds a value.** `Path.success(null)` throws at the call. A `Path.tryOf` supplier that returns null gives a `Failure` holding a `NullPointerException`, and so does a `map` function that returns null. [Values, never null](../hkts/core-concepts.md#values-never-null) has the rule for every type.

  ```java
      TryPath<String> fromSupplier = Path.tryOf(() -> (String) null);
    TryPath<String> fromMap = Path.success("LAMP").map(sku -> (String) null);

    assertThat(failureOf(fromSupplier)).isInstanceOf(NullPointerException.class);
    assertThat(failureOf(fromMap)).isInstanceOf(NullPointerException.class);
  ```

- **`Path.tryOf` takes a `Supplier`**, which may not throw a checked exception. `Try.attempt` takes a call that may.
- **No step holds an `Error`.** `Path.tryOf`, `Try.attempt`, `map`, `via`, `then`, `zipWith` and `recover` catch an `Exception`, so an `Error`, such as a `StackOverflowError`, is thrown out of them as the chain is built. `peek` alone hides one: it ignores whatever its function throws.
- **The failure is whatever exception was thrown.** Nothing narrows the exception to a type, so a caller that must tell failures apart tests the exception's class, as `recoverWith` does under [Error Handling](#error-handling), or leaves for a typed error with `mapError`.

~~~admonish info title="Hands-On Learning"
Practise putting a call that may throw into a `TryPath`, in [Tutorial 01: Effect Path Basics](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/tutorial/effect/Tutorial01_EffectPathBasics.java) (9 exercises).
~~~

~~~admonish tip title="See Also"
- [Try](../monads/try_monad.md): the type a `TryPath` holds
- [EitherPath](path_either.md): typed errors in place of exceptions
- [Coming from try/catch, Optional and CompletableFuture](migration_cookbook.md): a `try`/`catch` block rewritten step by step
~~~

---

**Previous:** [MaybePath](path_maybe.md)
**Next:** [EitherOrBothPath](path_either_or_both.md)
