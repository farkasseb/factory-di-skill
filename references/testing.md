# Testing with Factory (3.x)

> **Read this file when**: writing unit tests, registering mocks, running Swift Testing in parallel, registering `@MainActor` mocks in a trait, testing singletons, setting up XCTest, or adding FactoryTesting to a package.

## Swift Testing with ContainerTrait

`.container` gives each test its own `Container.shared` and its own copy of `Scope.singleton`, through `@TaskLocal`, so tests can run in parallel:

```swift
import Testing
import FactoryKit                        // FactoryTesting does not re-export it
import FactoryTesting
@testable import MyApp

@Suite(.container)                      // recursive: every test and child suite gets a fresh container
struct AccountTests {
    @Test func loaded() async {
        Container.shared.accountService { MockAccountService() }
        let vm = Container.shared.accountViewModel()
        await vm.load()
        #expect(vm.isLoaded)
    }
}

struct OtherTests {
    @Test(.container) func isolated() async { }
    @Test func shared() async { }       // no trait: the process-wide container, not isolated
}
```

Each fresh container runs `autoRegister()` again before its first resolution, so wiring done there is present in every test; registrations made once at app launch are not.

## Registering in the Trait

```swift
@Test(.container {
    $0.accountService { MockAccountService() }
    $0.networkService { MockNetwork() }
})
func loaded() async { ... }
```

The transform is `@Sendable @isolated(any) (C) async -> Void`. It runs inside the test's container scope, before the test body.

## Actor-Isolated Factories in Traits

Given `@MainActor var viewModel: Factory<ContentViewModel> { self { ContentViewModel() } }`, make the transform itself `@MainActor`:

```swift
@Test(.container { @MainActor c in c.viewModel.register { MockViewModel() } })
func viewModel() async { ... }

@Test(.container { @MainActor in $0.viewModel { MockViewModel() } })      // same, $0 form
func viewModel2() async { ... }
```

Both compile in Swift 6 mode against Factory 3.5.3; the second is the form upstream's own tests use. `await MainActor.run { }` inside a nonisolated transform also works. Two forms that do not:

- `{ await $0.viewModel.register { MockViewModel() } }`, the form upstream's Testing article shows: error, the mock's `@MainActor` initializer is called from the nonisolated transform.
- `{ await $0.viewModel.register { @MainActor in MockViewModel() } }`, the 2.x form: error in Swift 6 mode ("loses global actor 'MainActor'").

Resolve isolated factories from the matching isolation too: mark the test or suite `@MainActor`, or use `await Container.shared.viewModel.resolveOnMainActor()` ([concurrency.md](concurrency.md#resolving)).

## Custom and Multiple Container Traits

A custom container needs `@TaskLocal static var shared` and its own trait, defined in the test target:

```swift
extension Trait where Self == ContainerTrait<MyContainer> {
    static var myContainer: ContainerTrait<MyContainer> {
        .init(shared: MyContainer.$shared, container: .init())
    }
}

@Test(.container, .myContainer { $0.service { MockService() } })
func both() async {
    let a = Container.shared.service()
    let b = MyContainer.shared.service()
}
```

If mocks seem ignored, check for a second copy of FactoryKit ([wiring.md](wiring.md#linking)), and assert that the code under test resolves a mock registered in the trait.

## XCTest

Push and pop the shared container per test:

```swift
final class MyTests: XCTestCase {
    override func setUp() {
        super.setUp()
        Container.shared.manager.push()
        Container.shared.setupMocks()
    }
    override func tearDown() {
        Container.shared.manager.pop()
        super.tearDown()
    }
    func testLoads() async {
        Container.shared.service { MockService() }
        let vm = Container.shared.viewModel()
        await vm.load()
        XCTAssertTrue(vm.isLoaded)
    }
}
```

`pop()` restores registrations, options, container caches, `defaultScope`, the container decorator, `graphScopeEnabled` and `promiseTriggersError`. It does not touch singletons.

Alternatives:

- `Container.shared.reset(options: .scope)` in `tearDown` clears cached instances only ([patterns.md](patterns.md#reset)).
- A passed container: `let container = Container(); container.service { MockService() }; let vm = MyViewModel(container: container)`.
- Parallel XCTest: run the test body inside `Container.$shared.withValue(Container()) { ... }`.

```swift
extension Container {
    func setupMocks() {
        myService { MockService() }
        network { MockNetwork() }
    }
}
```

## Singletons

Singletons are global: `push()`/`pop()` and container resets leave them alone. `ContainerTrait` handles them by running each test inside `Scope.$singleton.withValue(Scope.singleton.clone())`. The clone copies the cache, so a singleton resolved before the trait's scope began is the same instance in every test.

```swift
Scope.singleton.reset()                              // all singletons
Container.shared.mySingleton.reset(.scope)           // one singleton set with .singleton on the factory (no label)
Container.shared.mySingleton.register { Mock() }     // clears that singleton's cache, outside autoRegister()
```

<a id="setup"></a>

## FactoryTesting Setup

```swift
.testTarget(name: "MyAppTests", dependencies: ["MyApp", "FactoryTesting"])
```

| What | Where | OK? |
|---|---|---|
| `"FactoryTesting"` in `.testTarget(dependencies:)` | Package.swift | Yes |
| `"FactoryKit"` in `.testTarget(dependencies:)` | Package.swift | No: duplicate factories, indeterminate behaviour |
| `import FactoryTesting` / `import FactoryKit` | test sources | Yes; FactoryKit arrives through the app target |

- `ContainerTrait.swift` is wrapped in `#if DEBUG` and `#if compiler(>=6.1)`. In a test build that compiles packages without `DEBUG`, FactoryTesting is empty and `.container` does not exist.
- FactoryTesting links the static FactoryKit target. When the app graph uses `FactoryKitDynamic`, drop FactoryTesting, depend on `FactoryKitDynamic`, and copy upstream's `Sources/FactoryTesting/ContainerTrait.swift` into the test target. Linking FactoryTesting there gives the tests a second, disconnected `Container.shared`, and mocks silently do nothing.

## Task.detached

`Task.detached` drops task-local values, so inside it `Container.shared` is the process-wide container, not the test's:

```swift
@Test(.container { $0.service { MockService() } })
func detached() async {
    let mock = Container.shared.service()               // the mock
    await Task.detached { _ = Container.shared.service() }.value    // the real service
}
```

Use `Task { }`, or pass the container or the resolved service in. A detached task resolving a `@MainActor` factory also builds it off the main thread ([concurrency.md](concurrency.md#resolving)).

## UI Tests with Launch Arguments

```swift
// UI test
let app = XCUIApplication()
app.launchArguments.append("mock1")
app.launch()

// App
extension Container: @retroactive AutoRegistering {
    public func autoRegister() {
        #if DEBUG
        myService.onArg("mock1") { MockService() }
        #endif
    }
}
```

Why the `#if DEBUG`: [wiring.md](wiring.md#contexts).
