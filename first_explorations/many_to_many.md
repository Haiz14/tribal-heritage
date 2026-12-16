# The Many-to-Many Pairing — Syntax ↔ Design

*Two views existed: **syntax** (what forms exist) and **design** (what roles exist). Neither was complete. This is the map between them — and the map is many-to-many: one syntax form plays many design roles, one design role has many syntax forms. This is what broadens sight: you can read a `class` as a value object, a `monad` as a saga, a `decorator` as a contract — because the role is what the form is doing, not what the form is called.*

---

## Framing

The pairing is not a lookup table (one form → one role). It is a **relation**. Two consequences:

- **Same syntax, different design** — a `class` can be an entity, an aggregate, a value object, a service, a port, or an adapter. The syntax says "class"; the design says which. **You cannot read a class without knowing its intent.**
- **Same design, different syntax** — "contract" can be a `def` signature, an `interface`, a type, an `@assert`, a `@given`, a JSON Schema, or a DB `CHECK`. The design says "contract"; the syntax is a local spelling. **You cannot find a contract by grepping for one keyword.**

The pairing is the thing that makes both traversals useful. Read a program by descending the ladder of **forms**; understand it by ascending the ladder of **roles**. The many-to-many is what connects the two.

---

## Layer 0 — Atoms

| Syntax form | Design roles it can play |
|---|---|
| integer / float literal | **Value** — scalar amount; **Identity** — a surrogate key |
| string literal | **Value** — a name, a code; **Identity** — an external id; **Validity** — a regex, a path; **Actor** — a username |
| boolean literal | **Validity** — a flag; **State** — a status bit; **Condition** — a predicate result |
| identifier | **Identity** — a named thing; **Value** — a reference to a value; **Actor** — the "who" |
| type literal | **Promise** — what will be returned; **Contract** — what is allowed |
| qualified name (`std::io::println`) | **Place** — where it lives; **Relation** — what it belongs to |
| reference (`&x`) | **Relation** — what it points to; **Identity** — same-object evidence |
| comment | **Observation** — a note about the thing; **Promise** — an intent |

**Crispness: high.** Atoms have few roles because they have few degrees of freedom. The ambiguity here is *light* — a string can be a value or an identity, but you can tell which by context.

---

## Layer 1 — Primitive Combinations

| Syntax form | Design roles it can play |
|---|---|
| `+ - * /` | **Transition** — change state; **Value** — compute a new value; **Effect** — accumulate (in a reducer) |
| `== !=` | **Validity** — does it match; **Constraint** — does it hold |
| `&& \|\| !` | **Condition** — guard a branch; **Constraint** — combine invariants |
| indexing / access `a[i]`, `o.f` | **Relation** — look up a related thing; **State** — current field value |
| assignment `x = 5` | **Transition** — change state; **Identity** — name a thing; **Promise** — declare intent |
| `print`, IO call | **Effect** — observable change to the world; **Observation** — record an event |
| `try/catch` | **Failure primitive** — model failure; **Promise** — handle the unexpected |
| call `f(x)` | **Sequence** — invoke a step; **Effect** — trigger a change; **Contract** — invoke a promise |
| cast `(int) x` | **Validity** — reinterpret as valid; **Value** — translate between domains |
| range `1..10` | **Time** — an interval; **Sequence** — an ordered set; **Constraint** — what is allowed |

**Crispness: high, but ambiguity begins.** Assignment can be a *transition* (mutate) or a *naming* (bind a new thing) — the same syntax, different design intent. The `try/catch` form is both "how failure propagates" and "what the promise is."

---

## Layer 2 — First Named Abstractions

This is where the many-to-many becomes *the point*. Every form here plays multiple roles, and every role has multiple forms.

| Syntax form | Design roles it can play |
|---|---|
| `def f(a, b): …` | **Contract** — pre/post/inv; **Algorithm** — a procedure; **Step** — one unit in a pipeline; **Value-transformer** — `a → b`; **Guard-holder** — a place where preconditions live |
| `let x = e` | **Binding** — name a value; **Value object** — a named constraint; **Refinement** — a type constraint; **State** — a mutable cell |
| `if` / `match` | **Guard** — gate a transition; **Branch** — a control choice; **Validity** — reject invalid; **State-machine guard** — a transition allowed only here |
| `do` / `begin` | **Sequence** — ordered steps; **Effect sequence** — steps with side effects; **Pipeline** — a linear flow; **Transaction** — a unit of work |
| `print` / IO | **Effect** — what changes the world; **Observation** — what can be seen; **Promise** — the side-effect contract |
| `return x` | **Promise** — what is given back; **Contract fulfillment** — what was promised; **Effect** — the final observable |
| `throw` / `raise` | **Failure** — model an error; **Effect** — abort; **Contract violation** — what was promised was broken |
| `assert c` | **Constraint** — enforce an invariant; **Promise** — a checked contract; **Validity** — check a precondition |
| `class` | **Entity** — identity + state; **Value object** — immutable; **Service** — stateless behaviour; **Port** — an interface; **Aggregate** — boundary + invariant |
| `interface` / `protocol` | **Port** — what the core needs; **Contract** — what must be provided; **Capability** — what this thing can do |
| `record` / `struct` | **Value object** — composite value; **Product type** — a combination; **Entity** — a persisted thing |
| `enum` | **State** — lifecycle states; **Type class** — alternatives; **Value object** — a named choice |
| `type T = U` | **Contract** — a named constraint; **Refinement** — a narrowed type; **Alias** — a local spelling |

**Crispness: high, ambiguity is real.** `class` is the most overloaded form in existence. `def` is the second. This is where *design intent* is unavoidable — you cannot tell the role from the syntax.

---

## Layer 3 — Combinations of Named Abstractions

| Syntax form | Design roles it can play |
|---|---|
| `while` / `for` | **Iteration** — a sequence; **State transition** — advance; **Saga** (with body) — long-running step |
| recursion | **Algorithm** — a structural descent; **Saga** (with state) — resumable process; **Process manager** — coordinates across steps |
| composition `f(g(x))` | **Pipeline** — a transform chain; **Use case** — compose steps; **Contract chain** — promises flow through |
| `try/finally` | **Unit of work** — begin/end; **Guard** — always run cleanup; **Saga** — with compensation |
| nested `if` | **State machine** — branch on state; **Policy** — decision tree; **Guard** — nested conditions |
| local helper | **Closure** — capture context; **Repository helper** — persistence detail; **Guard factory** — build preconditions |
| `break` / `continue` | **Control flow** — short-circuit; **Cancellation** — abandon work; **Circuit breaker** — stop on failure |
| lambda | **Value transformer** — inline function; **Policy** — a configurable rule; **Callback** — an effect to run |
| destructuring | **Value object** — unpack a composite; **Contract** — assert shape; **Entity** — extract identity |

**Crispness: medium-high.** The form's *role* here often depends on what it composes from — a loop around a repository is a "use case"; a loop around a state machine is a "process manager." The same form, the design differs.

---

## Layer 4 — Second-Order Abstractions

| Syntax form | Design roles it can play |
|---|---|
| HOF `map(f, xs)` | **Transform** — apply a value object to each; **Pipeline** — a step; **Repository** — iterate persisted entities |
| `filter` | **Guard** — keep only valid; **Specification** — a predicate; **Policy** — keep only allowed |
| `reduce` | **Aggregate** — build a summary; **Fold** — collapse a collection; **Invariant accumulator** — enforce while folding |
| closure | **Adapter** — a bound handler; **Command** — an executable intent; **Callback** — a deferred effect |
| `try/catch` | **Failure primitive** — model errors; **Saga boundary** — compensation boundary; **Contract enforcement** — reject invalid |
| `Result` / `Option` | **Failure** — model absence; **Pipeline** — short-circuit; **Promise** — a value that may not exist |
| iterator | **Stream** — one at a time; **Saga source** — events to process; **Aggregate feed** — entities to loop |
| `async` / `await` | **Concurrency** — cooperative; **Effect system** — model IO; **Saga** — long-running with await points; **Promise** — deferred result |
| `class` + methods | **Entity** — identity + behaviour; **Aggregate** — boundary + invariant; **Service** — stateless; **Adapter** — a translation |
| `generic<T>` | **Contract** — "for any T"; **Value object** — reusable constraint; **Protocol** — a type class |
| `module` / `package` | **Bounded context** — a scoped model; **Namespace** — a namespace; **Port** — a public surface |
| decorator / annotation | **Aspect** — cross-cutting; **Policy** — declarative rule; **Contract** — enforced metadata |
| optic / lens | **Value object** — focused access; **Relation** — a navigable link; **Entity** — a view into an entity |
| `@dataclass` / record | **Value object** — immutable; **Entity** — identity-bearing; **DTO** — transport shape |

**Crispness: medium.** The form's role is often determined by *what it's composed from*. A closure is an adapter if it wraps an I/O call; a command if it captures intent; a callback if it defers execution. The same syntax, three designs.

---

## Layer 5 — Combinations of Second-Order Abstractions

| Syntax form | Design roles it can play |
|---|---|
| monad / `do` block | **Result pipeline** — compose failures; **Effect system** — sequence IO; **Saga** — compose steps with compensation; **State monad** — thread state through |
| `async` chain | **Saga** — long-running coordination; **Process manager** — orchestrate dependencies; **Concurrency** — parallel effects |
| pipeline `\|>` | **Transform chain** — compose value objects; **Middleware** — an ordered stack; **Use case** — step composition |
| `class` with repo + invariants | **Aggregate** — the design role; **Entity** — the syntax; **Service** — when stateless |
| `interface` + adapters | **Hexagonal** — ports and adapters; **CQRS** — separate read/write ports; **Anti-corruption layer** — a translation boundary |
| `module` + `import` | **Bounded context** — a scope with a model; **Package** — a distribution unit; **Namespace** — a name scope |
| event bus / channel | **Domain event** — publish a fact; **Integration** — a system boundary; **Saga** — coordination channel |
| `try/catch/finally` chain | **Saga boundary** — compensating boundary; **Unit of work** — transactional scope; **Circuit breaker** — a failure boundary |
| `generic` + `interface` | **Protocol** — a reusable contract; **Trait** — a capability; **Port** — a boundary |
| `@decorator` stack | **Aspect** — cross-cutting; **Middleware** — composed behaviour; **Policy** — layered decisions |
| `class` with `__enter__` / `__exit__` | **Unit of work** — transaction boundary; **Resource guard** — ensure release; **Saga** — with compensation |
| `record` + `match` | **State machine** — dispatch on state; **Event handler** — react to a fact; **Policy** — decision by case |
| `Result` + `bind` chain | **Use case** — step composition; **Saga** — compensation chain; **CQRS command** — command execution |

**Crispness: medium.** At this level, syntax forms are large enough to *contain* multiple design concepts simultaneously — a monad is a result pipeline AND an effect system AND a saga depending on what's inside. The form is stable; the role is contextual.

---

## Layer 6 — Third-Order Abstractions

| Syntax form | Design roles it can play |
|---|---|
| framework | **Architecture** — hexagonal / clean / layered; **Pattern** — the framework's shape; **Contract** — "you fill this in" |
| DSL | **Policy** — rules as syntax; **Specification** — a query language; **Contract** — what is allowed |
| macro / metaprogramming | **Aspect** — cross-cutting concern; **Code generation** — generating code; **Contract enforcement** — compile-time checks |
| annotation / decorator | **Contract** — declarative metadata; **Policy** — enforcement at compile-time; **Aspect** — cross-cutting behaviour |
| effect system | **Saga** — effect sequencing; **Contract** — declared capabilities; **Failure** — modelled effects |
| type inference | **Refinement** — the compiler infers constraints; **Contract** — the compiler enforces; **Promise** — the type promises |
| ECS / FRP / lens | **Value object composition** — composable structure; **Entity** — a component-bearing thing; **Relation** — a navigable link |
| reflection / introspection | **Observation** — what the program knows about itself; **Effect** — a runtime query; **Contract** — dynamic type-check |
| virtual dispatch | **Policy** — the runtime chooses; **State machine** — dispatch on state; **Adapter** — delegate to a specific thing |
| trait / concept | **Contract** — a reusable promise; **Protocol** — a capability; **Port** — a boundary |
| contract / invariant | **Contract** — the runtime enforces; **Saga** — compensation if broken; **Guard** — reject if violated |

**Crispness: medium-low.** The framework *is* an architecture — but which architecture depends on the framework. A framework can be hexagonal, clean, layered, or something else. The syntax names "framework"; the design names which.

---

## Layer 7 — System Patterns

At this level, the pairing becomes **the syntax *is* the design**. A "microservice" is not a syntax that *plays* the role of "bounded context per service" — it *is* the role. The syntax and design collapse.

| Syntax form | Design roles it can play |
|---|---|
| microservice deployment | **Bounded context** — one model per deployable; **Cell** — a blast-radius unit; **Service** — an independently scalable unit |
| RPC / gRPC call | **Port** — a boundary; **Relation** — a system link; **Contract** — the RPC interface |
| event bus / Kafka topic | **Domain event** — a fact published; **Integration** — a system boundary; **Saga** — coordination channel |
| API gateway | **Facade** — a single entry point; **Anti-corruption layer** — a translation; **Policy** — auth, rate-limit |
| saga / workflow engine | **Process manager** — long-running coordination; **Saga** — compensation chain; **Distributed transaction** — atomicity across systems |
| CQRS framework | **CQRS + event sourcing** — the architecture; **Read projection** — a derived model; **Write command** — a mutation |
| service mesh sidecar | **Aspect** — cross-cutting; **Middleware** — per-request handling; **Policy** — traffic routing |
| container / Kubernetes | **Deployment unit** — what runs; **Cell** — an isolation boundary; **Platform abstraction** — what the platform manages |
| message queue | **Saga** — step coordination; **Retry buffer** — failure buffering; **Dead letter** — failure parking |

**Crispness: low.** The pairing collapses. The syntax IS the design. You don't need the map — you can read the design directly from the deployment unit.

---

## The Crossings — Reverse Direction

The same table read backwards. One design role, many syntax forms. This is the table that answers *"how do I implement this concept?"*

| Design role | Syntax forms it appears as |
|---|---|
| **Contract** | `def` signature · `interface` · `type` · `@assert` · `@given` · JSON Schema · DB `CHECK` · OpenAPI · Protobuf · TLA+ spec |
| **Entity** | `class` · record · ADT · DB row · document · graph node · struct |
| **Value object** | frozen `dataclass` · struct · tuple · primitive + refinement · `enum` · type alias |
| **Invariant** | `assert` · DB `CHECK` · type refinement · aggregate method · property test · formal spec |
| **Guard** | `if` · `match` · `@requires` · state-machine transition guard · DB constraint · middleware |
| **State machine** | `enum` + `match` · explicit `class` · workflow engine · saga · state column |
| **Event** | `event` type · Kafka topic · message · DB trigger · log line · webhook |
| **Command** | `Command` record · HTTP POST · message · RPC call · queue message |
| **Query** | function · SQL query · GraphQL query · HTTP GET · read endpoint |
| **Saga** | workflow engine · saga library · hand-rolled state machine · `async` chain · monad chain |
| **Process manager** | saga engine · actor · state machine · `async` orchestration · workflow framework |
| **Repository** | `interface` · DAO class · `IRepository` port · ORM abstraction · direct DB call |
| **Aggregate** | `class` + repo + invariant + events · entity with encapsulated members · SQL transaction boundary |
| **Unit of work** | `with uow:` · `@Transactional` · `transaction()` · scope block · `try/finally` |
| **Port** | `interface` · trait · protocol · ABC · duck-typed function · RPC contract |
| **Adapter** | implementing `class` · closure · wrapper function · anti-corruption layer · glue code |
| **Ports & Adapters** | hexagonal architecture · clean architecture · onion architecture · dependency injection container |
| **Monad** | `do` block · for-comprehension · `async/await` · effect handler · `Result` chain · `.then()` chain |
| **Result / Option** | `Result<T,E>` · `Either` · `Option` · `Maybe` · sentinel value · error code |
| **Ports** | `.proto` file · `openapi.yaml` · GraphQL schema · Thrift IDL · JSON Schema |
| **Aspect** | `@decorator` · middleware · proxy · annotation processor · macro · interceptor |
| **Policy** | `if` rule · DSL · `@decorator` · `config` file · `OPA` policy · decision table |
| **Specification** | predicate · `where` clause · DSL · `Spec` object · query · filter |
| **Middleware** | `app.use(...)` · decorator · interceptor · pipeline stage · proxy |
| **Pipeline** | `\|>` · `map\|filter\|reduce` chain · middleware chain · stream operator · `for` loop |
| **Pattern** | named combination of all the above — a vocabulary, not a syntax |

---

## What the Pairing Reveals

### Same form, different meaning

`class` is the canonical example. In one codebase it is an entity (identity, invariants, domain events). In another it is a service (stateless, orchestration). In another it is a value object (frozen, equality-by-value). In another it is a port (interface for the outside). In another it is an adapter (implements a port). In another it is a DTO (transport shape, no behaviour).

**The syntax is constant; the design is which of six roles the class plays.** Reading a class means deciding which of these you are looking at. It means asking: *does it have identity? does it hold invariants? does it have behaviour? does it live at a boundary?*

The same is true for `def`, `interface`, `module`, `event`, `try/catch`, `async`. The form is the local spelling; the design is the intent.

### Same meaning, different form

"Contract" can be expressed a dozen ways. A `def` signature is a contract. A type is a contract. An `interface` is a contract. A `@given` property is a contract. A JSON Schema is a contract. A DB `CHECK` is a contract. A TLA+ spec is a contract. An SLO is a contract.

**The concept is portable; the syntax is local.** You can find contracts by looking for *the concept* (precondition, postcondition, invariant), not by searching for one keyword. Contracts are wherever the promise is expressed — and the promise is often in multiple forms at once (a type AND an assert AND an SLO).

### The design is the invariant; the syntax is the spelling

This is the payoff. **The design role is what you're actually reasoning about. The syntax is where it happens to live in this codebase.** A `class` is not a design — *which kind of* class is. A `monad` is not a design — *what effect it threads* is. A `saga` is not a design — *what it compensates* is.

This is why the same problem can be solved with completely different-looking code. The monad-based saga and the explicit state-machine saga and the workflow-engine saga are **the same design** expressed in **three syntaxes**. The design is portable; the syntax is not.

### The pairing is what makes reading possible

You read a program by descending the ladder of forms: `class → def → if → literal`. You understand it by ascending the ladder of roles: `constraint → invariant → guard → value`. The many-to-many is what connects the two traversals. Without it, the syntax view is a catalog and the design view is a dictionary — neither tells you what *this particular code* is doing.

With the pairing, a line of code is legible as *what it is* AND *what it does*. That is what "broadening sight" actually means.

---

## The Compressed Pairing

For a reader who wants to *remember* rather than *look up*:

- `def` = contract **or** algorithm **or** step — *read by intent*
- `class` = entity **or** value object **or** service **or** port **or** adapter **or** DTO — *read by what it has: identity? invariants? behaviour? boundary?*
- `interface` = port **or** contract **or** capability — *read by who implements it*
- `monad` = result pipeline **or** effect system **or** saga — *read by what it threads*
- `module` = bounded context **or** namespace **or** package — *read by who owns the model*
- `event` = domain event **or** notification **or** state carrier — *read by how much it carries*
- `try/catch` = failure model **or** saga boundary **or** unit-of-work boundary — *read by what is inside*
- `@decorator` = aspect **or** policy **or** contract **or** middleware — *read by what it wraps*
- `async` = concurrency **or** effect system **or** saga — *read by what it awaits*
- `microservice` = bounded context **or** cell **or** service — *read by what boundary it owns*

The pattern is: **the form is not the design; the design is what the form does in context.** Read by intent. Map by role.

---

*This is the merge. The pairing is the front page. The syntax lists are the appendix. The design lists are the dictionary. The crossings are the thing to remember.*
