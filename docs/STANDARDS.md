# Engineering standard for production software

Dec 30, 2026 · @Rennie

## Scope

Every application headed for production follows this standard, whether a person or Claude writes the code. It covers games, web apps, iOS and macOS apps, and backend services.

Proof-of-concept work is exempt. A prototype exists to answer one question quickly (is it fun, does it work, is it worth building), and structure slows that down. The exemption ends at the production gate described in the next section.

Two existing rules stay in force and are not repeated here: user-visible text lives in JSON locale files, and interfaces are clean, calm and deeply functional.

Rules marked **must** block a release. Rules marked **should** can be skipped only with a written reason in the project’s decision log.

## Lifecycle

Software moves through five stages, and the standard applies from stage 2 onward.

| Stage | Purpose | What applies |
| --- | --- | --- |
| 1. Proof of concept | Answer one question fast | No structure required. Two rules only: no secrets in code, no production data. Keep it in its own branch or repo, labelled as a prototype. |
| 2. Production gate | Decide to build it properly | Design note written, stack chosen, repo set up with formatter, linter, tests and CI. |
| 3. Build | Implement features | The full standard. |
| 4. Hardening | Prepare for release | Performance, security and accessibility passes. Production readiness checklist completed. |
| 5. Release and operation | Run it for users | Monitoring, backups, tagged releases, changelog. |

### The production gate

- Prototype code must not be promoted as it stands. Each module is either rewritten against this standard or refactored until it passes the checklist.
- What carries over from a prototype is what was learned: the rules that worked, the tuned values, the content. The structure does not carry over.
- The design note is one page: purpose, users, main data model, module map, external services, risks.
- A project that skips the gate is still a prototype and must not hold user data or take payments.

## Architecture rules

Code is split into four layers, and dependencies point in one direction only.

1. **Presentation**: views, screens, input handling. Depends on Application.
2. **Application**: use cases, coordination, screen and session state. Depends on Domain.
3. **Domain**: rules, models, game logic. Depends on nothing else in the app and imports no UI, database or network framework.
4. **Infrastructure**: database, network, files, platform APIs, third-party SDKs. Implements interfaces that the Domain and Application layers define.

Rules:

- Domain logic **must** run and be testable with no UI, network or database present.
- Each module **must** expose one public interface. Other modules use that interface and never reach into its internals.
- Modules **must not** depend on each other in a circle.
- Every third-party service or SDK **must** sit behind an interface we own, so replacing a vendor changes one module.
- Tunable values **must** live in data, not code: game balance, limits, feature flags, URLs.
- Dependencies **must** be passed in when an object is created. No hidden global state and no singletons fetched from inside logic.
- Every piece of state **must** have one owner and one source of truth.
- Side effects (I/O, time, randomness) **should** sit at the edges. Core logic takes inputs and returns outputs, with the clock and random source injected.
- Code shared by more than one app **should** live in a versioned package, not be copied between repos.

## Design principles

Each principle is stated as a rule plus a question a reviewer can ask of the code.

| Principle | Rule | Review question |
| --- | --- | --- |
| Single responsibility | A class, module or function has one reason to change. | Can its job be described in one sentence without “and”? |
| Open/closed | New behaviour is added with new code, not by editing working code. | Does adding a new item type mean editing a switch statement in several files? |
| Liskov substitution | A subtype works anywhere its parent type is expected. | Does any override throw “not supported”, or does any caller check the concrete type? |
| Interface segregation | Interfaces are small and specific to their caller. | Does any implementer leave methods empty? |
| Dependency inversion | High-level logic depends on abstractions, not on concrete databases, networks or UI. | Does Domain code import a framework? |
| Composition over inheritance | Behaviour is assembled from parts. | Is any inheritance chain deeper than two levels? |
| One home for each fact | Every rule, formula and constant is defined once. | If this rule changes, how many files change? |
| Build for today | No code for requirements that do not exist yet. | Is there an abstraction with one implementation and no test that needs it? |
| Least knowledge | An object talks to its direct collaborators only. | Are there chains like `a.b.c.d`? |
| Immutable by default | Data is read-only unless it has to change. | Can this value be changed from somewhere unexpected? |
| Fail fast | Bad input is rejected at the boundary where it enters. | Can invalid data reach the Domain layer? |

When two principles conflict, the simpler code that is easier to change wins. An abstraction has to pay for itself with a second use or a test.

## Design patterns

A pattern is used when the problem it solves is present, and it is named in the code so readers recognise it.

| Pattern | Use it when | Typical places |
| --- | --- | --- |
| Strategy | Several interchangeable algorithms do the same job | AI behaviours, scoring, pricing, difficulty |
| State machine | An object has distinct modes with rules for moving between them | Game flow, character states, order status, screen flow |
| Observer or event bus | Many listeners react to a change and the source should not know them | Achievements, analytics, UI refresh |
| Command | Actions need undo, replay, queueing or sending over a network | Player input, editor operations, turn logs |
| Factory or builder | Creating an object is complex or driven by data | Spawning entities, cards or items from data files |
| Repository | All storage access for a model goes through one interface | Database and file access |
| Adapter | A third-party API has to match an interface we own | Payments, auth, storage, analytics SDKs |
| Facade | A complex subsystem needs one simple entry point | Audio, networking, save system |
| Dependency injection | Objects receive their collaborators instead of finding them | Everywhere; wired up in one place at app start |
| Component or entity-component-system | Entities are built from mix-and-match behaviours | Game objects |
| Object pool | Many short-lived objects are created in a hot loop | Projectiles, particles, audio voices |
| Flyweight | Many instances share the same definition data | Tiles, card and item definitions |
| MVVM or one-way data flow | UI state has to stay in sync with the model | SwiftUI and web front ends |

### What to avoid

- Singletons used as global access points. One composition root at app start is the only place that knows every concrete type.
- “Manager” or “God” objects that collect unrelated jobs.
- Deep inheritance trees.
- An event bus for calls that could be a direct function call. Events make the flow harder to trace.
- A pattern added because it might be useful later.

## Data structures and algorithms

The data structure is chosen by the operation the code performs most often.

| The code mostly needs to | Use | Common algorithms |
| --- | --- | --- |
| Look up by key | Hash map (dictionary) |  |
| Keep order, read by index, loop over everything | Array |  |
| Test membership or keep items unique | Set |  |
| Keep items sorted or query a range | Sorted array, balanced tree, or a database index | Binary search |
| Take the next highest-priority item | Heap (priority queue) | Schedulers, timers, pathfinding |
| Process work in arrival order | Queue or ring buffer |  |
| Undo, backtrack, parse nested input | Stack |  |
| Model relationships, routes or dependencies | Graph as adjacency lists | Breadth-first search, Dijkstra, A\*, topological sort |
| Find what is near a point | Grid, spatial hash or quadtree | Collision and range checks |
| Search by prefix | Trie | Autocomplete |
| Pick at random with weights | Cumulative weight table | Loot and encounter tables |

Rules:

- The cost of any code that runs per frame, per request, or over a collection that grows with users or content **must** be known, and written in a comment when it is not obvious.
- Nested scans over unbounded collections **must not** ship. If a quadratic algorithm stays, the maximum size is stated and enforced.
- Database queries **must not** run inside a loop over results. Every column used to filter or sort has an index, and every list is paginated.
- Standard library collections and algorithms come first. Custom ones need a measurement that justifies them.
- Hot loops **should** work over arrays of plain data, which the processor handles fastest.
- Game-affecting randomness **must** come from a seeded generator, and shuffles use Fisher-Yates.
- Money **must** be stored as whole numbers of the smallest unit, never floating point. Time is stored in UTC.
- Optimise after measuring. The simple version stays until a profile shows it is the problem.

## Data and state

Data outlives code, so its shape is defined, versioned and checked at every boundary.

- The schema **must** be explicit and in source control. Every change is a migration script that has been run against a copy of production data first.
- All data entering the system **must** be validated at the boundary: API input, file loads, user input, third-party responses.
- API contracts **must** be typed and versioned. A breaking change gets a new version.
- The server **must** be the authority for anything of value: currency, purchases, achievements, scores. The client sends requests and is never trusted.
- Saved files and stored documents **must** carry a format version and a migration path from older versions.
- Any write that can be retried (payments, rewards, webhooks) **must** be safe to run twice.
- Backups **must** be automatic, and a restore is tested before launch and on a schedule after.
- Personal data **should** be kept to the minimum, with a known location and a way to delete it on request.

## Errors, logging and observability

No failure is silent: every error is handled, returned to the caller, or logged.

- Empty catch blocks and ignored return values **must not** ship.
- Expected failures (bad input, offline, not found) are returned as typed results and shown to the user with a message from the locale files.
- Unexpected failures are bugs. In development they stop the app loudly. In production they are reported and the app recovers to a safe state.
- Every network call **must** have a timeout, and retries back off.
- Logs **must** be structured, with a level and a request or session ID, and **must not** contain secrets or personal data.
- Every production app **must** have crash and error reporting switched on. Every service has a health check and an alert on error rate.

## Security

Security is designed in from the production gate and checked again before every release.

- Secrets **must not** appear in source code, client bundles or logs. They live in environment variables or a secret manager and are rotated after any exposure.
- Every endpoint **must** require authentication unless it is deliberately public, and the server checks on each request that this user may touch this record.
- All input **must** be validated, and database access uses parameterised queries only.
- All traffic **must** use HTTPS.
- Keys, database roles and service accounts **must** have the least access that does the job.
- Public endpoints **must** be rate limited.
- Sign-in **should** go through an established auth provider. Passwords we store ourselves are hashed with Argon2 or bcrypt.
- Dependencies **must** be pinned to exact versions, scanned for known vulnerabilities, and updated on a schedule.
- Before release, web apps are reviewed against the OWASP Top 10 and mobile apps against the OWASP mobile standard (MASVS).

## Testing and verification

Code is finished when its tests pass in CI, not when it has been written.

- Domain logic **must** have unit tests. Every rule has a test, and every bug fix adds the test that would have caught it.
- Data access and API endpoints **must** have integration tests.
- The few critical paths **must** have end-to-end tests: sign-in, purchase, save and load, the core game loop.
- Tests **must** run in CI on every push, and a failing build blocks the merge.
- Tests **must** be deterministic. Clock, network and randomness are injected or faked.
- Games **should** have simulation tests that play many seeded rounds to check rules and balance.
- Coverage is a guide, with 80% of the Domain layer as the target. An untested critical path is the failure, whatever the percentage.
- Before release the app is checked by hand on each target device and platform.
- When Claude writes code, it runs the tests and reports the results, reviews the change against this standard, and lists anything it could not verify.

## Performance budgets

Each project sets its budgets at the production gate and measures them before every release. The figures below are starting defaults to adjust per project.

| Area | Starting budget |
| --- | --- |
| Game frame | 16.6 ms (60 frames per second) on the slowest supported device, with no memory allocation inside the frame loop |
| Response to input | Under 100 ms |
| App launch | Usable within 2 seconds |
| Web page load | Largest Contentful Paint under 2.5 seconds |
| API response | 95% of requests under 300 ms |
| Memory | A stated ceiling per platform, and no growth across a 30-minute session |

A change that breaks a budget is treated as a failing test.

## Code quality, review and source control

The main branch is always releasable, and nothing reaches it without passing automated checks and a review.

- A formatter and linter **must** run in CI with zero warnings allowed.
- Static typing **must** be on wherever the language offers it, in its strict mode.
- Names say what a thing is. A function does one job.
- As a guide, functions stay under about 40 lines, files under about 400, and nesting no deeper than three levels. Past that, split it.
- Comments explain why the code does something, not what it does.
- Dead code, commented-out code and TODOs without a ticket **must not** be merged.
- Work happens on short-lived branches with small commits and clear messages.
- Every change **must** be reviewed before merge, by a person or by a separate review pass against this standard.
- Releases are tagged and have a changelog entry.
- A clean checkout **must** build and run its tests with one documented command.

## Documentation and decision records

Each repo carries enough documentation for someone new to run it, change it and understand why it is built the way it is.

- **README**: what the app is, and how to run, test and deploy it.
- **Design note**: the one-page note from the production gate, kept current.
- **Decision records**: one short entry per significant decision, giving the context, the decision, the alternatives considered and the consequences. Skipped “should” rules are recorded here.
- **Interface docs**: every public interface between modules and every API endpoint is described.
- **Runbook** (services only): how to deploy, roll back and handle the common failures.

## Game-specific rules

Games follow everything above, plus these rules.

- The rules engine **must** be separate from presentation, so a full game can be played from code with no graphics. This is what makes tests, AI players, balance simulations and server authority possible.
- The simulation **must** advance in fixed time steps. Rendering runs at whatever rate the device manages and interpolates between steps.
- The simulation **must** be deterministic: the same seed and the same inputs give the same result. This enables replays, bug reproduction and multiplayer sync.
- Content **must** live in data files that are validated when loaded: cards, items, levels, tuning values.
- Entities **must** be built from components, not inheritance trees.
- Input **must** be mapped to commands. Game logic never reads a device directly.
- In multiplayer or competitive games the server **must** decide outcomes. Clients send what the player intends to do.
- Objects created in the frame loop **should** come from pools.
- Development builds **should** include a debug console, cheats and a state inspector, all stripped from release builds.

## Production readiness checklist

An app ships when every box is ticked or has a written exception in the decision log.

- [ ] Design note and README are current
- [ ] Layers and module boundaries follow the architecture rules, with no circular dependencies
- [ ] Domain logic runs with no UI, network or database
- [ ] All user-visible text is in the locale files
- [ ] Tunable values and content are in data files
- [ ] Formatter, linter and type checks pass with zero warnings
- [ ] Unit, integration and end-to-end tests pass in CI
- [ ] Performance budgets are met on the slowest supported device
- [ ] No secrets in the repo or client bundle
- [ ] Authentication and per-record authorisation are checked on the server
- [ ] Security review is done against the OWASP list for the platform
- [ ] Dependencies are pinned and scanned
- [ ] Schema migrations are tested, and a backup restore has been tested
- [ ] Crash reporting, logging and alerts are live
- [ ] Release is tagged, the changelog is updated, and a rollback path exists
- [ ] The app has been checked by hand on every target platform

## References

These are the books and published standards this document draws on, listed from memory and not checked against current editions.

- *Game Engine Architecture*, Jason Gregory
- *Game Programming Patterns*, Robert Nystrom
- *Design Patterns: Elements of Reusable Object-Oriented Software*, Gamma, Helm, Johnson and Vlissides
- *Clean Architecture*, Robert C. Martin
- *A Philosophy of Software Design*, John Ousterhout
- *Code Complete*, Steve McConnell
- *Refactoring*, Martin Fowler
- *Introduction to Algorithms*, Cormen, Leiserson, Rivest and Stein
- *Software Engineering at Google*, Winters, Manshreck and Wright
- Epic Games’ coding standard for Unreal Engine
- OWASP Top 10 and OWASP Mobile Application Security Verification Standard
