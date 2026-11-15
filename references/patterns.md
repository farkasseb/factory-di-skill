# Factory Patterns and Core APIs (3.x)

> **Read this file when**: defining factories, resolving dependencies, choosing a property wrapper or scope, using `.graph` or `ParameterFactory`, creating custom containers, resetting state, or breaking circular dependencies.

## Defining a Factory

Factory definitions are **computed properties** on container extensions, never stored or `lazy`. A `Factory` is a lightweight value rebuilt on every access, and its modifiers re-apply each time; registrations and caches live in the container's manager.

```swift
extension Container {
    var myService: Factory<MyServiceProtocol> { self { MyService() } }              // preferred
    var other: Factory<OtherProtocol> { Factory(self) { Other() } }                 // same thing, longer
    var scoped: Factory<MyServiceProtocol> { self { MyService() }.cached }
}
```

Resolve dependencies inside the closure from `self`, not `Container.shared`, so the factory works for any container instance (per-scene containers, passed test containers):

```swift
extension Container {
    var viewModel: Factory<ContentViewModel> { self { ContentViewModel(service: self.myService()) } }
}
```

`@MainActor` and global-actor factories: [concurrency.md](concurrency.md#isolated-factories).

<a id="registering"></a>

## Registering

```swift
Container.shared.myService.register { MockService() }
Container.shared.myService { MockService() }                     // same, sugar (3.2.0)
Container.shared {                                               // several at once (3.2.0)
    $0.myService { MockService() }
    $0.network { MockNetwork() }
}
let container = Container()
container { $0.myService { MockService() } }
```

The sugar forms return `EmptyView` where SwiftUI is available, so they also work as a statement inside a `#Preview` body. `container.with { }`, `Container.shared.preview { }` and `Container.preview { }` are deprecated (3.2.0) in favour of `container { }`. The async `container { }` overload returns the container; the synchronous one does not, so write `let c = Container(); c { ... }` rather than assigning the result.

<a id="resolution"></a>

## Resolving

```swift
let a = Container.shared.myService()                    // callAsFunction
let b = Container.shared.myService.resolve()            // explicit, same result
let c = dependency(\.myService)                         // global function, Container.shared (3.0.0)
let d = dependency(\MyContainer.myService)              // C.shared
let e = dependency(\.loader, parameter: 42)             // ParameterFactory

final class MyViewModel {
    @Injected(\.myService) private var service              // resolved in the owner's init
    @Injected(\MyContainer.myService) private var other     // custom container
    let service2: MyServiceProtocol
    init(container: Container) { service2 = container.myService() }   // constructor injection
}
```

The global `resolve(\.x)` is deprecated (3.0.0); use `dependency(\.x)`. `Factory.resolve()` and `$wrapper.resolve()` are not deprecated.

## Property Wrappers

The wrapper table is in [SKILL.md](../SKILL.md#wrappers). `@LazyInjected` and `@WeakLazyInjected` work in structs and under concurrent first access since 3.0.5. SwiftUI wrappers: [swiftui.md](swiftui.md).

Projected values:

- `$injected.resolve(reset: .scope)` re-resolves (mutating on `@Injected`); `$injected.factory` returns the `Factory`.
- `$lazy.resolvedOrNil()` checks without resolving; useful in `deinit`.
- `$dynamic` is the `Factory` itself.

## Scopes

The scope table is in [SKILL.md](../SKILL.md#scopes). Custom scopes, time to live and the default scope:

```swift
extension Scope {
    static let session = Cached()          // `let`, never `var`
}

var myService: Factory<MyServiceProtocol> { self { MyService() }.scope(.session) }
var token: Factory<Token> { self { Token() }.cached.timeToLive(300) }   // seconds

Container.shared.manager.reset(scope: .session)      // only this scope's items, this container
container.manager.defaultScope = .cached             // scope for factories that name none
```

`.cached` and `.shared` are per container, so each scene container or test container has its own; `.singleton` is shared by all containers.

<a id="graph"></a>

## Graph Scope

`.graph` hands one instance to every factory that resolves it within a single resolution cycle:

```swift
extension Container {
    var consumer: Factory<Consumer> { self { Consumer(id: self.idProvider(), value: self.valueProvider()) } }
    var idProvider: Factory<IDProviding> { self { self.common() } }
    var valueProvider: Factory<ValueProviding> { self { self.common() } }
    private var common: Factory<CommonService> { self { CommonService() }.graph }
}
```

Since 3.3.0 graph scope must be enabled on the container:

```swift
Container.shared.manager.graphScopeEnabled = true    // or:
Container.shared.manager.defaultScope = .graph       // also sets the flag
```

- If you skip it, evaluating `.graph` sets the flag lazily and DEBUG builds log `Graph scope requested on container where graphScopeEnabled was false. Results indeterminate.` The resolution that first evaluates `.graph` started without the flag and may not share the instance [inferred from source].
- The flag is read on the container whose factory roots the cycle. A cycle rooted in a container without the flag that resolves another container's `.graph` factories may not share them [inferred from source].
- `reset(options: .all)` clears the flag; set it again in `autoRegister()`.
- An enabled container takes the global lock on every resolution, Release included ([concurrency.md](concurrency.md#locking)).

Drop `.graph` when no chain resolves the same factory twice. When sharing beyond one cycle is acceptable, `.cached` gives the same instance without the cost.

## ParameterFactory

```swift
extension Container {
    var loader: ParameterFactory<Int, Loader> { self { Loader(id: $0) } }
    var pair: ParameterFactory<(Int, String), Item> { self { Item(count: $0.0, name: $0.1) } }
}

let l1 = Container.shared.loader(42)
let l2 = dependency(\.loader, parameter: 42)
Container.shared.loader.register { MockLoader(id: $0) }
```

- No property wrapper takes parameters: resolve directly or with `dependency(_:parameter:)`.
- A scoped `ParameterFactory` caches the first result for every parameter. Add `.scopeOnParameters` (requires `P: Hashable`) to cache per parameter value: `self { Loader(id: $0) }.scopeOnParameters.cached`.
- `ParameterFactory` is Sendable only when `P` and `T` are.

## Custom Containers

```swift
public final class MyContainer: SharedContainer {
    @TaskLocal public static var shared = MyContainer()   // required for ContainerTrait and $shared.withValue
    // public static let shared = MyContainer()           // when no test isolation is needed
    public let manager = ContainerManager()
    public init() {}
}

extension MyContainer {
    var myService: Factory<MyServiceProtocol> { self { MyService() }.cached }
}
```

A bare `static var shared` is a concurrency error in Swift 6 mode.

<a id="circular"></a>

## Circular Dependencies

In DEBUG builds of FactoryKit, re-entering the same factory on the same container during one resolution is fatal, with the chain logged:

```text
FACTORY: Circular dependency on Container.serviceA
```

Break the cycle with `@LazyInjected` or `@WeakLazyInjected` on one side, or better, extract the shared behaviour into a third type.

```swift
#if DEBUG
Container.shared.manager.circularDependencyTesting = false   // global, all containers
#endif
```

Upstream's DocC article calls this property `circularDependencyTestingEnabled`; that name does not exist in the source.

<a id="reset"></a>

## Reset

| Option | Container `reset(options:)` | Factory `reset(_:)` |
|---|---|---|
| `.all` (default) | Registrations, contexts, scopes and per-factory options; container caches; `defaultScope`, container decorator, `graphScopeEnabled`, `promiseTriggersError`; re-arms `autoRegister()` | That factory's options and cached instance |
| `.registration` | Registrations only; re-arms `autoRegister()` | Its registration |
| `.context` | Contexts only | Its contexts |
| `.scope` | Container caches | Its cached instance (singletons included, unless the singleton scope comes only from `defaultScope`) |
| `.none` | Nothing | Nothing |

```swift
container.reset(options: .scope)            // container: labelled
container.manager.reset(options: .scope)    // same
container.myService.reset(.scope)           // factory: unlabelled
container.manager.reset(scope: .cached)     // one scope in this container
Scope.singleton.reset()                     // all singletons
```
