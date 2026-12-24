<!-- description: Use a Focus path inside an Effect Path with focus(), and start an Effect Path from a Focus path with toEitherPath: a nested field of a result that may have failed, with no unwrapping. -->

# Effects with Optics

_Reaching into the value an effect holds, and starting an effect from a value you hold._

> *"The knife had two edges: one was tempered for common use, but the other was keener than any blade that had ever existed before. It could cut through anything, even the fabric of the universe itself... With the right touch, you could open a window to another world."*
>
> — Philip Pullman, *The Subtle Knife*

The Focus DSL and Effect Paths inhabit different worlds. One navigates the structure of data, drilling into records, unwrapping optionals, traversing collections. The other navigates the shape of computation, handling absence, failure, side effects, accumulated errors. Both worlds have their own grammar, their own rules, their own power.

But like the subtle knife, the bridge API lets you cut cleanly between them.

When you hold structured data and need the railway semantics of effects, the `toXxxPath` methods open a window from optics into effects. When you're deep in an effect pipeline and need to navigate the contained structure, `focus()` opens a window back. The passage is one call. The types guide you. Each world remains itself, but now they connect.

~~~admonish info title="In this section"
These two pages show how the Effect Path API and the [Optics chapter](../optics/ch_intro.md) meet:

- **This page**: `focus()` on an Effect Path, which is what application code writes on a Path, and the way in from a Focus path.
- **[Worked Example: Effects Meet Optics](capstone_focus_effect.md)**: one change to a stored order, written by hand and then with both.

[Bridging to Effect Paths](../optics/focus_effects.md#bridging-to-effect-paths), in the Optics chapter, is the home of the bridge itself: every `toXxxPath` method, and what a null focus becomes. This page assumes the [Focus DSL](../optics/focus_dsl.md) and the Effect chapter's read-in-order pages.
~~~

~~~admonish info title="What You'll Learn"
- Reach a nested field of a value that an effect holds, with `focus()`
- Say what an absent focus becomes on each Path
- Start an effect from a value you hold and a Focus path
- Choose which of the two to start from
~~~

~~~admonish example title="See Example Code"
**The code on this page is [FocusEffectBook.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/main/java/org/higherkindedj/example/book/effect/focus/FocusEffectBook.java) and its [FocusEffectBookTest.java](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/example/book/effect/focus/FocusEffectBookTest.java)** - the page includes them directly, so they are compiled and tested with the library.
~~~

The examples use two Focus paths into an order: one to a field that is always there (a `FocusPath`), and one to a line that may not be (an `AffinePath`).

```java
  // Where an order's email address is: always there
  static final FocusPath<Order, String> EMAIL = OrderFocus.customer().email().value();

  // Where the line for an item is: there, or not
  static AffinePath<Order, LineItem> lineFor(String sku) {
    return OrderFocus.lines().filter(line -> line.sku().equals(sku)).headOption();
  }

```

## Direction 1: Optics → Effects

When you hold the order and want a chain that can fail, a Focus path's `toXxxPath` methods start one. A path whose focus may be absent asks what absence becomes:

```java
    // From an order you hold: the bridge says what "not there" becomes
    Maybe<LineItem> maybeRug = lineFor("RUG").toMaybePath(order).run();
    // Nothing
    Either<EditError, Integer> lamps =
        lineFor("LAMP")
            .toEitherPath(order, EditError.noSuchLine(PLACED, "LAMP"))
            .map(LineItem::quantity)
            .run();
    // Right(2)
```

`toMaybePath` takes absence as it is. `toEitherPath` asks for the error that names it. The Optics chapter lists [every bridge method](../optics/focus_effects.md#direction-1-focus-path-to-effect-path) on `FocusPath`, `AffinePath` and `TraversalPath`, and [what a null focus becomes](../optics/focus_effects.md#a-focus-that-may-be-null) on each.

## Direction 2: Effects → Optics

When a call has already returned an effect, `focus()` reaches into the value it holds.

### Basic focus() Usage

```java
    // From an order inside an effect: focus reaches in, and a failure passes through untouched
    Either<EditError, String> email = find(orders, PLACED).focus(EMAIL).run();
    // Right(ada@example.com)
    Either<EditError, String> noOrder = find(orders, UNKNOWN).focus(EMAIL).run();
    // Left(NoSuchOrder[orderId=00000000-0000-0000-0000-000000000009])
```

Nothing is unwrapped. If the search found the order, the result holds its email address. If the search failed, the result holds the same failure, and the path was never used.

### focus() with AffinePath

A path whose focus may be absent needs an answer for that case, and what the answer is depends on the effect. An `EitherPath` takes the error to fail with:

```java
  // The order may be missing, and so may the line: each has its own error, and no step unwraps
  static EitherPath<EditError, Integer> quantityOf(JpaOrders orders, UUID id, String sku) {
    return find(orders, id)
        .focus(lineFor(sku), EditError.noSuchLine(id, sku))
        .focus(LineItemFocus.quantity());
  }

```

```java
    Either<EditError, Integer> lampCount = quantityOf(orders, PLACED, "LAMP").run();
    // Right(2)
    Either<EditError, Integer> rugCount = quantityOf(orders, PLACED, "RUG").run();
    // Left(NoSuchLine[orderId=00000000-0000-0000-0000-000000000001, sku=RUG])

    // On a MaybePath, a line that is not there is Nothing, and no error is asked for
    MaybePath<LineItem> maybeLine = Path.maybe(orders.findById(PLACED)).focus(lineFor("RUG"));
```

The two failures stay apart: an order that is not there gives `NoSuchOrder`, and an order with no such line gives `NoSuchLine`.

### Effect-Specific focus() Behaviour

| Effect Type | FocusPath Result | AffinePath (absent) Result |
|-------------|------------------|---------------------------|
| `MaybePath<A>` | `MaybePath<B>` (Just) | `MaybePath<B>` (Nothing) |
| `EitherPath<E, A>` | `EitherPath<E, B>` (Right) | `EitherPath<E, B>` (Left with provided error) |
| `TryPath<A>` | `TryPath<B>` (Success) | `TryPath<B>` (Failure with provided exception) |
| `IOPath<A>` | `IOPath<B>` | `IOPath<B>` (throws on run) |
| `ValidationPath<E, A>` | `ValidationPath<E, B>` (Valid) | `ValidationPath<E, B>` (Invalid with error) |
| `IdPath<A>` | `IdPath<B>` | `MaybePath<B>` (path type changes) |

A focus that may be null needs care in the FocusPath column, as [Direction 2: `EffectPath.focus()`](../optics/focus_effects.md#direction-2-effectpathfocus) shows.

## Practical Patterns

### Nested Service Results {#pattern-2-nested-service-results}

A service call returns an effect, and the value you want is three records down. One `focus` for each level reads as the route to it:

```java
  // One focus for each level, each keeping the error the search may have given
  static EitherPath<EditError, String> emailStepByStep(JpaOrders orders, UUID id) {
    return find(orders, id) // EitherPath<EditError, Order>
        .focus(OrderFocus.customer()) // EitherPath<EditError, Customer>
        .focus(CustomerFocus.email()) // EitherPath<EditError, EmailAddress>
        .focus(EmailAddressFocus.value()); // EitherPath<EditError, String>
  }

```

A Focus path composed ahead of time does the same in one step, as `EMAIL` does at the top of this page. Compose the path when the route is reused, and chain `focus` when each level's type helps the reader.

## When to Use Which

| You have | Use |
|----------|----------|
| A value in your hand, and a chain that can fail to start | `path.toXxxPath(source)` |
| A value inside an effect a call returned, and a field of it to reach | `effectPath.focus(opticPath)` |

## Composing Both Directions

The two fit in one chain. Here a search is an effect, the route to the address is a path, and the check on the address is an effect again:

```java
  static EitherPath<EditError, String> contactEmail(JpaOrders orders, UUID id) {
    return find(orders, id) // effect: the order may be missing
        .focus(EMAIL) // optics: reach the address inside it
        .via(FocusEffectBook::checkEmail); // effect: a step that may refuse it
  }

  static EitherPath<EditError, String> checkEmail(String address) {
    return address.contains("@") ? Path.right(address) : Path.left(EditError.badEmail(address));
  }

```

[Worked Example: Effects Meet Optics](capstone_focus_effect.md) takes this further: it reads through a path, checks, and writes back through a path.

~~~admonish info title="Hands-On Learning"
Practise Focus-Effect bridging in [Tutorial 14: Focus-Effect Bridge](https://github.com/higher-kinded-j/higher-kinded-j/blob/main/hkj-examples/src/test/java/org/higherkindedj/tutorial/optics/Tutorial14_FocusEffectBridge.java).
~~~

~~~admonish tip title="See Also"
- [Worked Example: Effects Meet Optics](capstone_focus_effect.md): one change to a stored order, before and after
- [Bridging to Effect Paths](../optics/focus_effects.md#bridging-to-effect-paths): every bridge method, in the Optics chapter
- [Focus DSL](../optics/focus_dsl.md): how a Focus path is built
- [The Railway](effect_path_overview.md): the railway model every Path follows
~~~

---

**Previous:** [Cookbook](patterns.md)
**Next:** [Worked Example: Effects Meet Optics](capstone_focus_effect.md)
