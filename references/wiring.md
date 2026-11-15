# Factory Wiring and Composition (3.x)

> **Read this file when**: wiring several modules, choosing between the `FactoryKit` and `FactoryKitDynamic` products, using `promised()` or `AutoRegistering`, adding contexts or `.once()`, adding decorators, or tracing resolutions.

## Multi-Module Architecture

Protocol and implementation in one module:

```swift
public protocol AccountLoading { func load() -> [Account] }

extension Container {
    public var accountLoader: Factory<AccountLoading> { self { AccountLoader() } }
}
```

Protocol in one module, implementation in another: the lower module promises the factory, and a module that sees both registers it.

```swift
// Lower module
extension Container {
    public var accountLoader: Factory<AccountLoading?> { promised() }
}

// App module
extension Container: @retroactive AutoRegistering {
    public func autoRegister() {
        accountLoader.register { AccountLoader() }
    }
}
```

`promised()` returns `Factory<T?>` (or `ParameterFactory<P, T?>`). Resolved unregistered, it calls `fatalError` in DEBUG builds while `manager.promiseTriggersError` is true (the default outside previews), and returns `nil` otherwise. Main-actor values provided this way: [concurrency.md](concurrency.md#autoregister-main-actor).

Third-party libraries go behind your own protocol, with an adaptor registered as the factory's implementation.

Upstream's Modules article says `public import FactoryKit` in a module that owns all Factory definitions re-exports FactoryKit to its consumers. It does not: `public import` (SE-0409) only allows FactoryKit types in that module's public API, and consumers still need `import FactoryKit`. Only the underscored `@_exported import FactoryKit` re-exports.

<a id="linking"></a>

## Linking: FactoryKit or FactoryKitDynamic

One process needs exactly one copy of FactoryKit, or registrations made against one `Container.shared` are invisible to code linked against another.

| Graph | Product |
|---|---|
| Single app target, or static modules linked into one binary | `FactoryKit` (default) |
| Dynamic frameworks, more than one of which (or one plus the app) uses Factory | `FactoryKitDynamic` (3.0.2): one shared dylib |

- Sources import `FactoryKit` with either product.
- Never mix the two products in one dependency graph; SwiftPM does not diagnose it.
- With `FactoryKitDynamic`, tests vendor `ContainerTrait.swift` instead of linking FactoryTesting ([testing.md](testing.md#setup)).
- Since 3.0.0, type keys use `ObjectIdentifier`, so duplicated copies no longer share keys by type name; `FactoryKitDynamic` is the fix.
- FactoryKit declares `extension StaticString: @retroactive Hashable` publicly (3.3.0). A client's own `StaticString` `Hashable` or `Equatable` conformance now collides with it.

<a id="auto-registering"></a>

## AutoRegistering

`autoRegister()` runs before the first resolution or registration on each container instance, and again after `reset(options: .all)` or `.registration`. It runs on whatever thread triggers it, under the container's lock.

```swift
extension Container: @retroactive AutoRegistering {
    public func autoRegister() {
        accountLoader.register { AccountLoader() }
        analytics.onTest { MockAnalytics() }
        myService.onPreview { PreviewService() }
        manager.defaultScope = .cached
    }
}
```

- `@retroactive` silences the warning about conforming an imported type to an imported protocol.
- Registrations here clear no scope cache, singletons included. Outside `autoRegister()`, `.register` clears the factory's cached instance, but only when the definition names a scope: a factory scoped only by `manager.defaultScope` keeps its cached instance until `reset(.scope)`, or `Scope.singleton.reset()` when the default scope is `.singleton`.
- Settings that `reset(options: .all)` clears (`defaultScope`, `graphScopeEnabled`, the container decorator) belong here, so they come back after a reset.

<a id="contexts"></a>

## Contexts

| Modifier | Applies when | Registered in |
|---|---|---|
| `.onArg("x")`, `.onArgs([...])` | `ProcessInfo.processInfo.arguments` contains it, or a runtime argument set with `FactoryContext.setArg` matches | all builds |
| `.onPreview` | `XCODE_RUNNING_FOR_PREVIEWS` is `"1"` | DEBUG builds only |
| `.onTest` | `XCTestConfigurationFilePath` is set, or the process name contains `xctest` or `swiftpm-testing-helper` | DEBUG builds only |
| `.onSimulator` | `SIMULATOR_UDID` is set | all builds |
| `.onDevice` | `SIMULATOR_UDID` is not set | all builds |
| `.onDebug` | the FactoryKit build has `DEBUG` | DEBUG builds only |

"DEBUG builds only": in a FactoryKit build without `DEBUG`, the modifier does nothing. Wrap Release-unsafe mocks registered with `.onArg` in `#if DEBUG` yourself.

Precedence, first match wins: arguments, runtime arguments, preview, test, simulator, device, debug, then the registration, then the original factory. **A matching context therefore beats any `.register`.** In a test run with `.onTest` defined, `container.x.register { Mock() }` has no effect, with or without `.once()`.

```swift
FactoryContext.setArg("dark", forKey: "theme")
FactoryContext.removeArg(forKey: "theme")

extension Container {
    var theme: Factory<Theme> {
        self { StandardTheme() }
            .onArg("light") { LightTheme() }
            .onArg("dark") { DarkTheme() }
    }
}
```

### Inline modifiers and `.once()`

Modifiers inside a definition re-run on every access of the computed property. A later override of the same kind, such as a test's own `.onTest { }`, is replaced on the next access:

```swift
extension Container {
    var myService: Factory<MyServiceProtocol> { self { RealService() }.onTest { TestService() } }
}

Container.shared.myService.onTest { SpecialMock() }
Container.shared.myService()          // TestService: the inline .onTest re-applied
```

`.once()` makes every modifier before it apply only on the first access:

```swift
var myService: Factory<MyServiceProtocol> {
    self { RealService() }
        .singleton
        .onTest { TestService() }
        .once()
}

Container.shared.myService.onTest { SpecialMock() }     // sticks
```

To override per test:

- Define contexts in `autoRegister()` instead of inline. A test can then call `.onTest { }` again, or `reset(.context)` and `register`.
- Or end the definition with `.once()`, as above; then `reset(.context)` followed by `register` also works.
- After changing a scoped factory's context, also `reset(.scope)` so a cached instance does not hide the change.

## Decorators

```swift
var myService: Factory<MyServiceProtocol> {
    self { MyService() }
        .cached
        .decorator { service in print("resolved \(service)") }            // every resolution, cache hits included
}

var tracked: Factory<Tracker> {
    self { Tracker() }.cached.decorator { tracker, instantiated in        // 3.0.0
        if instantiated { tracker.start() }                                // only for new instances
    }
}

Container.shared.decorator { instance in print("container resolved \(type(of: instance))") }
Container.shared.decorator(nil)
```

- Since 3.1.0 a factory decorator **replaces** the container decorator for that factory; the container decorator runs only for factories without their own.
- A factory decorator closure is `@Sendable`; the container decorator is a plain `(Any) -> Void`.
- `reset(options: .all)` removes the container decorator.

## Tracing and Logging

```swift
#if DEBUG
Container.shared.manager.trace = true                         // global, all containers
Container.shared.manager.logger = { message in os_log("%{public}s", message) }
#endif
```

Each trace line holds the depth, `ContainerType.factoryName<Type>`, then a code, the object's address and its type. Codes [source]:

| Code | Meaning |
|---|---|
| `F` | New instance from the original factory |
| `R` | New instance from a `.register` registration |
| `O` | New instance from a context override (`.onTest`, `.onArg`, ...) |
| `C` | Returned from a scope cache |

Upstream's Debugging article shows an `N:` prefix; the code never emits it.

Circular-dependency detection: [patterns.md](patterns.md#circular).

## Functional Injection

```swift
extension Container {
    var add: Factory<(Int, Int) -> Int> { self { { $0 + $1 } } }
}

let sum = Container.shared.add()(2, 3)
Container.shared.add.register { { _, _ in 42 } }
```
