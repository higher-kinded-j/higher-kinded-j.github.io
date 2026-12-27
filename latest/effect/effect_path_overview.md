<!-- description: The railway model behind every Effect Path: a value on a success track or a failure track, and the steps map, via and recover that keep it there or switch it. -->

# The Railway {#the-railway}

_Effect Path Overview: one model for every Path, with a success track and a failure track._

<!-- source: Thomas Pynchon, Gravity's Rainbow (1973); the novel has a dash where this has a semicolon -->
> *"There's no real direction here, neither lines of power nor cooperation.
> Decisions are never really made; at best they manage to emerge, from a chaos
> of peeves, whims, hallucinations and all-round assholery."*
>
> — Thomas Pynchon, *Gravity's Rainbow*

Pynchon was describing wartime bureaucracy, but he might as well have been
code reviewing a poorly implemented service layer.

~~~admonish info title="What You'll Learn"
- Read a chain of Path steps as a value travelling on one of two tracks
- Say which steps run after a failure, and which are skipped
- Choose `map`, `via` or `recover` for a step
- Leave the railway with `run`, `fold` or `getOrElse`
~~~

~~~admonish tip title="Coming from imperative Java?"
Start with [Coming from try/catch, Optional and CompletableFuture](migration_cookbook.md): side-by-side translations of `try/catch`, nullable lookups, `CompletableFuture`, and validation patterns you already know.
~~~

~~~admonish example title="See Example Code"
**The code on this page is [RailwayBook.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/book/effect/railway/RailwayBook.java) and its [RailwayBookTest.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/example/book/effect/railway/RailwayBookTest.java)** - the page includes them directly, so they are compiled and tested with the library.
~~~

---

## The pyramid of doom {#the-pyramid-of-doom}

You have seen this shape before. An order service works out a `Bill` for an order: what its goods cost, and the courier's charge for delivering them. The order may not exist, an order that has shipped has no bill left to make, and the courier may not answer:

```java
  static Bill billBefore(JpaOrders orders, Courier courier, UUID id) {
    Optional<Order> found = orders.findById(id);
    if (found.isPresent()) {
      Order order = found.get();
      if (order.status() != OrderStatus.SHIPPED) {
        BigDecimal delivery;
        try {
          delivery = courier.quote(order);
        } catch (IOException e) {
          delivery = STANDARD_DELIVERY;
        }
        return new Bill(order.id(), goods(order), delivery);
      } else {
        throw new IllegalStateException("order " + id + " has shipped");
      }
    } else {
      return null;
    }
  }

```

It is three levels deep, and it deals with a failure in three ways. A missing order is a `null`, a shipped one is an exception, and a silent courier is a catch block that carries on with a standard charge. Guard clauses would flatten the nesting, but the signature would still mention neither the `null` nor the exception, so a caller learns them by reading the body.

No one technique is the problem. A null check is sometimes right, and exceptions have their place. The problem is that they do not *compose*. Each has its own syntax and its own rule for passing a failure on, and every caller has to deal with the `null` and the exception again.

---

## The same logic, flattened {#the-same-logic-flattened}

Here is the same bill as one chain. The rest of the page says how to read it:

```java
  static EitherPath<OrderError, Bill> bill(JpaOrders orders, Courier courier, UUID id) {
    return find(orders, id)
        .via(RailwayBook::requireNotShipped)
        .map(order -> new Bill(order.id(), goods(order), delivery(courier, order)));
  }

```

The pyramid has gone, and so have the three ways of failing. The signature now says what a caller can get: a `Bill`, or an `OrderError`. The steps read top to bottom, and none of them checks the one before it.

Each step is an ordinary method that returns a Path or a plain value:

```java
  static EitherPath<OrderError, Order> find(JpaOrders orders, UUID id) {
    return Path.maybe(orders.findById(id)).toEitherPath(OrderError.notFound(id));
  }

  static EitherPath<OrderError, Order> requireNotShipped(Order order) {
    return order.status() == OrderStatus.SHIPPED
        ? Path.left(OrderError.alreadyShipped(order.id()))
        : Path.right(order);
  }

  static BigDecimal delivery(Courier courier, Order order) {
    return quote(courier, order).getOrElse(STANDARD_DELIVERY);
  }

  // Try.attempt runs a call that may throw, and holds any exception it threw as a failure
  static TryPath<BigDecimal> quote(Courier courier, Order order) {
    return Path.tryPath(Try.attempt(() -> courier.quote(order)));
  }

```

- `find` is the Quickstart's first two lines: the repository's `Optional` becomes an `EitherPath`, with `NotFound` as the error for an empty search.
- `requireNotShipped` is the Quickstart's rule.
- `quote` asks the courier, whose call throws an `IOException` when it cannot be reached. `Try.attempt` holds whatever the call throws, so the answer is a `TryPath`: a charge, or the exception.
- `delivery` takes the charge out of that `TryPath` with `getOrElse`, with the standard charge standing in for a failed quote. It returns a plain number, which is why the chain's last step is a `map`: that step has no error of its own to report.

Four runs show both tracks, where `courier` quotes 3.50 and `down` is a courier that cannot be reached:

```java
    Either<OrderError, Bill> billed = bill(orders, courier, PLACED).run();
    // Right(Bill[orderId=00000000-0000-0000-0000-000000000001, goods=40.00, delivery=3.50])
    Either<OrderError, Bill> courierDown = bill(orders, down, PLACED).run();
    // Right(Bill[orderId=00000000-0000-0000-0000-000000000001, goods=40.00, delivery=4.99])
    Either<OrderError, Bill> missing = bill(orders, courier, UNKNOWN).run();
    // Left(NotFound[orderId=00000000-0000-0000-0000-000000000009])
    Either<OrderError, Bill> shipped = bill(orders, courier, SHIPPED).run();
    // Left(AlreadyShipped[orderId=00000000-0000-0000-0000-000000000002])
```

A test draws the steps of the third run, each with the track its value left on:

<pre class="hkj-railway-diagram" role="img" aria-label="The bill for an id that no order has. Find moves to the failure track with a Left holding NotFound. requireNotShipped is skipped, and so is the bill step.">
find               <span class="hkj-rail-err">──● Left(NotFound)</span>
requireNotShipped  <span class="hkj-rail-err">──  skipped</span>
bill               <span class="hkj-rail-err">──  skipped</span></pre>

In words: the search found nothing, so neither the rule nor the courier was asked anything. A test counts the courier's calls for a missing order and for a shipped one:

```java
    bill(orders(), counting(asked), UNKNOWN);
    bill(orders(), counting(asked), SHIPPED);

    assertThat(asked).hasValue(0);
```

Each step in this chain is handed only what the step before it returned. That is enough here, because the last step needs the order and nothing else. When a step needs the results of two or three earlier steps, a chain has to nest one `via` inside another to keep them in scope. [ForPath](forpath_comprehension.md) gives each result a name, so the steps stay flat.

---

## The railway model {#the-railway-model}

<img src="../images/railway_junction.jpg" alt="A railway junction in Newcastle showing different paths" style="width: 100%;" />

The chain works because of one model, the **railway**:

<pre class="hkj-railway-diagram" role="img" aria-label="Two parallel tracks. A value travels the success track through map, via and map to leave as a value. At via a branch drops to the failure track, where an error travels on past the later steps. At recover a branch climbs from the failure track back to the success track; an error that meets no recover leaves as an error.">
<span class="hkj-rail-ok"><b>Success</b> ═●═════●═════●═══════●═▶ value</span>
<span class="hkj-rail-ok">        map   via   map</span>     ╱
                ╲          ╱ <span class="hkj-rail-ok">recover</span>
<span class="hkj-rail-err"><b>Failure</b> ─────────●────────●────▶ error</span>
</pre>

A value travels along the **success track**, and each step changes it as it passes. When a step fails, the value's place is taken by an error on the **failure track**, and the steps after it are skipped, with no check written anywhere. A recovery step can put a value back on the success track.

The Paths that hold a finished result name the two tracks in their own way:

| Path | Success track | Failure track |
|---|---|---|
| `MaybePath<A>` | `Just(a)` | `Nothing` |
| `EitherPath<E, A>` | `Right(a)` | `Left(e)`, your own error type |
| `TryPath<A>` | `Success(a)` | `Failure(thrown)` |

The other Paths follow the same model, and each one's page says what it adds.

---

## The three moves {#visualising-each-operator}

Three operators do most of the work on a railway. Each is drawn here, beside the bill's own steps.

### map: stay on the track {#map}

`map` changes the value on the success track. On the failure track there is no value to change, so the function is not called and the error passes through.

<pre class="hkj-railway-diagram" role="img" aria-label="map on both tracks. On the success track the value A passes through map and leaves as f of A. On the failure track the error E passes map unchanged, and the function is not called.">
<span class="hkj-rail-ok"><b>Success</b> ═●═══ map(f) ═══●═▶ changed</span>
<span class="hkj-rail-ok">         A              f(A)</span>

<span class="hkj-rail-err"><b>Failure</b> ─●──────────────●─▶ skipped</span>
<span class="hkj-rail-err">         E              E</span>
</pre>

```java
    Either<OrderError, BigDecimal> goods = find(orders, PLACED).map(RailwayBook::goods).run();
    // Right(40.00)
    Either<OrderError, BigDecimal> noGoods = find(orders, UNKNOWN).map(RailwayBook::goods).run();
    // Left(NotFound[orderId=00000000-0000-0000-0000-000000000009])
```

### via: a step that may switch {#via}

`via` is for a step that can fail by itself. Its function is given the success value and returns a new Path. If that Path is a failure, the value leaves the success track here. On the failure track, `via` is skipped as `map` is.

<pre class="hkj-railway-diagram" role="img" aria-label="via on both tracks. On the success track the value A enters via, and the step either keeps it on the success track or drops it to the failure track with the step's own error. On the failure track an earlier error E passes via unchanged, and the step is not called.">
<span class="hkj-rail-ok"><b>Success</b> ═●══ via(f) ══●═▶ f gave a success</span>
<span class="hkj-rail-ok">         A</span>       ╲
                  <span class="hkj-rail-err">╲─────▶ f gave a failure</span>

<span class="hkj-rail-err"><b>Failure</b> ─●────────────●─▶ skipped</span>
<span class="hkj-rail-err">         E            E</span>
</pre>

```java
    Either<OrderError, OrderStatus> open =
        find(orders, PLACED).via(RailwayBook::requireNotShipped).map(Order::status).run();
    // Right(NEW)
    Either<OrderError, OrderStatus> closed =
        find(orders, SHIPPED).via(RailwayBook::requireNotShipped).map(Order::status).run();
    // Left(AlreadyShipped[orderId=00000000-0000-0000-0000-000000000002])
```

Use `map` when the function returns a plain value, and `via` when it returns a Path. Give `map` a function that returns a Path and the result is a Path inside a Path. With the build plugin, the HKJ checker warns `map() here nests the effect` where the function is a lambda that returns the same kind of Path. It does not read a method reference, as [Common Compiler Errors](compiler_errors.md#map-nests-effect) explains.

### recover: back to the success track {#recover}

`recover` is the switch the other way. Its function is given the error and returns a value, which goes on the success track. A success passes through, and the function is not called.

<pre class="hkj-railway-diagram" role="img" aria-label="recover on both tracks. On the success track the value A passes recover unchanged, and the function is not called. On the failure track the error E enters recover and leaves on the success track as f of E.">
<span class="hkj-rail-ok"><b>Success</b> ═●═══════════════●═▶ skipped</span>
<span class="hkj-rail-ok">         A               A</span>

<span class="hkj-rail-err"><b>Failure</b> ─●── recover(f) </span><span class="hkj-rail-ok">═●═▶ recovered</span>
<span class="hkj-rail-err">         E</span>               <span class="hkj-rail-ok">f(E)</span>
</pre>

The courier's quote shows it: when the courier cannot be reached, there is still a delivery charge. Here `order` is an order that can be billed, `courier` quotes 3.50 and `down` cannot be reached:

```java
    Try<BigDecimal> failed = quote(down, order).run();
    // Failure(java.io.IOException: courier unreachable)
    Try<BigDecimal> recovered = quote(down, order).recover(thrown -> STANDARD_DELIVERY).run();
    // Success(4.99)
    Try<BigDecimal> untouched = quote(courier, order).recover(thrown -> STANDARD_DELIVERY).run();
    // Success(3.50)
```

`recoverWith` and `orElse` make the same switch with another Path in place of the value, so the second attempt may fail too. [EitherPath](path_either.md#error-handling) shows all three side by side.

### Operators as railway switches {#operators-as-railway-switches}

Those three and their neighbours, each with its one job:

| Operator | Railway role | What happens |
|----------|-------------|-------------|
| `map(fn)` | <span class="hkj-rail-ok">**Success track**</span> change | Changes the value on the success track; a failure passes through |
| `mapError(fn)` | <span class="hkj-rail-err">**Failure track**</span> change | Changes the error on the failure track; a success passes through |
| `via(fn)` / `flatMap(fn)` | <span class="hkj-rail-ok">**Success**</span> → <span class="hkj-rail-err">**Failure**</span> switch | Runs a step that may itself fail |
| `recover(fn)` | <span class="hkj-rail-err">**Failure**</span> → <span class="hkj-rail-ok">**Success**</span> switch | Puts a value in place of the error |
| `recoverWith(fn)` | <span class="hkj-rail-err">**Failure**</span> → <span class="hkj-rail-ok">**Success**</span> switch | Puts another Path in place of the error, which may fail in its turn |
| `orElse(supplier)` | Second line | Tries another Path when the first failed, without reading the error |
| `peek(fn)` | <span class="hkj-rail-ok">**Success track**</span> siding | Looks at the value and changes nothing |

`MaybePath`, `EitherPath` and `TryPath` have every row. A Path that waits to be run names the recovery switches differently: on `IOPath` and `VTaskPath` they are `handleError` and `handleErrorWith`. [Capability Interfaces](capabilities.md) says which Path has which.

One more operator, `focus`, steps into a field of the value with an optic; [Effects with Optics](focus_integration.md#direction-2-effects--optics) covers it.

---

## Watching a value pass {#debugging-with-peek}

`peek` runs a function on the success value and passes the value on unchanged, which makes it the place for a log line while a chain is being debugged:

```java
    List<String> seen = new ArrayList<>();
    find(orders, PLACED)
        .peek(found -> seen.add("found " + found.status()))
        .via(RailwayBook::requireNotShipped)
        .peek(allowed -> seen.add("allowed"));
    List<String> log = List.copyOf(seen);
    // [found NEW, allowed]
```

`peek` is not called on the failure track. `EitherPath` has `peekLeft` for the error.

---

## Leaving the railway {#leaving-the-railway}

You are never locked in. `MaybePath`, `EitherPath` and `TryPath` each hand back a plain Java value:

```java
    EitherPath<OrderError, Bill> path = bill(orders, courier, PLACED);

    // run() gives the plain value the Path holds, to return or to switch over
    Either<OrderError, Bill> either = path.run();
    // Right(Bill[orderId=00000000-0000-0000-0000-000000000001, goods=40.00, delivery=3.50])

    // fold gives one value from whichever track the Path is on, failure first
    String line = path.fold(error -> "no bill: " + error, made -> "delivery " + made.delivery());
    // delivery 3.50

    // getOrElse gives the success, or a fallback
    BigDecimal charge = quote(down, order).getOrElse(STANDARD_DELIVERY);
    // 4.99
```

`recover` and `getOrElse` both supply a fallback, and differ in what they return. `recover` gives a Path, for a method that goes on chaining or returns the Path to its caller. `getOrElse` gives the value, and the railway ends there. `getOrElseGet` takes a supplier, for a fallback that costs something to make.

Those three Paths run each step as its line is reached, so the result is ready when you ask. `IOPath`, `VTaskPath` and `VResultPath` only describe their steps, and wait to be run. On `IOPath` and `VTaskPath`, `run()` hands back the `IO` or `VTask` without running it; `unsafeRun()` runs it and may throw; `runSafe()` runs it and holds a throw as a `Failure`:

```java
    IOPath<BigDecimal> later = Path.ioCallable(() -> courier.quote(order));

    // The courier has not been asked. runSafe() asks, and holds a throw as a failure
    Try<BigDecimal> asked = later.runSafe();
    // Success(3.50)
```

The courier is asked once for each call of a run method:

```java
    IOPath<BigDecimal> later = Path.ioCallable(() -> courier.quote(order));
    assertThat(asked).hasValue(0);

    Try<BigDecimal> first = later.runSafe();
    later.runSafe();
    assertThat(asked).hasValue(2);
```

[When Does It Run, and Where?](path_types.md#when-does-it-run) has the table for every Path, with a test for each row.

~~~admonish tip title="You can ship now"
This is the whole model: a value on one of two tracks, `map` and `via` to move it along, `recover` to bring it back, and `run`, `fold` or `getOrElse` to leave. Every Path in this chapter is read this way. The pages that follow say what each one adds, and where one names a switch differently.
~~~

~~~admonish question title="Checkpoint: handling before recover" id="check-railway-recover-order"
The courier cannot be reached. A colleague adds a handling charge of 2.00 to the quote, and then recovers with the standard charge of 4.99:

`quote(down, order).map(charge -> charge.add(HANDLING)).recover(thrown -> STANDARD_DELIVERY)`

What does `run()` give?
~~~

~~~admonish success title="Answer and why" collapsible=true id="check-railway-recover-order-answer"
**`Success(4.99)`, with no handling charge.** The quote failed, so the value was on the failure track when it reached `map`, and `map` was skipped. `recover` then put 4.99 on the success track, and nothing after it adds to it. A step acts only on what reaches it: put `map` after `recover` and the result is 6.99. `RailwayBookTest` holds both. Where this lives: [recover](#recover).
~~~

~~~admonish question title="Checkpoint: recover or getOrElse?" id="check-railway-recover-or-getorelse"
A colleague wants the delivery charge as a number, and writes:

`BigDecimal delivery = quote(courier, order).recover(thrown -> STANDARD_DELIVERY);`

Does it compile?
~~~

~~~admonish success title="Answer and why" collapsible=true id="check-railway-recover-or-getorelse-answer"
**No.** `recover` stays on the railway: it gives a `TryPath<BigDecimal>` that is always a success, and javac reports "incompatible types" where a `BigDecimal` is wanted. `getOrElse(STANDARD_DELIVERY)` is the step that leaves with the value. Where this lives: [Leaving the railway](#leaving-the-railway).

<!-- verify:rejects "incompatible types" -->
```java
BigDecimal delivery = quote(courier, order).recover(thrown -> STANDARD_DELIVERY);
```
~~~

~~~admonish tip title="See Also"
- [EitherPath](path_either.md): the Path the bill returns, in full
- [Path Types Overview](path_types.md#creating-paths): the factory methods for each Path, and which Path fits a problem
- [ForPath](forpath_comprehension.md): the flat form for steps that need more than one earlier result
- [Capability Interfaces](capabilities.md): which Paths have `via`, `recover` and `mapError`, and why
~~~

~~~admonish tip title="Further Reading"
- **Scott Wlaschin**: [Railway Oriented Programming: error handling in functional languages](https://vimeo.com/97344498) - video
- **Scott Wlaschin**: [Railway Oriented Programming: error handling in functional languages](https://www.slideshare.net/slideshow/railway-oriented-programming/32242318#1) - slides
~~~

---

**Previous:** [Quickstart](quickstart.md)
**Next:** [EitherPath](path_either.md)
