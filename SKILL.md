---
name: factory-di
description: "Swift dependency injection with hmlongco/Factory 3.x, with a 2.x reference: containers, scopes, registration, @MainActor factories, SwiftUI scene containers, previews and test isolation. Use for import FactoryKit, FactoryTesting or Factory, @Injected and the other property wrappers, Container, SharedContainer, ParameterFactory, ContainerTrait, promised(), resolveOnMainActor(), and .cached/.shared/.singleton/.graph scopes. Not for Swinject, Needle or Android DI."
---

# Factory DI (hmlongco/Factory)

## Step 1: read the Factory version

Before writing, reviewing or debugging Factory code, find the resolved version. Skip this step when the version is already known in this session.

```bash
find . -name Package.resolved -not -path '*/.build/*' -not -path '*/DerivedData/*' \
  -exec grep -i -h -A6 'hmlongco/factory' {} + | grep -E '"(version|branch|revision)"' | sort | uniq -c
```

The step is done when you hold a version number such as `3.5.3`. Without one:

- A pin to a branch or revision has no `version`: read the requirement in `Package.swift` or the Xcode project, or ask.
- No `Package.resolved`: the requirement decides (`from: "2.5.3"` resolves to 2.x).
- `Podfile.lock` lists Factory, or sources say `import Factory`: 2.x (3.x is SPM only and has no `Factory` module).
- No Factory anywhere yet: use the latest 3.x.

Then branch:

- **2.x**: read [references/v2.md](references/v2.md) now. Where it differs, it overrides the rules below.
- **3.x**: the rules below apply. Keep the minor version in mind: several rules carry the tag they start at.

## 3.x baseline

Factory 3.5.3, `swift-tools-version` 6.1, iOS 15 / macOS 12 / tvOS 15 / watchOS 9 (from 3.4.0; 3.0.0 to 3.3.2 support iOS 13), Swift Package Manager only (CocoaPods dropped in 3.0.0), `import FactoryKit`.

## What models get wrong

1. **`import FactoryKit`, always.** The `Factory` module was removed in 3.0.0. Link the `FactoryKit` product, or `FactoryKitDynamic` when dynamic frameworks share Factory, and never both in one graph. Code imports `FactoryKit` either way ([wiring.md](references/wiring.md#linking)).

2. **`@MainActor` goes on the factory property, and only there (3.x; 2.x needs it on the closure too, see [v2.md](references/v2.md)).**

   ```swift
   extension Container {
       @MainActor var contentViewModel: Factory<ContentViewModel> { self { ContentViewModel() } }
   }
   Container.shared.contentViewModel.register { MockViewModel() }   // from @MainActor code
   ```

   `self { @MainActor in ... }` under a nonisolated property is a warning in Swift 5 mode and an error in Swift 6 mode; under a `@MainActor` property it is redundant. Full rules, global actors and test transforms: [concurrency.md](references/concurrency.md).

3. **Resolution runs on the caller's executor.** `callAsFunction()` is synchronous and nonisolated, so `await Container.shared.vm()` awaits only the property getter and then builds the `@MainActor` object wherever the caller runs. From another isolation, write `await Container.shared.vm.resolveOnMainActor()` (3.2.1).

4. **`.graph` needs opt-in (3.3.0).** Set `container.manager.graphScopeEnabled = true` or `defaultScope = .graph`. Evaluating a `.graph` modifier turns it on for the whole container, which then takes the global lock on every resolution, in Release too ([patterns.md](references/patterns.md#graph)).

5. **`reset()` means `reset(options: .all)`.** It clears registrations, contexts, the container's caches, `defaultScope`, the container decorator, `graphScopeEnabled` and `promiseTriggersError`, then re-runs `autoRegister()` on the next resolution. Name the option: `container.reset(options: .scope)`. A factory's own reset takes no label: `container.myService.reset(.scope)`.

6. **Singletons are global.** `push()`/`pop()` and container resets leave them alone. Reset with `Scope.singleton.reset()` or `container.mySingleton.reset(.scope)`. A factory reset clears a singleton only when `.singleton` is set on the factory; a singleton scoped only through `manager.defaultScope` requires `Scope.singleton.reset()` ([wiring.md](references/wiring.md#auto-registering)).

7. **A matching context beats every registration.** In a test run, an `.onTest { }` on the factory wins over any `.register { }`, with or without `.once()`. Inline modifiers also re-run on each property access, so a later `.onTest` override is lost unless the definition ends in `.once()` ([wiring.md](references/wiring.md#contexts)).

8. **Wire in `autoRegister()`.** It is the only setup that re-runs after `reset(options: .all)` or `.registration`, and in each fresh container a test trait creates. Registrations made once at app launch vanish there. Inside `autoRegister()`, `.register` leaves scope caches alone, singletons included ([wiring.md](references/wiring.md#auto-registering)).

9. **`@Injected` in an `@Observable` class needs `@ObservationIgnored`.** For an `@Observable` view model in a view, use `@InjectedObservable`, never `@InjectedObject`.

10. **`FactoryTesting` belongs in test targets only.** It compiles only with `DEBUG` and `#if compiler(>=6.1)`. List it, not `FactoryKit`, as the test target's dependency; under `FactoryKitDynamic`, skip it and copy `ContainerTrait.swift` into the test target ([testing.md](references/testing.md#setup)).

11. **Factory closures are plain `() -> T` and `(P) -> T`.** They are neither `@Sendable` nor `@isolated(any)`: captures need not be Sendable, and a stored factory closure cannot be passed where `@Sendable` is required.

12. **Some manager settings exist only in DEBUG builds of FactoryKit:** `trace`, `logger`, `circularDependencyTesting`, `promiseTriggersError`. Wrap their use in `#if DEBUG`.

## Templates

```swift
import FactoryKit

extension Container {
    var myService: Factory<MyServiceProtocol> { self { MyService() }.cached }
    var loader: ParameterFactory<Int, Loader> { self { Loader(id: $0) } }
}

final class MyViewModel {
    @Injected(\.myService) private var service
    private let loader = dependency(\.loader, parameter: 42)
}

Container.shared.myService { MockService() }                       // registration sugar (3.2.0)
Container.shared { $0.myService { MockService() } }                // container sugar (3.2.0)

@Test(.container { $0.myService { MockService() } })
func loads() async { ... }
```

## Where to read next

- **Defining factories, resolution, `dependency()`, property wrappers, scopes and `.graph`, `ParameterFactory`, custom containers, reset, circular dependencies**: [references/patterns.md](references/patterns.md)
- **`@MainActor` and global-actor factories, `resolveOnMainActor()`, main-actor values wired from `autoRegister()`, lost isolation, locking in Release builds**: [references/concurrency.md](references/concurrency.md)
- **SwiftUI wrappers, `@Observable`, per-scene containers, `withContainer`, previews**: [references/swiftui.md](references/swiftui.md)
- **Tests: `ContainerTrait`, mocks, actor-isolated transforms, XCTest, singletons, `FactoryKitDynamic` test setup**: [references/testing.md](references/testing.md)
- **Modules, static and dynamic linking, `promised()`, `AutoRegistering`, contexts, `.once()`, decorators, tracing**: [references/wiring.md](references/wiring.md)
- **A 2.x project**: [references/v2.md](references/v2.md)

<a id="wrappers"></a>

## Property wrappers

| Wrapper | Resolves | Type | Notes |
|---|---|---|---|
| `@Injected` | Owner's init | `T` | Default for classes; non-mutating getter |
| `@LazyInjected` | First access | `T` | Lock-guarded, non-mutating getter (3.0.5) |
| `@WeakLazyInjected` | First access | `T?` | Weak reference; parent and delegate links; lock-guarded, non-mutating getter (3.0.5) |
| `@DynamicInjected` | Every access | `T` | Pair with a scope when state matters; non-mutating getter |
| `@InjectedObject` | First read (3.5.0; earlier, when SwiftUI installs the view's state) | `T: ObservableObject` | SwiftUI; scene container aware (3.5.0) |
| `@InjectedObservable` | First read | `T: Observable` | SwiftUI, iOS 17; scene container aware (3.5.0) |
| `@InjectedContainer` | Owner's init | `C: SharedContainer` | In a SwiftUI view, the scene's container (3.5.1); otherwise the `C.shared` captured at init |

Only `@InjectedObject`, `@InjectedObservable` (3.5.0) and `@InjectedContainer` (3.5.1) see a SwiftUI scene container; the rest always use their container type's `shared` instance (`Container.shared`, `MyContainer.shared`).

<a id="scopes"></a>

## Scopes

| Scope | Lifetime | Cache | Reset |
|---|---|---|---|
| `.unique` | None (default) | None | None |
| `.cached` | Until reset | Container | `container.reset(options: .scope)` |
| `.shared` | While someone holds it | Container, weak | Releases itself |
| `.singleton` | Process | `Scope.singleton`, global | `Scope.singleton.reset()` |
| `.graph` | One resolution cycle | Global graph cache | Needs `graphScopeEnabled` (3.3.0) |

## Choosing

- **Injection:** constructor injection or `@Injected` in classes; `@LazyInjected` to defer or break a cycle; `@DynamicInjected` for a fresh value per read; `ParameterFactory` with `container.x(param)` or `dependency(\.x, parameter:)`, since wrappers take no parameters; `@InjectedObservable` or `@InjectedObject` for a view-owned view model.
- **Scope:** `.unique` for stateless or cheap types; `.cached` or a custom scope for session state; `.shared` for "alive while used"; `.singleton` only for truly process-wide state, since it complicates tests; `.graph` only when one resolution chain resolves the same factory twice and must share it.

## Defaults

- Factory definitions are computed properties, never stored or `lazy`.
- `self { }` over `Factory(self) { }`; protocol return types over concrete ones.
- Custom scopes are `static let`. A custom `SharedContainer` is a `final class` whose `shared` is `@TaskLocal static var` (needed by `ContainerTrait`) or `static let`.
- `extension Container: @retroactive AutoRegistering` when the conformance lives outside FactoryKit's module.
- Contexts go in `autoRegister()`, not inline in definitions.
- `promised()` for factories another module implements.
- Generated tests always isolate the container: `ContainerTrait` in Swift Testing, `push()`/`pop()` in XCTest.
