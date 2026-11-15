# Factory and SwiftUI (3.x)

> **Read this file when**: using Factory in SwiftUI views, integrating `@Observable` or `ObservableObject` view models, giving each window or scene its own container, or setting up previews.

## @InjectedObservable and @Observable

```swift
@MainActor @Observable
final class ContentViewModel {
    @ObservationIgnored @Injected(\.myService) private var service
    var results: [Item] = []
    func load() async { results = await service.fetch() }
}

extension Container {
    @MainActor var contentViewModel: Factory<ContentViewModel> { self { ContentViewModel() } }
}

struct ContentView: View {
    @InjectedObservable(\.contentViewModel) var viewModel
    var body: some View {
        List(viewModel.results) { Text($0.name) }
            .task { await viewModel.load() }
    }
}
```

- iOS 17. Holds the value in `@State`, resolves on the first read of `wrappedValue` (in `body`), once per view lifetime.
- Resolves from the scene container when one is installed, else `Container.shared` (3.5.0).
- `$viewModel` is a `Binding` whose setter does nothing.
- `@InjectedObservable(ContentViewModel())` takes an instance directly, bypassing Factory.

## @InjectedObject and ObservableObject

```swift
@MainActor
final class ContentViewModel: ObservableObject {
    @Injected(\.myService) private var service
    @Published var results: [Item] = []
}

struct ContentView: View {
    @InjectedObject(\.contentViewModel) var viewModel
    var body: some View { List(viewModel.results) { Text($0.name) } }
}
```

- Since 3.5.0 it resolves on the first read of `wrappedValue`, from the scene container when one is installed; a `StateObject` holds a wrapper that forwards the model's `objectWillChange`. Before 3.5.0 it resolved from `Container.shared` through `StateObject`'s deferred initial value, when SwiftUI installed the view's state. Neither resolves in the view's `init`.
- `$viewModel` gives `ObservedObject` bindings.
- Use it only with `ObservableObject`; an `@Observable` type goes with `@InjectedObservable`.

A view model that resolves its own dependencies can also be owned directly: `@StateObject private var viewModel = ContentViewModel()` or `@State private var viewModel = ContentViewModel()`. Before the iOS 27 SDK, where `@State` became a macro that defers the value, the `@State` value is built in every view `init`; `@StateObject` defers it until SwiftUI installs the view's state. Either way its `@Injected` dependencies come from `Container.shared`, never a scene container (see [When withContainer Is Too Late](#too-late)).

## @ObservationIgnored

In an `@Observable` class, every property wrapper property needs `@ObservationIgnored`. Without it the macro's synthesized storage collides with the wrapper's (`invalid redeclaration of synthesized property '_service'`).

```swift
@Observable final class MyViewModel {
    @ObservationIgnored @Injected(\.service) private var service
    var data: [String] = []           // observed
}
```

Migration from `ObservableObject`: `@Published var x` becomes `var x`; `@Injected` gains `@ObservationIgnored`; `@InjectedObject` becomes `@InjectedObservable`; `@StateObject` becomes `@State`; `@ObservedObject` becomes a plain property.

## Per-Scene Containers

`Container.shared` is process-wide: with several windows (iPad Split View, Stage Manager, Mac), every scene shares its registrations and `.cached` instances. Since 3.5.0 a scene can install its own container. On 3.5.0 install it with `.environment(\.container, sceneContainer)`; `.withContainer(instance)`, custom container types and a scene-aware `@InjectedContainer` arrived in 3.5.1:

```swift
struct SceneRoot: View {
    @State private var sceneContainer = Container()      // in the scene root, not in App
    var body: some View {
        ContentView()
            .withContainer(sceneContainer)              // 3.5.1; or .environment(\.container, sceneContainer)
    }
}

struct ContentView: View {
    @InjectedContainer var container                    // the scene's Container, else Container.shared
    @InjectedContainer(MyContainer.self) var mine       // a custom container type
    @Environment(\.container) var envContainer          // default Container only
}
```

What follows the scene container: `@InjectedObservable`, `@InjectedObject`, `@InjectedContainer`, `@Environment(\.container)`. What does not: `@Injected`, `@LazyInjected`, `@WeakLazyInjected`, `@DynamicInjected`, `dependency()` and `Container.shared.x()`. They always use their container type's `shared` instance.

So that a view model's own dependencies come from the same scene, pass the container in from the factory:

```swift
extension Container {
    @MainActor var contentViewModel: Factory<ContentViewModel> { self { ContentViewModel(container: self) } }
}

@MainActor @Observable
final class ContentViewModel {
    private let service: MyServiceProtocol
    init(container: Container) { service = container.myService() }
}
```

Scope behaviour: `.cached` and `.shared` live on the container, so they are per scene; `.singleton` stays global and is shared by every scene. The environment, and `@InjectedContainer`, are not available in a view's `init`; read there, they return `Container.shared`.

## Previews

Register on the container the view will resolve from. For views that resolve through `@InjectedObservable` or `@InjectedObject`:

```swift
#Preview {
    ContentView()
        .withContainer(\.myService) { MockService() }               // one factory
}

#Preview {
    ContentView()
        .withContainer {                                            // several
            $0.myService.register { MockService() }
            $0.analytics.register { MockAnalytics() }
        }
        .environment(\.container, Container())                     // isolated: must sit outside withContainer
}
```

- Without a scene container, `withContainer { }` registers on `Container.shared`, which can leak into other previews in the same process.
- `withContainer` changes the container it finds in the environment, so it must be applied inside (before, in modifier order) the modifier that installs the container. Reversed, it silently registers on `Container.shared`.
- Custom containers: `.withContainer(MyContainer.self) { ... }` or `.withContainer(\MyContainer.myService) { ... }`, inside `.withContainer(MyContainer())`.

Other forms:

```swift
#Preview {
    Container.shared { $0.myService { MockService() } }   // registers at once; returns EmptyView (3.2.0)
    ContentView()
}
```

- Deprecated setup forms: [patterns.md](patterns.md#registering).
- `Factory.preview { }` (`container.myService.preview { MockService() }`) is an unconditional `register` that returns `EmptyView`, not a previews-only override. It is not deprecated.
- The previews-only override is the `.onPreview { }` context, registered in DEBUG builds and preferably from `autoRegister()`:

```swift
extension Container: @retroactive AutoRegistering {
    public func autoRegister() {
        myService.onPreview { PreviewService() }
    }
}
```

<a id="too-late"></a>

## When withContainer Is Too Late

`ContentView().withContainer { ... }` builds `ContentView` first; the registrations run later, when SwiftUI renders. Anything resolved in the view's `init`, meaning `@Injected` properties and view models created there with their own `@Injected` dependencies, already holds the live service. Nothing warns.

Fixes, best first:

1. Resolve the view model through `@InjectedObservable` or `@InjectedObject` and pass it the container (above).
2. Register before the view is built:

```swift
#Preview {
    let container = Container()
    let _ = container.myService.register { MockService() }
    Container.$shared.withValue(container) {          // scopes Container.shared while init runs
        ContentView()
            .withContainer(container)
    }
}
```

The `withValue` scope covers only construction: a later `@LazyInjected` read or button action uses the real `Container.shared` again.

## Choosing a Wrapper

| Situation | Use |
|---|---|
| View owns an `@Observable` view model | `@InjectedObservable(\.vm)` |
| View owns an `ObservableObject` view model | `@InjectedObject(\.vm)` |
| View needs the scene's container | `@InjectedContainer` |
| Parent owns the model | Resolve in the parent, pass it down |
| Non-view class | `@Injected`, `@LazyInjected`, `@DynamicInjected`, `@WeakLazyInjected` ([SKILL.md](../SKILL.md#wrappers)) |
