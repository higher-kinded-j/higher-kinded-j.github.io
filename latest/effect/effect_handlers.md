<!-- description: Reference for effect handlers in Higher-Kinded-J: define an instruction set with @EffectAlgebra, compose two with @ComposeEffects, write a program and run it with an interpreter. -->

# Effect Handler Reference

Algebraic-effect-style programming via Free monads and interpreters.

---

~~~admonish note title="Start Here"
New to effect handlers? Read the [introduction](effect_handlers_intro.md) first
for motivation, terminology, and how this fits alongside the Effect Path API and Optics.
~~~

~~~admonish example title="See It in Action"
The [Payment Processing example](../examples/payment_processing.md) demonstrates a complete
workflow with four interpretation modes: production, testing, quote, and high-risk decline.
~~~

~~~admonish info title="What You'll Learn"
- How to define effect algebras with `@EffectAlgebra`
- How to compose effects with `@ComposeEffects`
- How to write and interpret Free monad programs
- How error recovery works with `HandleError`
- How to chain steps that give an `Either`
- How `ProgramAnalyser` inspects programs before execution
~~~

## Overview

Effect handlers in higher-kinded-j follow the "programs as data" principle: a program describes **what** to do; interpreters decide **how**. This is built on three existing foundations:

**Free monad**
: Represents programs as data structures

**Natural transformations**
: Interpreters that transform effect instructions

**EitherF**
: Composes multiple effect types into one

## Defining Effects

An effect algebra is a sealed interface where each permitted record represents an operation.
Operations use continuation-passing style (CPS): a `Function` parameter maps the natural result
type to `A`, enabling proper type inference at call sites.

~~~admonish tip title="CPS in Java Terms"
Each record carries a `Function` that transforms the operation's result, just like
`CompletableFuture.thenApply` chains a transformation onto a value that does not exist yet.
See the [terminology bridge](effect_handlers_intro.md#terminology-bridge-fp-concepts-in-java-terms) for more.
~~~

The order service's instructions are one such set: price an item, and cancel an order.

```java
/**
 * The order service's instructions, held as data so that a program built from them can be inspected
 * before an interpreter runs it. {@code @EffectAlgebra} generates the {@code Kind} encoding, the
 * {@code Functor}, the interpreter base class and the {@code Free} constructors.
 */
@NullMarked
@EffectAlgebra
public sealed interface OrderOp<A> permits OrderOp.PriceOf, OrderOp.Cancel {

  /** Maps a function over the result type. */
  <B> OrderOp<B> mapK(Function<? super A, ? extends B> f);

  /**
   * Looks up the price of a SKU.
   *
   * @param sku the SKU to price
   * @param k continuation from the price to {@code A}
   * @param <A> the result type
   */
  record PriceOf<A>(String sku, Function<BigDecimal, A> k) implements OrderOp<A> {
    @Override
    public <B> OrderOp<B> mapK(Function<? super A, ? extends B> f) {
      return new PriceOf<>(sku, k.andThen(f));
    }
  }

  /**
   * Cancels an order.
   *
   * @param orderId the order to cancel
   * @param k continuation from {@link Unit} to {@code A}
   * @param <A> the result type
   */
  record Cancel<A>(UUID orderId, Function<Unit, A> k) implements OrderOp<A> {
    @Override
    public <B> OrderOp<B> mapK(Function<? super A, ? extends B> f) {
      return new Cancel<>(orderId, k.andThen(f));
    }
  }
}
```

~~~admonish tip title="What Does mapK Do?"
The `mapK` method composes a transformation onto an operation's result, like `Stream.map` applied
to a single instruction rather than a collection. Without `mapK`, the processor derives the Functor.
Components independent of `A` are copied unchanged. A bare `A` is mapped with the supplied function.
A `Function<X, A>` continuation (where `X` does not reference `A`, such as `Function<String, A>`) is
composed with `.andThen(f)`. Declare `mapK` for custom mapping, or for other shapes referencing `A`
such as `List<A>`, `Function<A, String>`, arrays, or custom `Function` subtypes.
~~~

The `@EffectAlgebra` processor generates:

| Generated Class | Purpose |
|---|---|
| `OrderOpKind` | HKT marker + Witness |
| `OrderOpKindHelper` | widen/narrow conversions |
| `OrderOpFunctor` | Functor instance (delegates to `mapK`, or derived from record components) |
| `OrderOpOps` | Smart constructors + `Bound` class |
| `OrderOpInterpreter` | Abstract interpreter skeleton |

The interpreter dispatches with a pattern `switch`, which javac accepts from Java 21, so `@EffectAlgebra` refuses an algebra compiled at Java 17 to 20, and `@ComposeEffects` a field naming one. Compile at release 25 or later, as [Manual Setup](../tooling/manual_setup.md#maven-manual-setup) sets it.

## Composing Effects

For programs using more than one set, `@ComposeEffects` generates the plumbing: an `Inject` for each set, a composed functor and a `BoundSet`.

The service has a second set, `NoticeOp`, with one instruction that sends a customer a notice. `OrderEffects` names the two:

```java
/**
 * The order service's two instruction sets as one. {@code @ComposeEffects} generates {@code
 * OrderEffectsSupport}, with an {@code Inject} for each set, the pair's {@code Functor} and a
 * {@code BoundSet} to hold each set's constructors.
 */
@NullMarked
@ComposeEffects
public record OrderEffects(Class<OrderOp<?>> orders, Class<NoticeOp<?>> notices) {}
```

Each field must be a `Class<XOp<?>>` naming an `@EffectAlgebra`. That is what lets the generated
`OrderEffectsSupport` spell the composed witness, so its factories carry it. The generated
`injectOrders()` and `injectNotices()` return the same `Inject`s as these two, written by hand:

```java
  // What OrderEffectsSupport's two Injects are: orders go on the left, notices on the right
  @SuppressWarnings("migration-nudge") // shows what @ComposeEffects generates
  static final Inject<
          OrderOpKind.Witness, EitherFKind.Witness<OrderOpKind.Witness, NoticeOpKind.Witness>>
      INTO_ORDERS = InjectInstances.injectLeft();

  @SuppressWarnings("migration-nudge") // shows what @ComposeEffects generates
  static final Inject<
          NoticeOpKind.Witness, EitherFKind.Witness<OrderOpKind.Witness, NoticeOpKind.Witness>>
      INTO_NOTICES = InjectInstances.injectRight();

```

The composition fixes the witness, so `BoundSet` takes no type parameter and each of its
components is that algebra's `Bound` at the composed type.

## Writing Programs

A program is built from each set's generated constructors, bound to its side of the pair. Build each `Bound` from the generated `inject` method, the composed functor and the algebra's `boundTo`:

```java
  // The pair's Functor maps an instruction from either set
  static final EitherFFunctor<OrderOpKind.Witness, NoticeOpKind.Witness> ORDERS_AND_NOTICES =
      OrderEffectsSupport.functor(OrderOpFunctor.instance(), NoticeOpFunctor.instance());

  // Each set's generated constructors, bound to its side of the pair
  static final OrderOpOps.Bound<EitherFKind.Witness<OrderOpKind.Witness, NoticeOpKind.Witness>>
      ORDERS = OrderOpOps.boundTo(OrderEffectsSupport.injectOrders(), ORDERS_AND_NOTICES);
  static final NoticeOpOps.Bound<EitherFKind.Witness<OrderOpKind.Witness, NoticeOpKind.Witness>>
      NOTICES = NoticeOpOps.boundTo(OrderEffectsSupport.injectNotices(), ORDERS_AND_NOTICES);

```

`@ComposeEffects` also generates a `BoundSet` record to hold the `Bound`s as one value, and no factory for it, so construct it from the two:

```java
      // One value to pass to code that builds programs from both sets
      var bounds = new OrderEffectsSupport.BoundSet(EitherFBook.ORDERS, EitherFBook.NOTICES);

      var price = bounds.orders().priceOf("LAMP", Function.identity());
```

The program then reads as the steps it takes. The `Function.identity()` continuation returns each instruction's natural result type directly:

```java
  // Cancels the order if the line costs more than the limit, and tells the customer why
  static FreePath<EitherFKind.Witness<OrderOpKind.Witness, NoticeOpKind.Witness>, Boolean>
      cancelAndTell(UUID orderId, String sku, BigDecimal limit) {
    return Path.free(ORDERS.priceOf(sku, Function.identity()), ORDERS_AND_NOTICES)
        .via(
            price ->
                price.compareTo(limit) <= 0
                    ? Path.freePure(false, ORDERS_AND_NOTICES)
                    : Path.free(ORDERS.cancel(orderId, Function.identity()), ORDERS_AND_NOTICES)
                        .then(
                            () ->
                                Path.free(
                                    NOTICES.send(
                                        orderId,
                                        "Cancelled: " + sku + " costs " + price,
                                        Function.identity()),
                                    ORDERS_AND_NOTICES))
                        .map(_ -> true));
  }

```

Nothing has run. `cancelAndTell` returns a description: price the item, and if it costs too much, cancel the order and send a notice.

## Interpreting Programs

Each interpreter is a *natural transformation*: a function that converts DSL instructions into
actions in a target monad. Interpreters extend the generated abstract skeleton and apply the
operation's continuation `op.k()` to the computed result:

```java
  // Runs each order instruction against a catalogue and a list of cancelled orders
  static final class InMemoryOrders extends OrderOpInterpreter<IdKind.Witness> {
    final List<UUID> cancelled = new ArrayList<>();

    @Override
    protected <A> Kind<IdKind.Witness, A> handlePriceOf(OrderOp.PriceOf<A> op) {
      return ID.widen(Id.of(op.k().apply(CATALOGUE.get(op.sku()))));
    }

    @Override
    protected <A> Kind<IdKind.Witness, A> handleCancel(OrderOp.Cancel<A> op) {
      cancelled.add(op.orderId());
      return ID.widen(Id.of(op.k().apply(Unit.INSTANCE)));
    }
  }

  // Keeps each notice in an outbox instead of sending it
  static final class Outbox extends NoticeOpInterpreter<IdKind.Witness> {
    final List<String> sent = new ArrayList<>();

    @Override
    protected <A> Kind<IdKind.Witness, A> handleSend(NoticeOp.Send<A> op) {
      sent.add(op.text());
      return ID.widen(Id.of(op.k().apply(Unit.INSTANCE)));
    }
  }

```

These two run in memory: one prices from a catalogue and records each cancellation, the other keeps each notice in an outbox. Combine one interpreter for each algebra with `Interpreters.combine`, then fold the program with the result:

```java
    InMemoryOrders orders = new InMemoryOrders();
    Outbox outbox = new Outbox();

    // One interpreter for the pair: each instruction goes to the one for its set
    Natural<EitherFKind.Witness<OrderOpKind.Witness, NoticeOpKind.Witness>, IdKind.Witness> both =
        Interpreters.combine(orders, outbox);

    boolean cancelled =
        ID.narrow(
                cancelAndTell(ORDER, "LAMP", LIMIT).foldMap(both, Instances.monad(id())).runKind())
            .value();
    // true

    List<String> notices = outbox.sent;
    // [Cancelled: LAMP costs 40.00]
```

A production interpreter extends the same generated class and targets `IO` or `VTask` in place of `Id`. An `IO<A>` already is a `Kind<IOKind.Witness, A>`, so a handler can declare it as its return type, with no widening. The program does not change, which is what makes the in-memory pair a test of it with no mocking library.

~~~admonish note title="What foldMap Keeps"
`foldMap` hands each instruction's whole value to the target monad: a `Writer`'s log, a `List`'s
other elements, an `EitherOrBoth`'s warnings. A deep program runs into `Id`, `Either`, `Writer`,
`EitherOrBoth`, `State` or `IO` without overflowing the stack.

Two things still deepen the stack. An instruction that gives several results, such as a `List` of
two, runs the rest of the program once for each. A `Reader` nests one call for each instruction when
you run it.
~~~

## Error Recovery

`Free.HandleError` wraps sub-programs with recovery strategies. It is a node of `Free`, which a `FreePath` gives with `toFree()`. Here `riskyOperation` is any `Free` program, over a console instruction set:

<!-- verify -->
```java
Free<ConsoleOpKind.Witness, String> safe = riskyOperation
    .handleError(Throwable.class, e -> Free.pure(defaultValue));
```

During interpretation:
- If the target monad is a `MonadError`, the handler is used on failure
- If the target monad is not a `MonadError`, the handler is silently ignored

~~~admonish warning title="Silent Ignore Behaviour"
When testing with an `Id` interpreter (which is not a `MonadError`), error recovery paths are never exercised. Verify recovery logic with error-capable interpreters like `IO` or `Try`.
~~~

`handleError` recovers from a failure of the target monad. A step that can fail with a domain error gives an `Either`, and its `Left` is an ordinary value, which `handleError` never sees. Chain such steps with `Free.bindEither`, which runs the next step only after a `Right`. Change the `Right` with `Free.mapRight`. Neither needs a `MonadError`. Here `findItem` and `reserve` are steps over a database instruction set:

<!-- verify -->
```java
Free<DbOpKind.Witness, Either<OrderError, Receipt>> placed =
    Free.bindEither(findItem("sku-1"), item -> reserve(item));

Free<DbOpKind.Witness, Either<OrderError, String>> number =
    Free.mapRight(placed, receipt -> receipt.number());
```

If `findItem` gives a `Left`, `reserve` never runs, and that `Left` is the program's result.

## Program Analysis

`ProgramAnalyser` traverses the program tree without executing it. Here `program` is any `Free` program:

<!-- verify -->
```java
ProgramAnalysis analysis = ProgramAnalyser.analyse(program);

analysis.suspendCount();    // Number of instructions
analysis.recoveryPoints();  // Number of HandleError nodes
analysis.parallelScopes();  // Number of Ap nodes
analysis.hasOpaqueRegions(); // FlatMapped continuations present
```

All counts are **lower bounds**: `FlatMapped` continuations are opaque functions that cannot be inspected without a value.

~~~admonish info title="Hands-On Learning"
Practise combining algebras and inspecting programs in the [Effect Handlers journey](../tutorials/effecthandlers/ch_intro.md) (19 exercises).
~~~

~~~admonish tip title="See Also"
- [Effect Handlers Introduction](effect_handlers_intro.md): motivation, terminology, and comparison with dependency injection
- [EitherF](../monads/eitherf.md): how effects are composed
- [FreePath](path_free.md): fluent API for Free monad programs
- [Payment Processing](../examples/payment_processing.md): complete worked example
~~~

---

**Previous:** [Effect Handlers](effect_handlers_intro.md)
**Next:** [Resilience Patterns](../resilience/ch_intro.md)
