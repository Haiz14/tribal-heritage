# The Ladder of Code — Design Traversal

*The previous document climbed **syntax**: atom → expression → combination → abstraction. This document climbs **design**: the same problem solved through different stances on data, contract, control, style, composition, architecture, integration, persistence, failure, concurrency, testing, and operation. The nesting shows how design concepts contain sub-concepts; the rungs show how choices compose. A "fine application" is one point in this space.*

---

## How to Read This

Two traversals of the same ladder:

- **Syntax traversal** — what *forms* can be written. Atom, expression, combination, abstraction. Language-shaped.
- **Design traversal** — what *decisions* can be made. Model, contract, control, style, architecture. Problem-shaped.

This document does the design traversal. Each **rung** is a design decision. Within a rung, nested alternatives are kinds of decision. Across rungs, choices **compose**: picking a data model, a contract style, a control structure, a paradigm, an architecture, a persistence style — those choices together *are* the design.

The nesting rule is the same as before: **children refine the parent; siblings are alternatives; depth is arbitrary.** But now the bullet names a *design concept*, not a *language construct*. `Rich model → Aggregate → Invariant` means "an invariant is a kind of aggregate concern, and aggregates are a kind of rich model."

The unifying object: **the same problem** (a money transfer) is realised at every rung with different choices, and the choices combine.

---

## The Running Problem

> *Transfer 100 units from account A to account B. Preserve the invariant: no account goes negative. Record the transfer. Allow reversal within 24h.*

Every rung below answers: **how does this rung's choice handle this problem?** Every rung's alternatives are shown as answers to the *same* problem. This is what makes the traversal *design* rather than *syntax* — the problem is constant, the design space is not.

---

# Rung 1 — Domain Model

*How do we represent the world?*

- **Anemic model**
  - Data records (Account, Transfer)
  - Behaviour lives in services (TransferService)
  - Invariants enforced outside the data
  - Matches the database schema one-to-one
- **Rich model (DDD)**
  - **Entity** — identity-bearing object
    - Account (id, balance, methods)
    - Identity vs value equality
  - **Value Object** — no identity
    - Money (amount, currency)
    - AccountId
    - Immutable by construction
  - **Aggregate** — a consistency boundary
    - **Aggregate root** — the only entry point
    - **Members** — internal entities/VOs
    - **Invariants** — enforced inside the boundary
      - `balance >= 0`
      - `sum(entries) == balance`
    - **Domain events** — recorded as facts
      - `MoneyTransferred`
      - `TransferReversed`
  - **Repository** — persistence abstraction for an aggregate
- **Functional data**
  - **ADT (sum type)** — `Account | FrozenAccount | ClosedAccount`
  - **Product type (record)** — `{ id, balance }`
  - **Immutable snapshot** — the whole account as one value
  - **Event stream** — a fold over events produces the snapshot
  - **Pure transitions** — `transfer(account, cmd): Result<NewAccount, Error>`
- **Persistence-shaped data**
  - Row / Table
  - Document
  - Graph node / edge
  - Key-value entry
  - Time-series point
  - Ledger entry
- **Event-sourced data**
  - Append-only event log
  - Snapshot + tail
  - Fold to current state
  - Replay to any time
- **Anemic-vs-rich is not a binary** — there is a spectrum:
  - Data-only (anemic)
  - Data + small methods (validation)
  - Data + invariants (aggregate)
  - Data + invariants + events (event-sourced aggregate)
  - Data + invariants + events + pure transitions (functional event-sourced)

```python
# Rich aggregate — the invariant lives inside
class Account:
    def __init__(self, id, balance):
        self.id, self.balance = id, balance
        self.events = []

    def debit(self, amount):
        if amount > self.balance:
            raise InsufficientFunds(self.id, amount)
        self.balance -= amount
        self.events.append(AccountDebited(self.id, amount))

    def credit(self, amount):
        self.balance += amount
        self.events.append(AccountCredited(self.id, amount))
```

---

# Rung 2 — Contract Design

*What does an operation promise? How is the promise expressed?*

- **Type-level contract**
  - Nominal type — "it's an Account because it says so"
  - Structural type — "it's an Account because it has these fields"
  - Generic / parameterised — `transfer<M: Money>(from, to, amount: M)`
  - Refinement type — `PositiveMoney`, `NonNegativeBalance`
  - Dependent type — `transfer : (a: Account) -> (m: Money) -> { m <= a.balance }`
  - Linear / affine type — "this handle is used once"
  - Session type — "this conversation must go request → response"
  - Effect type — "this function may debit, may not send"
  - Type class / trait — "any T that supports `Debitable`"
  - Protocol / interface — "any object with `debit` and `credit`"
- **Runtime contract**
  - Precondition — `assert amount > 0`
  - Postcondition — `assert after.balance == before.balance - amount`
  - Invariant — "checked before and after every operation"
  - Assertion — "checked at a point"
  - Design by contract — pre + post + invariant together
  - Schema validation — "the payload conforms to this JSON Schema"
  - Property-based spec — "for all inputs, this holds"
- **Behavioural contract**
  - **CQS** — command or query, never both
    - Command — mutates, returns nothing
    - Query — reads, mutates nothing
  - **CQRS** — separate models for commands and queries
  - **Command handler** — one command, one handler
  - **Query handler** — one query, one handler
  - **Event handler** — reacts to a fact
  - **Saga step contract** — "this step will compensate on failure"
  - **Idempotency contract** — "calling this twice is safe"
  - **Exactly-once contract** — "calling this once is guaranteed"
- **Formal contract**
  - TLA+ spec
  - Refinement relation
  - Model
  - Proof
  - Machine-checkable property
- **Operational contract**
  - SLI / SLO — "99.9% of transfers complete under 200ms"
  - Rate limit contract
  - Backwards-compatibility contract (API versioning)

```python
# Contract as refinement type
Money = Annotated[int, "positive"]
@dataclass
class Account:
    id: AccountId
    balance: NonNegative[Money]

def transfer(from_: Account, to: Account, amount: PositiveMoney) -> Result[None, Error]:
    ...
```

The *same* "no negative balance" concern is expressed in each contract style:

- Type: `NonNegative[Money]`
- Precondition: `assert amount <= from_.balance`
- Invariant: aggregate checks before/after
- Property: `∀ a, m: m ≤ a.balance ⇒ after(a,m).balance ≥ 0`
- Formal: `□(balance ≥ 0)` in TLA+
- Operational: alert when any account ever goes negative
- Behavioural: a command handler refuses and emits `TransferRejected`

---

# Rung 3 — Control Structure

*How are steps sequenced and guarded?*

- **Guards**
  - Guard clause — `if !cond: return early`
  - Precondition guard — at function entry
  - Pattern guard — `match x when c:`
  - State guard — "only allowed in state `Pending`"
- **Branching**
  - If/else cascade
  - Pattern matching
  - Case analysis on ADT
  - Decision table — conditions × outcomes as data
  - Rule engine — rules as data, evaluated by an engine
- **Iteration**
  - Explicit loop
  - Fold / reduce over a collection
  - Recursion with structural descent
  - Stream processing — one element at a time
  - Batch processing — all at once
- **State**
  - **State machine** — explicit states and transitions
    - Pending → Posted → Reversed
    - Guards on transitions
  - **Workflow** — a sequence of states with steps
  - **Saga** — long-running, with compensation
    - Orchestrated saga — central coordinator
    - Choreographed saga — parties react to events
  - **Process manager** — coordinates other aggregates
  - **Event-sourced state** — state = fold(events)
- **Composition of steps**
  - **Pipeline** — `step1 | step2 | step3`
  - **Middleware** — `request → auth → validate → handle → respond`
  - **Interceptor** — wrap a call with before/after
  - **Decorator** — wrap a function with extra behaviour
  - **Aspect** — cross-cutting concern injected
  - **Chain of responsibility** — try each handler until one accepts
  - **Around advice** — before + after + exception + finally
- **Interruption**
  - Exception propagation
  - Early return
  - Cancellation token
  - Timeout
  - Circuit breaker trip
  - Panic / abort
- **Concurrency control in flow**
  - Sequential
  - Parallel (fork/join)
  - Race (first wins)
  - Any/all aggregation
  - Coordinated (barrier, latch)
  - Staggered (backoff, jitter)

The same "transfer must not overdraft" concern in each control style:

- Guard clause at service entry
- State machine: `Debit` transition guard
- Saga step: the debit step fails and compensates
- Pipeline: a validate step rejects the whole pipeline
- Event sourcing: a `Debit` event is only appended if the invariant holds

---

# Rung 4 — Composition Style

*How do steps compose into a whole?*

- **Sequential composition**
  - Statement list (imperative)
  - `do` block / `begin` block
  - Pipeline (left-to-right)
  - Function composition (right-to-left)
- **Effect composition**
  - **Monad** — `m a → (a → m b) → m b`
    - `Result` monad — failure short-circuits
    - `Option` monad — absence short-circuits
    - `State` monad — thread state through
    - `IO` monad — sequence effects
    - `Reader` monad — thread environment
    - `Writer` monad — accumulate logs
    - `Async` monad — sequence async effects
  - **Applicative** — `f a → f (a → b) → f b`
    - `Validation` applicative — accumulate all errors
  - **Arrow** — `a ~> b` with explicit input/output
  - **Kleisli** — compose monadic functions
  - **Effect system** — effects declared, handled at a boundary
  - **Algebraic effects** — `perform`, `handle`
- **Data composition**
  - **Reducer** — `(state, event) → state`
  - **Transducer** — composable step functions
  - **Lens / Optic** — focus a part of a structure
  - **Fold** — summarise a collection
  - **Unfold** — generate from a seed
  - **Recursion scheme** — catamorphism, anamorphism
- **Time composition**
  - **Promise / Future** — a value that will exist
  - **Stream** — an infinite sequence
  - **Observable** — a sequence with subscription
  - **Coroutine / Generator** — a paused computation
  - **Continuation** — the rest of the computation as a value
  - **Reactive stream** — a stream with backpressure
- **Structural composition**
  - **Product type** — record / tuple
  - **Sum type** — tagged union / enum
  - **Closure** — a function with captured state
  - **Object** — data + behaviour
  - **Component** — a pluggable part
  - **Module** — a namespace with boundaries

The same "sequence: validate → debit → credit → record" in each composition style:

- **Imperative** — sequential statements in `transfer()`
- **Monad** — `validate() >>= debit >>= credit >>= record`
- **Pipeline** — `|> validate |> debit |> credit |> record`
- **Reducer** — `events.reduce(applyTransfer, initial)`
- **State machine** — transitions driven by events
- **Saga** — steps with compensation on failure
- **Effect system** — `handle Transfer { ... }` wraps the sequence

---

# Rung 5 — Programming Paradigm

*What stance governs the whole?*

- **Imperative**
  - Procedural — functions and data, no objects
  - Structured — control flow with blocks and loops
  - Object-oriented
    - Class-based — classes, instances, inheritance
    - Prototype-based — objects delegating to objects
    - Trait-based — Rust-style composition
    - Mixin-based — behaviour as a reusable fragment
  - Event-driven imperative — event loop + handlers
- **Declarative**
  - **Functional**
    - Pure — no side effects, referentially transparent
    - Impure (with IO) — side effects at the edges
    - Total — every function terminates
    - Reactive — time-varying values (FRP)
  - **Logic** — facts and rules (Prolog)
  - **Constraint** — find values that satisfy constraints (SAT/SMT)
  - **Rule-based** — rules as data (Drools, Rete)
  - **Dataflow** — a graph of nodes that exchange values
  - **DSL** — a domain-specific syntax
  - **Configuration** — declarative settings
  - **Template-driven** — templates producing output
- **Reactive**
  - FRP — behaviours and events
  - ReactiveX — composable async streams
  - Actor — isolated processes with mailboxes
  - CSP — communicating sequential processes
  - Stream processing — continuous queries over streams
- **Mixed paradigms** — most real systems are
  - Functional core, imperative shell
  - Object model, functional services
  - Declarative config, imperative orchestration
  - Functional event-sourced core, OO adapters

The same transfer in each paradigm:

```python
# Imperative OO
class TransferService:
    def transfer(self, from_id, to_id, amount):
        with self.uow:
            a = self.accounts.get(from_id)
            b = self.accounts.get(to_id)
            a.debit(amount)
            b.credit(amount)
            self.uow.commit()

# Functional
def transfer(state, cmd):
    a = state.accounts[cmd.from_id]
    if cmd.amount > a.balance:
        return Error("insufficient")
    new_a = a.with_balance(a.balance - cmd.amount)
    return Ok(state.updated(accounts={cmd.from_id: new_a, ...}))

# Reactive / event-sourced
transfers = transfer_commands.flat_map(validate).flat_map(debit).flat_map(credit)
```

---

# Rung 6 — Architecture Style

*How do the parts relate?*

- **Layered**
  - Presentation → Application → Domain → Infrastructure
  - Each layer talks only to the one below
- **Hexagonal (Ports & Adapters)**
  - Application core with ports (interfaces)
  - Adapters on the outside (DB, HTTP, queue)
  - Core depends on ports, not on adapters
- **Clean / Onion**
  - Domain at the centre
  - Use cases around it
  - Adapters at the edge
  - Dependency direction inward
- **Microservices**
  - One bounded context per service
  - Independent deployment
  - RPC / messaging between services
- **Modular monolith**
  - One deployment
  - Internal modules with explicit boundaries
  - Modules can be extracted later
- **Event-driven**
  - Services react to events
  - Event log as source of truth
  - Producers and consumers decoupled
- **CQRS**
  - Separate write model and read model
  - Commands go to the write side
  - Queries go to the read side
  - Synchronisation between them (eventual)
- **Event sourcing**
  - Events are the source of truth
  - State = fold(events)
  - Projections derive read models
- **Saga / Process manager**
  - A long-running coordinator
  - Steps with compensation
  - Orchestrated or choreographed
- **Pipeline / ETL**
  - Extract → Transform → Load
  - Filters, maps, reducers
- **Serverless**
  - Functions as the unit
  - Platform manages lifecycle
- **Service mesh**
  - Sidecar proxies handle cross-cutting concerns
  - Services talk to each other through the mesh
- **Microkernel / Plugin**
  - A small core
  - Plugins extend it
  - The core knows only the plugin contract
- **Blackboard**
  - A shared data structure
  - Independent agents contribute
- **Broker**
  - A mediator of message passing
  - Clients decoupled from each other
- **Mediator**
  - A central coordinator
  - Colleagues talk through it
- **Pipes & Filters**
  - A sequence of filters
  - Each transforms a stream

The same transfer in each architecture:

- **Layered** — `TransferController → TransferService → AccountRepository → DB`
- **Hexagonal** — `TransferUseCase` depends on `AccountRepository` port; `PostgresAccountRepo` adapts it
- **CQRS** — `TransferCommandHandler` writes; `BalanceQueryHandler` reads a projection
- **Event-sourced** — `TransferUseCase` emits `Debited` + `Credited`; projections update balances
- **Saga** — a `TransferSaga` coordinates `DebitBankA → CreditBankB` with compensation
- **Microservices** — `AccountService` and `TransferService` communicate via RPC

---

# Rung 7 — Integration Style

*How do parts talk?*

- **In-process**
  - Function call
  - Method call
  - Shared memory
- **Remote procedural**
  - RPC — Remote Procedure Call
  - gRPC — typed, streaming-capable
  - JSON-RPC
  - SOAP
- **HTTP**
  - REST — resources, verbs, status codes
  - HTTP RPC — endpoints as actions
  - HATEOAS — hypermedia-driven
- **Query languages**
  - GraphQL — client-specified queries
  - OData
- **Messaging**
  - Message queue — point-to-point
  - Publish/subscribe — fan-out
  - Event bus — event routing
  - Kafka — distributed log
  - RabbitMQ — broker
  - NATS — lightweight pub/sub
  - SQS / SNS — AWS primitives
- **Event streaming**
  - Kafka topics
  - Kinesis streams
  - EventBridge
  - Pulsar
- **Shared state**
  - Shared database (anti-pattern, but exists)
  - Shared cache
  - Shared filesystem
- **Batch**
  - File transfer
  - Periodic batch jobs
  - ETL
- **Webhook / callback**
  - Push notifications
  - Callback URL
- **Service discovery**
  - DNS
  - Consul
  - etcd
  - Kubernetes Services

The same transfer over each integration style:

- **RPC** — `POST /transfer {from, to, amount}`
- **REST** — `POST /accounts/{id}/transfers {to, amount}`
- **GraphQL** — `mutation { transfer(from: "A", to: "B", amount: 100) { id } }`
- **Message** — `queue.publish(TransferCommand(...))`
- **Event** — `event_bus.publish(MoneyTransferred(...))` after the fact
- **Batch** — nightly batch file of transfers

---

# Rung 8 — Persistence Style

*How does state live?*

- **CRUD**
  - Create / Read / Update / Delete rows
  - State as it is now
  - Updates overwrite
- **Event sourcing**
  - Append events
  - State = fold(events)
  - No direct updates
- **CQRS + event sourcing**
  - Write side stores events
  - Read side stores projections
  - Projections are rebuildable
- **Snapshot + log**
  - Periodic snapshot
  - Log since snapshot
  - Restore = snapshot + replay
- **Append-only log**
  - All writes are appends
  - No updates or deletes
  - Examples: Kafka, WAL
- **Key-value**
  - Redis, DynamoDB
  - Simple lookup by key
- **Document**
  - MongoDB, CouchDB
  - Whole-document read/write
- **Relational**
  - Tables, rows, foreign keys
  - Transactions with ACID
- **Graph**
  - Nodes and edges
  - Traversal queries
- **Time-series**
  - Points indexed by time
  - Retention policies
- **Ledger**
  - Double-entry accounting
  - Immutable entries
  - Balance = sum
- **Materialised view**
  - Precomputed query result
  - Updated on write
- **Cache**
  - Fast, approximate
  - TTL, eviction

The same transfer in each persistence style:

- **CRUD** — update two rows in a transaction
- **Event sourcing** — append `Debited` and `Credited` events
- **Ledger** — insert two entries, one debit one credit
- **Time-series** — append a balance point to each account's series
- **Document** — replace the two account documents

---

# Rung 9 — Failure Style

*How is failure modelled and handled?*

- **Exceptions**
  - Throw on error
  - Catch at boundary
  - Checked vs unchecked
  - Stack unwinding
- **Result types**
  - `Result<T, E>` — value or error
  - `Either<L, R>` — left or right
  - `Option<T>` — value or absence
  - `Maybe<T>` — value or nothing
  - Exhaustive handling via pattern match
- **Error codes**
  - Return an integer
  - Caller checks
  - C-style
- **Null / sentinel**
  - Return null on failure
  - Caller checks
  - Fragile
- **Panic / abort**
  - Crash the process
  - Caller restarts
- **Failure as data**
  - Error as a first-class value
  - Composable with success
- **Resilience patterns**
  - **Retry** — try again
  - **Circuit breaker** — fail fast when downstream is bad
  - **Bulkhead** — isolate failure domains
  - **Timeout** — give up after a while
  - **Fallback** — degrade gracefully
  - **Hedged request** — race two attempts
  - **Idempotency key** — safe to retry
  - **Compensation** — undo on failure (saga)
  - **Dead-letter queue** — park failed messages
  - **Poison message handling** — skip or quarantine

The same "what if credit fails after debit" in each style:

- **Exception** — rollback transaction, rethrow
- **Result** — return `Err(CreditFailed)`; caller compensates
- **Saga** — compensating action: `UndoDebit`
- **Circuit breaker** — trip if too many credit failures
- **Idempotency key** — safe to retry the whole thing

---

# Rung 10 — Concurrency Style

*How is parallel work structured?*

- **Thread pool** — a pool of OS threads
- **Lock-based** — mutexes, condition variables
- **Actor** — isolated processes with mailboxes
- **CSP** — communicating sequential processes (channels)
- **Channel** — typed queue between goroutines/tasks
- **Async / await** — cooperative multitasking
- **Future / Promise** — a value to be filled later
- **Reactive stream** — a stream with backpressure
- **STM** — software transactional memory
- **Data-parallel** — operate on all elements at once
- **Task-parallel** — operate on distinct tasks
- **Event loop** — single-threaded event dispatch
- **Coroutine** — user-space pause/resume
- **Work stealing** — dynamic task distribution
- **Fork / join** — split and combine
- **Reactive manifesto** — responsive, resilient, elastic, message-driven

The same concurrent transfer:

- **Lock** — acquire both accounts in order, transfer, release
- **Actor** — send `Debit` to A's actor, then `Credit` to B's actor
- **CSP** — transfer goroutine reads from A's channel, writes to B's
- **STM** — atomic block on both accounts
- **Async** — `await debit(from); await credit(to)`
- **Saga** — coordinated by a saga actor, parallelisable across many transfers

---

# Rung 11 — Testing Style

*How is correctness established?*

- **Unit testing** — one unit in isolation
- **Integration testing** — units together with adapters
- **End-to-end testing** — the whole system
- **Property-based testing** — for all inputs, this holds
- **Fuzzing** — random inputs, look for crashes
- **Model-based testing** — a model generates test cases
- **Golden / snapshot testing** — output matches recorded
- **Contract testing** — provider and consumer agree
- **Mutation testing** — inject bugs, check tests catch them
- **Formal verification** — proof of correctness
- **Specification testing** — test against a spec
- **Chaos engineering** — inject failures in production
- **Shadow testing** — mirror production traffic
- **Canary analysis** — gradual rollout with metrics

The same "no overdraft" concern:

- **Unit** — `test_debit_fails_when_insufficient`
- **Property** — `∀ a, m: m ≤ a.balance ⇒ after(a, m).balance ≥ 0`
- **Model-based** — generate random transfer sequences
- **Formal** — prove the invariant holds on all reachable states
- **Chaos** — kill the DB during a transfer, verify no overdraft
- **Canary** — deploy the new transfer code, watch balances

---

# Rung 12 — Operational Style

*How is the system observed, deployed, and evolved?*

- **Observability**
  - Logs — discrete events
  - Metrics — numeric time series
  - Traces — causal chains across services
  - Events — domain-level facts
  - Profiles — performance hot spots
  - Distributed tracing — spans across boundaries
- **Reliability**
  - SLI / SLO / SLA
  - Error budget
  - Incident response
  - Runbooks
  - Postmortems
  - Chaos engineering
- **Deployment**
  - Monolith deploy
  - Blue / green
  - Canary
  - Rolling
  - Shadow
  - Feature flag
  - A / B test
- **Evolution**
  - Backwards-compatible API
  - Schema evolution
  - Data migration
  - Expand / contract
  - Deprecation window
- **Supply chain**
  - SBOM
  - Signed builds
  - Reproducible build
  - Provenance
  - Vulnerability scanning

The same transfer, operationally:

- Log every transfer with a correlation ID
- Metric: `transfers_total`, `transfer_duration_ms`
- Trace: `transfer` span with `debit` and `credit` children
- SLO: 99.9% under 200ms
- Canary: 1% of traffic first
- Feature flag: new transfer code behind a flag
- Error budget: if we burn it, freeze deploys

---

# The Same Concern, Realised Differently

Take one concern — **"the account must never go negative"** — and see how each rung expresses it.

| Rung | Realisation |
|---|---|
| Domain model | `Account.debit()` raises if insufficient |
| Contract | `NonNegative[Money]` type / precondition / invariant |
| Control | guard clause, state-machine guard, saga compensation |
| Composition | `Result` monad short-circuits; validation applicative accumulates |
| Paradigm | pure function returns `Result`; OO method raises; actor refuses message |
| Architecture | aggregate enforces; command handler rejects; saga compensates |
| Integration | API returns 422; message handler NACKs; event handler is a no-op |
| Persistence | DB constraint `CHECK(balance >= 0)`; event-sourced fold rejects |
| Failure | exception; `Err`; dead-letter; circuit breaker |
| Concurrency | lock; STM; actor serialises |
| Testing | unit, property, model-based, formal, chaos |
| Operational | alert on any negative balance ever occurring |

**The same invariant is realised at every rung, with different mechanisms.** Choosing the mechanisms at each rung *is* the design.

---

# Named Combinations

Design patterns are **named combinations of rung-choices**. Naming them lets us refer to a whole stack of decisions with one word. The list is not exhaustive — it is a vocabulary.

- **DDD aggregate** = rich model + aggregate root + invariant + repository + domain events
- **Hexagonal** = architecture (ports & adapters) + dependency injection + testable core + domain model at the centre
- **Clean** = onion + use cases + dependency rule + adapters at the edge
- **CQRS** = architecture (separate read/write) + command/query contract + independent models
- **CQRS + event sourcing** = CQRS + append-only log + projections + rebuildable read side
- **Saga** = workflow + compensation + idempotency + orchestration or choreography
- **Process manager** = long-running coordinator + saga + events
- **Functional core, imperative shell** = pure functions in the core + effects at the edges + imperative adapters
- **Event-driven** = message + event + pub/sub + eventual consistency
- **Microservices** = architecture (bounded context per service) + independent deployment + RPC/messaging
- **Modular monolith** = one deployment + module boundaries + explicit APIs
- **Serverless** = function-as-unit + platform-managed lifecycle + event triggers
- **Pipes & filters** = pipeline + composable filters + streaming
- **MVC / MVVM / MVP** = UI architecture patterns
- **Broker** = mediator of message passing
- **Mediator** = central coordinator
- **Blackboard** = shared data + independent agents
- **Microkernel** = small core + plugins + contract
- **Layered** = stack of layers + downward dependency
- **Repository** = persistence abstraction + collection-like interface
- **Unit of work** = transaction boundary + change tracking
- **Outbox pattern** = DB write + message publish in one transaction + relay
- **Inbox pattern** = idempotent consumption + dedup
- **Strangler fig** = incremental replacement + compatibility shim
- **Anti-corruption layer** = adapter that translates between models
- **Circuit breaker** = resilience pattern + failure detection + fallback
- **Bulkhead** = isolation + resource partition
- **Retry with backoff** = resilience + idempotency + jitter
- **Hedged request** = race two attempts + first wins
- **Idempotency key** = safe retry contract
- **Dead-letter queue** = failed message parking
- **Eventual consistency** = CAP choice + projections + reconciliation
- **2PC** = distributed transaction + coordinator + prepare/commit
- **CAP theorem** = consistency/availability/partition tradeoff
- **CQS** = command/query separation

Each pattern is a **point in the combination space**. Many other points exist without names — the space is huge, and naming is ad-hoc.

---

# One Fine Application

Pick one choice at each rung. The result is a single design.

| Rung | Choice |
|---|---|
| Domain model | Rich DDD aggregate with value objects and domain events |
| Contract | Refinement types + invariants + CQS |
| Control | State machine + saga for cross-account transfers |
| Composition | Result monad + pipeline |
| Paradigm | Functional core, imperative shell |
| Architecture | Hexagonal + CQRS + event sourcing |
| Integration | gRPC internally + message queue for cross-account |
| Persistence | Append-only event log + projections |
| Failure | Result types + retry + compensation + idempotency key |
| Concurrency | Actor per aggregate + async/await at the edge |
| Testing | Property-based on pure core + integration + contract tests |
| Operational | Distributed tracing + SLO + canary + feature flag |

```python
# the functional core: pure, testable, invariant-preserving
def debit(account: Account, amount: PositiveMoney) -> Result[Account, InsufficientFunds]:
    if amount > account.balance:
        return Err(InsufficientFunds(account.id, amount))
    return Ok(account.with(balance=account.balance - amount))

# the imperative shell: effects, adapters, logging
class TransferUseCase:
    def __init__(self, repo: AccountRepository, bus: EventBus, uow: UnitOfWork):
        self.repo, self.bus, self.uow = repo, bus, uow

    def execute(self, cmd: TransferCommand) -> Result[TransferId, Error]:
        with self.uow:
            with self.repo.get(cmd.from_id) as from_:
                with self.repo.get(cmd.to_id) as to:
                    result = (debit(from_, cmd.amount)
                              .bind(credit(to, cmd.amount))
                              .map(lambda accts: TransferId.new()))
                    return result

# the projection: reads from the event log
def project_balances(events: Iterable[Event]) -> Dict[AccountId, Money]:
    return reduce(apply_event, events, {})
```

This is **one fine application**: twelve choices, baked together. Change one choice — say persistence to CRUD — and the whole design shifts. Change the paradigm to OO and the pure core becomes methods. Change architecture to microservices and the repository becomes an RPC port.

**The design is the combination, not any single choice.**

---

# The Combination Space

How big is the space?

- ~10 alternatives per rung
- ~12 rungs
- 10¹² combinations

No one can name them all. But patterns exist for the *common* combinations — the ones that solve recurring problems in recurring ways. That is why the pattern catalog exists and why it is small relative to the space.

The space has **structure**:

- Some combinations are **coherent** — they reinforce each other
  - Functional core + result types + property-based testing
  - Rich aggregate + repository + unit of work
  - CQRS + event sourcing + projections
- Some combinations are **incoherent** — they fight each other
  - Pure functional + shared mutable state + locks
  - Event sourcing + CRUD updates + no snapshots
  - Microservices + shared database + tight coupling
- Some combinations are **fragile** — they work at small scale, break at large
- Some are **robust** — they degrade gracefully

The design skill is knowing which combination fits which problem.

---

# Design Principles

Why do some combinations work and others don't?

- **Cohesion** — things that change together live together
- **Coupling** — things that change independently live apart
- **Invariants** — preserved at one place, checked everywhere
- **Boundaries** — where an abstraction can change without touching callers
- **Direction** — dependencies point toward stable things
- **Explicitness** — hidden coupling is the enemy
- **Reversibility** — choices you can change later are cheaper than choices you can't
- **Locality** — a change has a small blast radius
- **Totality** — every case is handled
- **Failure isolation** — one failure doesn't cascade
- **Observability** — you can see what the system is doing

These principles hold across rungs. A violation at any rung shows up as a violation at another.

---

# Conclusion

The syntax traversal answered: *what forms exist?*
The design traversal answers: *what choices exist?*

At every rung the same problem is solved, but with different design decisions. Those decisions **compose**: a domain model, a contract style, a control structure, a paradigm, an architecture, an integration style, a persistence style, a failure style, a concurrency style, a testing style, an operational style — together they *are* the design.

Naming is partial. The design space is huge; patterns name only the common combinations. But the structure is learnable:

- Rungs are the **axes** of decision.
- Within a rung, **alternatives** are the design choice.
- Across rungs, **coherence** is what makes a design good.
- Patterns are **named points** in the space.

A fine application is not one clever choice. It is a **coherent stack of choices across every rung**, with invariants preserved, boundaries respected, and dependencies pointing the right way.

Read code by descending the rungs: what is its domain model? its contract style? its control structure? its paradigm? its architecture? Reading this way tells you *what kind of system you are looking at*.

Write code by ascending the rungs: choose a domain model, then a contract, then a control structure, then a paradigm, then an architecture — each choice constrained by the ones below, and constraining the ones above.

The ladder is a cycle here too: the architecture you choose becomes the domain model the next system sees. Microservices were a design choice; today they are a domain assumption. Kubernetes was an abstraction; today it is the environment. Every layer above becomes the ground for the next layer below.

---

*Report length: 12 design rungs, ~500 design concepts, ~40 named patterns, one running problem threaded through every rung.*
