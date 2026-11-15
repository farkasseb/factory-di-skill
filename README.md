# Factory DI Skill

AI skill reference for the Swift Factory DI library (hmlongco/Factory): imports and linking, scopes, `@MainActor` factories, SwiftUI scene containers, testing, and common LLM mistakes. Written for Factory 3.x (3.5.3), with a reference listing what differs in 2.x.

**This skill is slightly opinionated.** It favours wiring in `autoRegister()`, explicit reset options, and `ContainerTrait`-based testing over manual `register`/`reset` patterns. Older codebases may use different conventions.

## Why this exists

Factory is a popular Swift DI library, and AI models get its API wrong in ways that compile. Much of what they know is Factory 2.x, and 3.x changed the closure type, `@MainActor` rules, graph scope, decorators and SwiftUI wrappers. Some long-standing mistakes were never right in any version.

The skill starts by reading the project's resolved Factory version, then applies the 3.x rules or the 2.x differences.

### What AI models get wrong vs. what this skill corrects

| Topic | What AI writes | What is correct (3.x) |
|---|---|---|
| Import | `import Factory` | `import FactoryKit`; the `Factory` module was removed in 3.0.0 |
| `@MainActor` factories | `self { @MainActor in VM() }`, the 2.x form | `@MainActor` on the property only; under a nonisolated property the closure form is an error in Swift 6 mode |
| Resolving off the main actor | `await Container.shared.vm()` | The `await` covers only the getter; use `await Container.shared.vm.resolveOnMainActor()` |
| `.graph` | Works as declared | Needs `manager.graphScopeEnabled` (3.3.0), which costs a global lock on every resolution |
| `reset()` | Bare `reset()` | Bare reset is `.all`; name the option. A factory's reset is `reset(.scope)`, without a label |
| Singletons | Per container | Global `Scope.singleton`, shared by all containers |
| Contexts in tests | `.register` overrides `.onTest` | A matching context beats every registration, `.once()` or not |
| Swift Testing | `setUp`/`tearDown` with a shared container | `ContainerTrait` (`@Test(.container)`) for parallel isolation |
| Main-actor mocks in a trait | `await $0.vm.register { @MainActor in Mock() }` | `.container { @MainActor c in c.vm.register { Mock() } }` |
| `@Observable` view models | `@InjectedObject` | `@InjectedObservable`, with `@ObservationIgnored` on `@Injected` properties |
| Previews | `.preview { }` is previews-only; `Container.shared.preview { }` | `.preview { }` registers unconditionally; `.onPreview { }` is the previews-only context; `Container.shared { }` or `withContainer` |
| `.onArg` / `.onSimulator` / `.onDevice` | DEBUG only | Registered in every build |
| Trace output | `N:` marks new instances | Codes are `F`, `R`, `O` and `C` |
| Test target dependencies | Adds `FactoryKit` next to `FactoryTesting` | `FactoryTesting` only; with `FactoryKitDynamic`, vendor `ContainerTrait.swift` instead |

## Installation

Copy `SKILL.md` and `references/` into `~/.claude/skills/factory-di` for Claude Code or `~/.agents/skills/factory-di` for Codex:

```bash
mkdir -p ~/.claude/skills/factory-di                 # Codex: ~/.agents/skills/factory-di
cp -r SKILL.md references ~/.claude/skills/factory-di/
```

The skill activates when your code imports FactoryKit or uses `@Injected`, `Container`, scopes and the other APIs its description lists.

## Files

The files are plain Markdown, so they also work as context for other AI coding assistants.

```
SKILL.md                      # Version check, common mistakes, quick reference, routing
references/
├── patterns.md               # Defining, registering, resolving, wrappers, scopes, graph, ParameterFactory, reset
├── concurrency.md            # @MainActor and global-actor factories, resolveOnMainActor(), autoRegister wiring, isolation loss, locking
├── swiftui.md                # @InjectedObservable, @InjectedObject, per-scene containers, previews
├── testing.md                # ContainerTrait, actor-isolated traits, Swift Testing and XCTest, singletons, FactoryTesting setup
├── wiring.md                 # Modules, linking, FactoryKitDynamic, promised(), AutoRegistering, contexts, decorators, tracing
└── v2.md                     # What differs in Factory 2.x
```

## Sources

- [hmlongco/Factory](https://github.com/hmlongco/Factory): repository, README and DocC articles
- [Release notes](https://github.com/hmlongco/Factory/releases) and `CHANGELOG`, 2.5.3 through 3.5.3
- Factory source at the 3.5.3 and 2.5.3 tags: API signatures, scope, context, reset and locking behaviour. Where the DocC articles disagree with the source (trace codes, the circular-dependency setting's name, the trait transform for `@MainActor` mocks), the skill follows the source.
- Compile and run checks of the isolation rules against the 3.5.3 and 2.5.3 sources, and experience migrating a large modular iOS app from 2.5.3 to 3.5.3

## Contributing

Found an inaccuracy, a missing Factory pattern, or have experience with Factory in large-scale projects? PRs welcome. Please include the source (Factory docs, source code reference, or your own production experience) for any additions.
