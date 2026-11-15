# Factory and Swift Concurrency (3.x)

> **Read this file when**: a factory produces a `@MainActor` or global-actor type, code resolves a factory from another isolation, `autoRegister()` must wire main-actor objects, a closure loses its isolation, or off-main flows misbehave only in Release.

Evidence tags: **[source]** read in the Factory 3.5.3 source; **[run]** compiled and run against the 3.5.3 sources (Swift 6.4, macOS); **[field]** seen while migrating a large iOS app, not reduced to a minimal case.

<a id="isolated-factories"></a>

## Actor-isolated factories

The factory closure inherits the isolation of the property that defines it, because the closure type is a plain, non-Sendable `() -> T` [source]. Annotate the property; the closure needs nothing.

```swift
@MainActor final class ContentViewModel { init() { } }

extension Container {
    @MainActor var contentViewModel: Factory<ContentViewModel> { self { ContentViewModel() } }
}
```

| Form | Swift 5 mode | Swift 6 mode |
|---|---|---|
| `@MainActor var x: Factory<VM> { self { VM() } }` | clean [run] | clean [run] |
| `@MainActor var x ... { self { @MainActor in VM() } }` | clean, redundant [run] | clean, redundant [run] |
| `var x ... { self { @MainActor in VM() } }` (nonisolated property) | warning: "loses global actor 'MainActor'" [run] | error [run] |
| `var x ... { self { VM() } }` (nonisolated property) | error [run] | error [run] |

Registering from `@MainActor` code needs no annotation either: `Container.shared.contentViewModel.register { MockViewModel() }`.

Custom global actors work the same way: `@BackgroundActor var dataManager: Factory<DataManager> { self { DataManager() } }`. A plain `actor` needs no annotation, because its initializer is nonisolated; resolve it anywhere and `await` its methods.

<a id="resolving"></a>

## Resolving from another isolation

`callAsFunction()` is synchronous and nonisolated, so the closure runs on the caller's executor [source]. The `await` in `await Container.shared.vm()` covers only the `@MainActor` property getter.

```swift
Task.detached {
    let vm = await Container.shared.contentViewModel.resolveOnMainActor()             // 3.2.1
    let dm = await Container.shared.dataManager.resolveOnGlobalActor(BackgroundActor.shared)
}
```

- Both exist only where `T` is `Sendable` (and `P`, for `ParameterFactory`, whose forms are `resolveOnMainActor(_:)` and `resolveOnGlobalActor(_:parameters:)`) [source]. A `@MainActor` class is Sendable.
- `resolveOnGlobalActor` cannot check that you passed the actor the closure needs; pass the right one.
- What happens without them: upstream docs say the closure's isolation check traps. Resolving a `@MainActor` factory from `Task.detached` with Factory 3.5.3 sources did not trap; the initializer ran off the main thread [run, macOS]. Treat off-actor resolution as a bug either way: initializers that assert (UIKit's Main Thread Checker, `MainActor.assumeIsolated`) trap, the rest race silently.

<a id="autoregister-main-actor"></a>

## Main-actor values wired from `autoRegister()`

Problem: a lower module declares a factory whose value is main-actor bound (a coordinator, a navigation entry point), and the app module supplies it. `autoRegister()` is nonisolated and runs on whatever thread first resolves from the container.

- `MainActor.assumeIsolated { }` inside `autoRegister()` traps whenever it runs off main. A `@preconcurrency` conformance inserts the same runtime check [field].
- Registering from a `@MainActor` launch call instead works until something calls `reset(options: .all)` or a test trait creates a fresh container: only `autoRegister()` re-runs, so the registration is gone [field].

Pattern [run]: a nonisolated provider factory whose value is a `@MainActor` closure, plus a `@MainActor` factory that calls it.

```swift
// Lower module
extension Container {
    public var navigatorProvider: Factory<@MainActor () -> Navigating> {
        self { { fatalError("navigatorProvider not registered") } }
    }
    @MainActor public var navigator: Factory<Navigating> { self { self.navigatorProvider()() } }
}

// App module
extension Container: @retroactive AutoRegistering {
    public func autoRegister() {
        navigatorProvider.register { { AppCoordinator.shared.navigator() } }
    }
}
```

Forming the inner `@MainActor` closure needs no main thread, so `autoRegister()` can run anywhere; the closure runs only when a `@MainActor` caller resolves `navigator`. This survives `reset(options: .all)` and fresh `ContainerTrait` containers [run]. A `promised()` provider (`Factory<(@MainActor () -> Navigating)?>`) works the same way if you prefer nil to a trap in Release.

## Service factories that take UI objects

A service whose initializer takes a coordinator or other `@MainActor` object eagerly can have a `@MainActor` factory property while the service type stays nonisolated [field; compiled: run]:

```swift
final class Router {
    let navigator: Navigating
    init(navigator: Navigating) { self.navigator = navigator }
}

extension Container {
    @MainActor var router: Factory<Router> { self { Router(navigator: self.navigator()) } }
}
```

The alternative keeps the property nonisolated and gives the service a lazy `@MainActor () -> Navigating` parameter. Choose the `@MainActor` property when every consumer already resolves on main.

## Silent isolation loss

A closure written in `@MainActor` code but stored in a plain `() -> X` type loses its isolation without any diagnostic, in Swift 6 mode too [run]. Calling it later from another thread runs the main-actor work there. Typical carriers: provider parameters, UI-kit action closures, completion handlers, autoclosures.

```swift
final class Holder: @unchecked Sendable {
    let make: () -> ViewModel                         // plain type: isolation dropped
    init(make: @escaping () -> ViewModel) { self.make = make }
}
@MainActor func build() -> Holder { Holder(make: { ViewModel() }) }   // no warning
```

Retype the receiving parameter and property as `@MainActor () -> X`. Warning counts and a clean Swift 6 build do not find these; search for stored or escaping closure parameters that build main-actor types.

## Nonisolated classes and `dependency()`

Upstream recommends the global `dependency()` functions ([patterns.md](patterns.md#resolution)) for `nonisolated` classes in modules with default `MainActor` isolation, where the property wrappers can misbehave under Swift 6.2.

## Closure types and Sendable

- `VoidFactoryType<T>` is `() -> T`, `ParameterFactoryType<P, T>` is `(P) -> T` [source]. Captured values need not be Sendable.
- A value of either type cannot be stored in or passed to a `@Sendable` slot.
- `Factory<T>` is Sendable when `T` is; `ParameterFactory<P, T>` only when both `P` and `T` are [source].

<a id="locking"></a>

## Locking and Release builds

Resolution takes the container's lock to read options, then the global recursive lock only when `globalLockRequired` [source]:

| FactoryKit build | Global lock taken when |
|---|---|
| With `DEBUG` (Debug configuration) | graph scope is enabled, or tracing is on, or `circularDependencyTesting` is on (the default) |
| Without `DEBUG` (Release, and any configuration that compiles packages without `DEBUG`) | graph scope is enabled |

Scope caches keep their own locks, including a per-key lock around creating cached, shared and singleton instances (3.4.0), so two threads resolving one cached key get one instance.

Consequences:

- In Debug, nearly every resolution serializes on the global lock. Outside Debug, unscoped factory closures run concurrently. A thread-unsafe initializer that Debug's serialization hid can race only in Release. Smoke-test off-main flows in a Release build.
- To exercise the Release path under Thread Sanitizer in a Debug build, set `Container.shared.manager.circularDependencyTesting = false`, keep `trace` off and enable no graph scope [field].
- Graph scope takes the global lock on every resolution: see [patterns.md](patterns.md#graph).
