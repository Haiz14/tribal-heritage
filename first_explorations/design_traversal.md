# The Ladder of Code — Design Traversal (Nested)

*The syntax traversal climbed forms: atom → expression → combination → abstraction. This traversal climbs **design**: the same cycle, but the atoms are **concerns**, the combinations are **ways concerns co-vary**, and the abstractions are **named design concepts** — which become the concerns of the next level. Every level is structured as **Expressions → Combinations → Abstractions**. Every list is **nested** so alternatives are siblings and refinements are children.*

---

## How to Read This

- **Siblings are alternatives** — pick one. `Entity / Value Object / Service` are three ways to shape a domain thing.
- **Children refine the parent** — `Rich model → Aggregate → Invariant` means an invariant is a concern *inside* an aggregate, which is a *kind of* rich model.
- **Depth is arbitrary** — go as deep as the domain has structure.
- **Cross-references** — a concept at level N is the *expression* for level N+1. The same concept may appear at multiple levels; that is the ladder looping.

**The running problem** threaded through every level: *Transfer 100 units from account A to B. Preserve non-negative balance. Allow reversal within 24h.*

```
        +------------------------------+
        |                              |
        v                              |
   EXPRESSIONS --> COMBINATIONS --> ABSTRACTIONS
        ^                              |
        |                              |
        +---- abstractions become -----+
              expressions again
```

---

# Level 0 — Design Atoms (Concerns)

*The primitive concerns any design must address. These are the "expressions" of the design ladder — indivisible until composed.*

### Expressions — by concern family

- **Structural concerns** (what a thing *is*)
  - **Identity** — "which thing is this?"
    - Nominal identity — "it's account A because it says so"
    - Referential identity — "it's the same object in memory"
    - External identity — "its ID in another system"
  - **Value** — "what does this mean?"
    - Scalar value — "100"
    - Composite value — "100 USD"
    - Interpreted value — "100 units that mean 'a refund'"
  - **Relation** — "how are these connected?"
    - Ownership — "this entry belongs to that account"
    - Association — "this transfer links A and B"
    - Hierarchy — "this is a sub-account of that"
  - **Place** — "where does it live?"
    - Storage location — "in the accounts table"
    - Network location — "on shard 3"
    - Logical location — "in the billing domain"
- **Semantic concerns** (what a thing *means*)
  - **Validity** — "does this make sense?"
    - Syntactic validity — "is it well-formed?"
    - Semantic validity — "does it mean something coherent?"
    - Domain validity — "does the domain allow it?"
  - **Constraint** — "what must always hold?"
    - Local constraint — "amount > 0"
    - Cross-field constraint — "sum(entries) = balance"
    - Temporal constraint — "reversal allowed within 24h"
  - **Promise** — "what will happen?"
    - Functional promise — "returns the new balance"
    - Behavioural promise — "will not overdraft"
    - Temporal promise — "completes within 200ms"
- **Dynamic concerns** (what a thing *does*)
  - **State** — "what is the situation right now?"
    - Value state — "balance = 500"
    - Lifecycle state — "status = Pending"
    - Ephemeral state — "in-flight transfer"
  - **Transition** — "what changes state?"
    - Atomic transition — "debit changes balance"
    - Composite transition — "transfer changes two accounts"
    - Conditional transition — "post only if both debits succeeded"
  - **Effect** — "what does it do to the world?"
    - Pure effect — "returns a value, touches nothing"
    - Local effect — "mutates a field"
    - External effect — "sends an email, writes to a DB"
  - **Sequence** — "in what order?"
    - Mandatory order — "validate then debit"
    - Commutative — "order doesn't matter"
    - Causal — "credit only after debit succeeded"
- **Control concerns** (what governs behaviour)
  - **Condition** — "under what circumstances?"
    - Precondition — "before the operation"
    - Invariant — "during and after"
    - Postcondition — "after the operation"
  - **Guard** — "when is this allowed?"
    - Entry guard — "only in status Pending"
    - Transition guard — "only within 24h"
    - Exit guard — "only if balance ≥ 0"
  - **Branch** — "which path?"
    - Two-way — "succeed or fail"
    - Multi-way — "Pending / Posted / Reversed"
    - Exhaustive — "all cases covered"
- **Observational concerns** (what can be seen)
  - **Observation** — "what can be observed?"
    - Event — "something happened"
    - Metric — "a number over time"
    - Trace — "a chain of causality"
  - **Time** — "when?"
    - Instant — "at 12:30:00"
    - Interval — "within 24h"
    - Order — "before / after"
  - **Actor** — "who?"
    - Human actor — "the customer"
    - System actor — "the scheduler"
    - External actor — "the partner bank"
  - **Message** — "what is communicated?"
    - Command — "do this"
    - Event — "this happened"
    - Query — "what is this?"

### Combinations

*None.* Concerns are uncomposed; there is no design vocabulary yet.

### Abstractions

*None.* Nothing is named.

```text
identity:    "account A, not account B"
value:       "100 USD"
validity:    "amount must be positive"
state:       "balance = 500, status = Active"
transition:  "debit changes balance down"
effect:      "money moves"
sequence:    "validate, debit, credit"
constraint:  "balance >= 0 at all times"
promise:     "complete or fail cleanly"
```

---

# Level 1 — Primitive Design Combinations (Pairings)

*Concerns that co-vary are paired. A pairing is not yet named — it is a coupling that recurs in every design.*

### Expressions

- All Level 0 concerns (structural, semantic, dynamic, control, observational)

### Combinations — by pairing family

- **Structural pairings** (how a thing is shaped)
  - **Identity + validity**
    - "an account that can be valid or invalid"
    - "a transfer that can be pending or rejected"
  - **Value + immutability**
    - "a fixed amount" — `100 USD` never changes once created
    - "a fixed identity" — `AccountId("a-42")`
  - **Relation + traversal**
    - "a transfer you can follow from A to B"
    - "an account's history you can walk"
  - **Place + resource**
    - "the accounts table holds accounts"
    - "shard 3 holds the east-region accounts"
- **Semantic pairings** (how meaning coheres)
  - **Constraint + enforcement**
    - "balance ≥ 0, checked on every debit"
    - "amount > 0, checked on construction"
  - **Promise + verification**
    - "completes or fails; verified by postcondition"
    - "no overdraft; verified by invariant"
  - **Validity + rejection**
    - "if invalid, reject with a reason"
- **Dynamic pairings** (how change is structured)
  - **State + transition**
    - "Pending → Posted"
    - "Pending → Reversed"
    - "Active → Frozen → Closed"
  - **Effect + sequence**
    - "debit then credit"
    - "write event then publish"
    - "validate then act"
  - **Condition + action**
    - "if amount ≤ balance, debit"
    - "if within 24h, allow reversal"
- **Control pairings** (how behaviour is governed)
  - **Condition + branch**
    - "if valid, proceed; else reject"
  - **Guard + transition**
    - "post only if status = Pending"
    - "reverse only if within 24h"
- **Observational pairings** (how things are seen)
  - **Actor + message**
    - "an account actor that receives Debit"
    - "a customer that sends TransferCommand"
  - **Time + event**
    - "MoneyTransferred at 12:30"
    - "TransferReversed within 24h"
  - **Observation + metric**
    - "every transfer emits a duration metric"

### Abstractions

*None formally named.* Every team invents its own names for these pairings.

```python
# The pairings, before they are named
account_identity    = "account-42"
account_value       = Money(500, "USD")
account_validity    = account_value.amount >= 0
condition           = lambda amt: amt <= account_value.amount
action              = lambda amt: account_value.amount - amt
state               = "Pending"
transition          = "Posted"
effect_sequence     = ["debit", "credit"]
constraint          = "balance >= 0"
promise             = "complete or fail"
```

---

# Level 2 — Design Primitives (First Named Abstractions)

*Pairings compose into small design atoms, and these are **named**. The name is what the next level will use as its expression.*

### Expressions

- All Level 1 pairings

### Combinations — by primitive family

- **Data-shaped primitives** (what things *are*)
  - **Entity** = identity + validity + state + lifecycle
    - Account (identity, balance, status)
    - Transfer (identity, from, to, amount, status)
  - **Value Object** = value + immutability + equality-by-value
    - Money (amount, currency)
    - AccountId
    - TransferId
    - DateRange
  - **Refinement type** = value + constraint
    - `PositiveMoney` (Money where amount > 0)
    - `NonNegativeBalance` (Money where amount ≥ 0)
    - `AccountStatus` (enum: Pending | Posted | Reversed)
  - **Enum** = set of named alternatives
    - `TransferState = PENDING | POSTED | REVERSED`
    - `Currency = USD | EUR | JPY`
  - **Record** = product of named fields
    - `TransferRecord = {from, to, amount, at}`
- **Behaviour-shaped primitives** (what things *do*)
  - **Invariant** = constraint + enforcement
    - "balance ≥ 0" + check on every debit
    - "sum(entries) = balance" + check on every write
    - "transfer amount > 0" + check on construction
  - **Contract** = precondition + postcondition + invariant
    - `transfer`: pre(amount > 0 ∧ from.balance ≥ amount), post(...), inv(balance ≥ 0)
  - **Guard clause** = condition + early-return
    - "if insufficient funds, return Err"
    - "if account frozen, return Err"
  - **Guard** = condition + branch
    - "if status = Pending, allow posting"
    - "if status ≠ Pending, reject"
  - **State machine** = state + transition + guard
    - Transfer: Pending → Posted → Reversed
    - Account: Active → Frozen → Closed
  - **Result pipeline** = effect + sequence + error
    - validate → debit → credit → record, short-circuit on Err
  - **Failure primitive** = error type + propagation
    - `Result<T, E>`, `Option<T>`, exception, error code
- **Messaging-shaped primitives** (what is communicated)
  - **Domain event** = time + effect + identity + value
    - `MoneyTransferred(from, to, amount, at)`
    - `TransferReversed(id, at)`
  - **Command** = intent + identity + payload
    - `TransferCommand(from, to, amount)`
    - `ReverseCommand(id)`
  - **Query** = question + identity + shape
    - `BalanceQuery(accountId)`
    - `TransferHistoryQuery(accountId, window)`
  - **Message envelope** = payload + metadata
    - correlation id, causation id, timestamp, version

### Abstractions — by family

- **Data primitives**
  - Entity
  - Value Object
  - Refinement type
  - Enum
  - Record
- **Behaviour primitives**
  - Invariant
  - Contract
  - Guard clause
  - Guard
  - State machine
  - Result pipeline
  - Failure primitive
- **Messaging primitives**
  - Domain event
  - Command
  - Query
  - Message envelope

```python
# Data primitives
@dataclass(frozen=True)
class Money:                                     # Value Object
    amount: int
    currency: str

@dataclass(frozen=True)
class AccountId:                                 # Value Object
    value: str

class Account:                                   # Entity
    id: AccountId
    balance: Money
    status: AccountStatus

    def debit(self, amount: Money) -> Result[None, Error]:   # Contract + guard
        if amount.amount > self.balance.amount:              # Guard clause
            return Err(InsufficientFunds(self.id, amount))
        self.balance = Money(self.balance.amount - amount.amount, ...)
        return Ok(None)

class TransferState(StateMachine):               # State machine
    PENDING  → POSTED    [guard: account credits succeeded]
    POSTED   → REVERSED  [guard: within 24h]
    PENDING  → CANCELLED
```

The same "no overdraft" concern, named:

- Invariant: `balance ≥ 0`
- Guard clause: `if amount > balance: return Err`
- Refinement type: `NonNegativeBalance`
- Contract: `pre(from.balance ≥ amount)`
- State machine: `Pending → Posted [guard: all debits succeeded]`

---

# Level 3 — Design Patterns (Combinations of Primitives)

*Primitives compose into patterns. A pattern is a named combination of primitives that solves a recurring problem.*

### Expressions

- All Level 2 primitives: Entity, Value Object, Refinement type, Enum, Record, Invariant, Contract, Guard clause, Guard, State machine, Result pipeline, Failure primitive, Domain event, Command, Query, Message envelope

### Combinations — by pattern family

- **Persistence patterns** (how state is stored and retrieved)
  - **Repository** = Aggregate + persistence interface + collection-like API
    - `AccountRepository.get(id) → Account`
    - `AccountRepository.save(account)`
    - hides DB, exposes collection semantics
  - **Aggregate** = Entity + Invariant + boundary + members
    - Account (root) + entries (members) + balance ≥ 0 (invariant) + "only root touched from outside" (boundary)
  - **Unit of Work** = transaction + change tracking + commit/rollback
    - `with uow: save(a); save(b); uow.commit()`
  - **Outbox** = DB write + message publish in one transaction
    - write outbox row with the aggregate; a relay publishes it
  - **Inbox** = idempotent consumption + dedup
    - record message id; skip if already processed
- **Orchestration patterns** (how work is coordinated)
  - **Use case** = Command/Query + Contract + Aggregate operations + Result
    - `TransferUseCase.execute(TransferCommand) → Result[TransferId, Error]`
  - **Saga** = State machine + compensation + events + cross-aggregate coordination
    - TransferSaga: `Debit(from) → Credit(to) → Emit(MoneyTransferred)`
    - Compensation: `UndoDebit(from)` if `Credit(to)` fails
    - **Orchestrated** — a central coordinator drives the steps
    - **Choreographed** — each party reacts to events from the previous
  - **Process manager** = long-running coordinator + state + saga
    - coordinates a transfer that spans banks
    - **Waiting state** — "held until partner confirms"
    - **Timeout state** — "retry or compensate after 5 minutes"
- **Control flow patterns** (how steps are structured)
  - **Middleware** = interceptor + pipeline
    - `auth → validate → handle → audit → respond`
    - each stage wraps the next
  - **Pipeline** = sequence of step functions with typed boundaries
    - `validate | debit | credit | record`
  - **Policy** = condition + decision
    - `if amount > 10000: require approval`
  - **Specification** = predicate + composition
    - `isActive.and(isOverLimit)` — combinable conditions
- **Messaging patterns** (how things communicate)
  - **Domain event publisher** = Domain event + dispatch
    - `publisher.publish(MoneyTransferred(...))`
  - **Event handler** = Domain event + reaction
    - `on(MoneyTransferred) → send_receipt(...)`
  - **Command handler** = Command + use case
    - `handle(TransferCommand) → use case.execute(cmd)`
  - **Query handler** = Query + read model
    - `handle(BalanceQuery) → projection.get(id)`
- **Adapter patterns** (how systems translate)
  - **Anti-corruption layer** = adapter + translation
    - translate external bank's model to internal `Account`
  - **Strangler fig** = new code + compatibility shim + incremental cutover
    - replace `OldTransferService` while keeping `transfer()` stable
  - **Facade** = simplified interface over a subsystem
    - `BankingFacade.transfer(from, to, amount)` hides the saga

### Abstractions — by family

- **Persistence patterns**
  - Repository
  - Aggregate
  - Unit of Work
  - Outbox
  - Inbox
- **Orchestration patterns**
  - Use case
  - Saga
  - Process manager
- **Control flow patterns**
  - Middleware
  - Pipeline
  - Policy
  - Specification
- **Messaging patterns**
  - Domain event publisher
  - Event handler
  - Command handler
  - Query handler
- **Adapter patterns**
  - Anti-corruption layer
  - Strangler fig
  - Facade

```python
# Persistence + orchestration + messaging
class TransferUseCase:                                    # use case
    def __init__(self, repo: AccountRepository, outbox: Outbox, uow: UnitOfWork):
        self.repo, self.outbox, self.uow = repo, outbox, uow

    def execute(self, cmd: TransferCommand) -> Result[TransferId, Error]:
        with self.uow:
            with self.repo.get(cmd.from_id) as a, self.repo.get(cmd.to_id) as b:
                r = (validate(cmd)                            # specification
                     .bind(lambda _: a.debit(cmd.amount))     # aggregate + guard
                     .bind(lambda _: b.credit(cmd.amount))
                     .map(lambda _: TransferId.new()))
            if r.is_ok():
                self.outbox.add(MoneyTransferred(...))        # outbox
        return r

class TransferSaga:                                       # saga
    def on(self, cmd: TransferCommand):
        return (debit(cmd.from, cmd.amount)
                .bind(lambda _: credit(cmd.to, cmd.amount))
                .on_err(self._compensate_debit))

    def _compensate_debit(self, err):
        return reverse_debit(err.transfer_id)             # compensation
```

The same "no overdraft" concern, at the pattern level:

- Aggregate enforces invariant
- Guard clause enforces precondition
- Contract documents it
- Saga compensates if credit fails after debit
- Outbox ensures event is published iff the DB write succeeded

---

# Level 4 — Architectural Patterns (Combinations of Design Patterns)

*Design patterns compose into architectures. An architecture is a named combination of patterns with a **governing rule** — usually a direction of dependency.*

### Expressions

- All Level 3 patterns: Repository, Aggregate, Unit of Work, Outbox, Inbox, Use case, Saga, Process manager, Middleware, Pipeline, Policy, Specification, Domain event publisher, Event handler, Command handler, Query handler, Anti-corruption layer, Strangler fig, Facade

### Combinations — by architectural family

- **Structure architectures** (how parts are arranged)
  - **Layered** = stack of layers + downward dependency
    - Presentation → Application → Domain → Infrastructure
    - Each layer talks only to the one below
    - **Strict** — no layer skipping
    - **Relaxed** — layer can call any layer below
  - **Hexagonal (Ports & Adapters)** = Use case + Ports (interfaces) + Adapters + dependency direction inward
    - Core = use cases + domain
    - Ports declare what core needs
    - Adapters implement them
    - `TransferUseCase` depends on `AccountRepository` port; `PostgresAccountRepo` adapts it
  - **Clean / Onion** = Hexagonal + dependency rule + use-case boundary + domain at centre
    - Dependencies point inward
    - Nothing in the core knows about the outside
  - **Microkernel** = small core + plugin contract + plugins
    - Core = transfer engine
    - Plugins = tax calculators, fraud checks
- **Data flow architectures** (how data moves)
  - **CQRS** = Command handler + Query handler + separate write and read models + sync
    - Commands go to write side
    - Queries go to read side
    - **Projection** bridges them
    - **Immediate** — sync projection
    - **Eventual** — async projection
  - **Event sourcing** = Event store + fold + projections + rebuildable read side
    - Append events
    - State = fold(events)
    - **Snapshot** — periodic state snapshot
    - **Replay** — rebuild from events
  - **CQRS + event sourcing** = CQRS + event sourcing + projections + eventual consistency
    - Write side stores events
    - Read side is a projection
    - Both rebuildable
  - **Pipes & filters** = sequence of filters + typed streams + composition
    - `validate | enrich | post | record`
- **Coordination architectures** (how parts talk)
  - **Broker** = mediator of message passing + clients decoupled
    - `MessageBroker` sits between services
  - **Blackboard** = shared data + independent agents + opportunistic activation
    - Agents look at shared state; whoever can act, acts
  - **Mediator** = central coordinator + colleagues talk through it
    - `TransferCoordinator` mediates between accounts and ledger
- **Boundary architectures** (how inside meets outside)
  - **Anti-corruption layer** = adapter + translation at the boundary
  - **Facade** = simplified interface over a subsystem
  - **Gateway** = single entry point for external clients
    - `APIGateway` routes to services
  - **Strangler fig** = incremental replacement across a boundary

### Abstractions — by family

- **Structure**
  - Layered (strict / relaxed)
  - Hexagonal
  - Clean / Onion
  - Microkernel
- **Data flow**
  - CQRS (immediate / eventual)
  - Event sourcing (snapshot / replay)
  - CQRS + event sourcing
  - Pipes & filters
- **Coordination**
  - Broker
  - Blackboard
  - Mediator
- **Boundary**
  - Anti-corruption layer
  - Facade
  - Gateway
  - Strangler fig

```python
# Hexagonal: use case at the centre, adapters at the edge
class TransferUseCase:                                    # core
    def __init__(self, repo: AccountRepository, outbox: Outbox):
        self.repo, self.outbox = repo, outbox

    def execute(self, cmd: TransferCommand) -> Result[TransferId, Error]:
        with self.repo.transaction():
            a = self.repo.get(cmd.from_id)
            b = self.repo.get(cmd.to_id)
            return (a.debit(cmd.amount)
                     .bind(lambda _: b.credit(cmd.amount))
                     .map(lambda _: TransferId.new()))

# The port
class AccountRepository(Protocol):                        # port
    def get(self, id: AccountId) -> Account: ...
    def save(self, a: Account) -> None: ...
    def transaction(self) -> ContextManager: ...

# The adapter
class PostgresAccountRepo:                                # adapter
    def get(self, id): return self._row_to_account(self._db.fetchone(...))
    def save(self, a): self._db.execute("UPDATE accounts SET ...", ...)
    def transaction(self): return self._db.transaction()
```

```python
# Event sourcing: events are the source of truth
events = [
    AccountOpened(AccountId("A"), Money(1000, "USD")),
    AccountOpened(AccountId("B"), Money(0, "USD")),
    MoneyDebited(AccountId("A"), Money(100, "USD")),
    MoneyCredited(AccountId("B"), Money(100, "USD")),
]
balance_a = fold(events, balance_of(AccountId("A")))       # 900
balance_b = fold(events, balance_of(AccountId("B")))       # 100
```

The same "no overdraft" concern, at the architecture level:

- **Hexagonal** — invariant lives in `Account.debit` inside the core; adapters cannot bypass it
- **CQRS** — write side enforces; read side is a projection that trusts the write side
- **Event sourcing** — `MoneyDebited` event with negative balance is rejected before append
- **Pipes & filters** — a `validate_balance` filter rejects the flow

---

# Level 5 — System Patterns (Combinations of Architectures)

*Architectures compose into systems. A system is a named combination of architectures with a **deployment unit** and a **boundary**.*

### Expressions

- All Level 4 architectures: Layered, Hexagonal, Clean/Onion, Microkernel, CQRS, Event sourcing, CQRS+ES, Pipes & filters, Broker, Blackboard, Mediator, ACL, Facade, Gateway, Strangler fig

### Combinations — by system family

- **Deployment family** (how the system is packaged)
  - **Monolith**
    - **Big ball of mud** — no internal boundaries
    - **Modular monolith** — one deployment + module boundaries + explicit APIs
      - Same bounded contexts, in one process
      - Extractable later
  - **Microservices** = bounded context per service + CQRS + messaging + independent deploy
    - `AccountService` and `TransferService` each have their own architecture
    - Each service is a hexagonal or clean architecture internally
    - **Synchronous** — RPC between services
    - **Asynchronous** — events / messages between services
  - **Serverless** = functions + event triggers + managed lifecycle
    - Each handler is a function; the platform runs it
    - **FaaS** — functions as a service
    - **BaaS** — backend as a service
  - **Service-oriented (SOA)** = services + enterprise service bus + contracts
    - Classic SOA; services are coarse-grained
- **Integration family** (how parts talk across the system)
  - **Event-driven** = events + pub/sub + eventual consistency + projections
    - Services react to events
    - Event log is the integration backbone
    - **Event notification** — signal only, payload in the query
    - **Event-carried state transfer** — event carries full state
    - **Event sourcing across services** — shared log
  - **Service mesh** = sidecars + proxies + cross-cutting concerns + service identity
    - Each service talks through a sidecar
    - mTLS, routing, observability are the mesh's job
  - **RPC system** = service + RPC + contract
    - gRPC between services
    - Typed interfaces
- **Isolation family** (how failures are contained)
  - **Cell-based** = cells + bulkheads + routing
    - Partition customers into cells
    - Each cell is self-contained
    - **Blast-radius containment** — one cell's failure doesn't affect others
  - **Bulkhead system** = separate pools per concern
    - Separate DBs, queues, threads per tenant
- **Composition family** (how systems combine)
  - **Serverless + event-driven** = functions + events + queues + managed state
    - Each step of the transfer is a function triggered by an event
  - **BFF (Backend For Frontend)** = per-client adapter service
    - Mobile BFF, web BFF, partner BFF
  - **API gateway** = single entry + routing + auth + rate limit
  - **Aggregator** = fan-out + compose + return

### Abstractions — by family

- **Deployment**
  - Monolith (big ball of mud / modular)
  - Microservices (sync / async)
  - Serverless (FaaS / BaaS)
  - SOA
- **Integration**
  - Event-driven (notification / state transfer / sourcing)
  - Service mesh
  - RPC system
- **Isolation**
  - Cell-based
  - Bulkhead system
- **Composition**
  - Serverless + event-driven
  - BFF
  - API gateway
  - Aggregator

```yaml
# Microservices system
apiVersion: apps/v1
kind: Deployment
metadata: { name: transfer-service }
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: transfer
          image: transfer-service:1.2.0
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: account-service }
spec:
  replicas: 5
  template:
    spec:
      containers:
        - name: account
          image: account-service:2.1.0
```

```python
# Event-driven serverless
def on_transfer_requested(event, context):
    cmd = TransferCommand.from_event(event)
    return transfer_use_case.execute(cmd)

def on_money_transferred(event, context):
    send_receipt(event["from"], event["to"], event["amount"])
```

The same "no overdraft" concern, at the system level:

- **Microservices** — `AccountService` enforces the invariant; `TransferService` orchestrates
- **Modular monolith** — module `accounts` enforces; module `transfers` orchestrates
- **Event-driven** — a `MoneyDebited` event with negative balance is rejected by the account aggregate before append
- **Cell-based** — each cell has its own invariant enforcement; cross-cell transfers use saga

---

# Level 6 — Platform Patterns (Combinations of Systems)

*A platform is a named combination of systems with a **control plane**, a **data plane**, an **observability plane**, and a **security plane**.*

### Expressions

- All Level 5 systems: Monolith, Microservices, Serverless, SOA, Event-driven, Service mesh, RPC system, Cell-based, Bulkhead system, Serverless+ED, BFF, API gateway, Aggregator

### Combinations — by platform family

- **Compute platforms** (where code runs)
  - **Container platform** = containers + orchestrator + scheduler
    - **Kubernetes** — orchestration standard
    - **Nomad** — simpler orchestrator
    - **ECS** — AWS-managed
  - **Serverless platform** = functions + triggers + managed scaling
    - **Lambda / Cloud Functions / Vercel Functions**
    - **Edge functions** — run at CDN nodes
  - **VM platform** = VMs + hypervisor + IaaS
    - **EC2**, **GCE**, **Azure VM**
  - **PaaS** = managed runtime + deploy from git
    - **Heroku**, **Render**, **Fly.io**
  - **Edge platform** = edge nodes + CDN + routing + TLS + functions
    - Computation runs near users
- **Data platforms** (where data lives)
  - **Data mesh** = domains + data products + federated governance + self-serve platform
    - Each domain owns its data
    - Data products are published with contracts
    - A platform enables self-service
  - **Lakehouse** = data lake + warehouse + unified query
    - **Databricks**, **Snowflake**
  - **Data warehouse** = structured, modelled, BI-oriented
    - **BigQuery**, **Redshift**, **Snowflake**
  - **Operational database platform** = managed DBs
    - **RDS**, **Aurora**, **Cloud SQL**
  - **Streaming platform** = managed Kafka / Kinesis / Pulsar
- **ML platforms** (how models are trained and served)
  - **MLOps** = models + pipelines + registry + monitoring + feedback loop
    - Train → evaluate → register → deploy → monitor → retrain
  - **Feature store** = features + offline store + online store
  - **Vector database** = embeddings + similarity search
  - **Model serving** = model + inference endpoint + scaling
  - **RAG platform** = retrieval + generation pipeline
  - **Agent platform** = agents + tools + orchestration
- **Developer platforms** (how developers interact)
  - **Internal developer platform** = abstractions over systems + self-service + golden paths
    - Developers describe what they want; the platform provisions it
    - **Golden path** — the blessed way
    - **Self-service** — no tickets
  - **GitOps** = git as source of truth + reconcilers + drift detection
    - The cluster continuously reconciles toward git
  - **CI/CD platform** = pipelines + runners + artifacts
    - **GitHub Actions**, **GitLab CI**, **CircleCI**
- **Cross-cutting platform planes** (always present)
  - **Control plane** = orchestration + scheduling + configuration
  - **Data plane** = traffic + storage + compute
  - **Observability plane** = metrics + logs + traces
    - **OpenTelemetry** as the standard
    - **Prometheus** for metrics
    - **Jaeger** for traces
  - **Security plane** = identity + secrets + policy
    - **SPIFFE** for workload identity
    - **Vault** for secrets
    - **cert-manager** for certificates
- **Federation platforms** (across clouds)
  - **Hybrid / multi-cloud** = platforms + federation + portability
    - Workloads run across clouds
    - A control plane federates them

### Abstractions — by family

- **Compute**
  - Container platform
  - Serverless platform
  - VM platform
  - PaaS
  - Edge platform
- **Data**
  - Data mesh
  - Lakehouse
  - Data warehouse
  - Operational database platform
  - Streaming platform
- **ML**
  - MLOps
  - Feature store
  - Vector database
  - Model serving
  - RAG platform
  - Agent platform
- **Developer**
  - Internal developer platform
  - GitOps
  - CI/CD platform
- **Cross-cutting planes**
  - Control plane
  - Data plane
  - Observability plane
  - Security plane
- **Federation**
  - Hybrid / multi-cloud

```yaml
# Platform as a control plane: one declarative spec per service
apiVersion: platform/v1
kind: Service
metadata: { name: transfer }
spec:
  architecture: hexagonal
  system: microservices
  scaling: { min: 2, max: 10, metric: cpu }
  observability:
    traces: true
    metrics: true
    slo: { latency_p99_ms: 200, availability: 99.9 }
  security:
    tls: mtls
    secrets: [db-url, kms-key]
  data:
    store: postgres
    migrations: auto
```

```python
# Data mesh: each domain publishes a data product with a contract
@data_product(
    domain="accounts",
    contract=AccountBalanceSchema,           # typed, versioned
    owner="accounts-team",
    slo={"freshness_min": 1},
)
def publish_balances():
    for account in account_repo.all():
        yield AccountBalance(account.id, account.balance)
```

The same "no overdraft" concern, at the platform level:

- **Platform** — SLO on `balance_never_negative` across all accounts; alert if any breach
- **Data mesh** — `AccountBalance` data product has a contract that includes `balance ≥ 0`
- **MLOps** — a fraud model monitors transfers; detects overdrafts that slipped through
- **GitOps** — the platform config that enforces the invariant is in git; drift triggers reconciliation

---

# Level 7 — Ecosystem Patterns (Combinations of Platforms)

*An ecosystem is a named combination of platforms with **shared protocols**, **shared identity**, and **shared rules**.*

### Expressions

- All Level 6 platforms: Container platform, Serverless platform, VM platform, PaaS, Edge platform, Data mesh, Lakehouse, Data warehouse, Operational database platform, Streaming platform, MLOps, Feature store, Vector database, Model serving, RAG platform, Agent platform, IDP, GitOps, CI/CD platform, Control plane, Data plane, Observability plane, Security plane, Hybrid/multi-cloud

### Combinations — by ecosystem family

- **Governance family** (who sets the rules)
  - **Federated ecosystem** = platforms + shared identity + federated auth + cross-platform contracts
    - Banks exchange transfers
    - Each bank is a platform
    - **Federation coordinator** — mediates between platforms
    - **Federated identity** — identity from one bank is recognised by another
  - **Consortium ecosystem** = platforms + shared ledger + governance + consensus
    - Multiple parties share a ledger
    - **Ripple**, **Hyperledger**, **JPM Coin**
    - **Shared ledger** — single source of truth
    - **Consensus protocol** — who commits what
  - **Closed ecosystem** = platforms + private protocols + gatekeeping
    - **Apple Pay**, **WeChat Pay**, **Alipay**
    - **Gatekeeper** — one party controls access
  - **Open ecosystem** = platforms + public APIs + developer portal + marketplace
    - Third parties build on the platform's APIs
    - **Developer portal** — docs + API keys + sandbox
    - **Marketplace** — third-party integrations
- **Regulation family** (who enforces the rules)
  - **Regulatory ecosystem** = platforms + compliance + audit + reporting + data residency
    - **PSD2**, **GDPR**, **MiCA**
    - The ecosystem has legal obligations
    - **Compliance gate** — must pass before action
    - **Audit log** — immutable record
    - **Reporting pipeline** — periodic filing
    - **Data residency** — must stay in region
  - **Self-regulated ecosystem** = platforms + industry standards + peer enforcement
    - **SWIFT** for interbank messaging
    - **Visa / Mastercard** for card networks
- **Interoperability family** (how platforms exchange)
  - **Interoperability ecosystem** = platforms + standards + bridges + translation
    - **ISO 20022** — financial messaging standard
    - **SEPA** — EU payments standard
    - **Bridges** — translate between standards
  - **Standardization ecosystem** = platforms + shared spec + certification
    - **W3C**, **IETF**, **OASIS**
    - **Certification** — who is compliant
- **Value-exchange family** (how value moves)
  - **Settlement ecosystem** = platforms + settlement + netting + reconciliation
    - **RTGS**, **Fedwire**, **CHAPS**
    - **Netting** — offset obligations before settlement
    - **Reconciliation** — verify balances match
  - **Clearing ecosystem** = platforms + clearing + risk + margin
    - **DTCC**, **LCH**
    - **Clearing house** — intermediary that guarantees trades
    - **Margin** — collateral against risk

### Abstractions — by family

- **Governance**
  - Federated ecosystem
  - Consortium ecosystem
  - Closed ecosystem
  - Open ecosystem
- **Regulation**
  - Regulatory ecosystem
  - Self-regulated ecosystem
- **Interoperability**
  - Interoperability ecosystem
  - Standardization ecosystem
- **Value exchange**
  - Settlement ecosystem
  - Clearing ecosystem

```text
Federated ecosystem for cross-bank transfers:

  BankA.platform  ──────  FedCoordinator  ──────  BankB.platform
        │                       │                       │
        │   MoneyTransferred    │   MoneyTransferred    │
        └──────────────────────►│◄──────────────────────┘
                                │
                          Audit log (shared)
                          Settlement (consortium)
                          Regulatory report (filed)
```

The same "no overdraft" concern, at the ecosystem level:

- **Federated** — each bank enforces its own invariant; federation settlement ensures net balances reconcile
- **Regulatory** — the invariant is a legal requirement; the ecosystem reports any breach
- **Consortium** — the shared ledger's consensus rules reject entries that violate the invariant
- **Interoperability** — the standard mandates the invariant; certification verifies it
- **Settlement** — netting occurs only if both sides' invariants held

---

# Orthogonal Aspects — Nested

*These are not levels. They are concerns **every** level answers in its own way. Each is a nested view of the same ladder.*

## Contract Design

- **Syntactic contracts** (what the surface looks like)
  - **Type-level**
    - Nominal — "it says it's an Account"
    - Structural — "it has these fields"
    - Generic — `transfer<M: Money>(...)`
  - **Schema-level**
    - JSON Schema — payload shape
    - Protobuf — wire format
    - OpenAPI — HTTP shape
- **Semantic contracts** (what it means)
  - **Refinement** — `PositiveMoney`
  - **Dependent** — depends on a runtime value
  - **Linear / affine** — use-once
  - **Session** — conversation shape
  - **Effect** — what effects are permitted
- **Behavioural contracts** (what it promises)
  - **CQS** — command OR query
  - **Command handler** — one command, one handler
  - **Query handler** — one query, one handler
  - **Event handler** — reacts to a fact
  - **Idempotency** — safe to retry
  - **Exactly-once** — happens once
- **Runtime contracts** (what is checked)
  - **Precondition** — entry check
  - **Postcondition** — exit check
  - **Invariant** — always true
  - **Assertion** — checked at a point
  - **DbC** — pre + post + inv
- **Formal contracts** (what is proven)
  - **TLA+** — temporal property
  - **Refinement relation** — one system refines another
  - **Model** — abstract behavioural model
  - **Proof** — machine-checked
- **Operational contracts** (what is promised to users)
  - **SLI / SLO** — "99.9% under 200ms"
  - **Rate limit** — "10k req/min"
  - **Versioning** — "backwards-compatible until v3"
  - **Deprecation window** — "12 months notice"

## Control Structure

- **Guards**
  - **Entry guard** — before the operation
  - **Transition guard** — during a change
  - **Exit guard** — after the operation
  - **Pattern guard** — `match x when c:`
- **Branching**
  - **If/else cascade**
  - **Pattern match**
  - **Case analysis on ADT**
  - **Decision table** — conditions × outcomes as data
  - **Rule engine** — rules as data
- **Iteration**
  - **Explicit loop**
  - **Fold / reduce**
  - **Recursion** — structural descent
  - **Stream** — one element at a time
  - **Batch** — all at once
- **State**
  - **State machine** — explicit states + transitions
  - **Workflow** — sequence of states
  - **Saga** — long-running with compensation
  - **Process manager** — coordinates other aggregates
  - **Event-sourced state** — state = fold(events)
- **Composition of steps**
  - **Pipeline** — `step1 | step2 | step3`
  - **Middleware** — `request → auth → validate → handle → respond`
  - **Interceptor** — before/after
  - **Decorator** — wrap a function
  - **Aspect** — cross-cutting concern
  - **Chain of responsibility** — try each until one accepts
- **Interruption**
  - **Exception** — unwind
  - **Early return**
  - **Cancellation token**
  - **Timeout**
  - **Circuit breaker trip**
  - **Panic / abort**
- **Concurrency control**
  - **Sequential**
  - **Parallel** — fork / join
  - **Race** — first wins
  - **Any / all**
  - **Barrier**
  - **Backoff / jitter**

## Programming Paradigm

- **Imperative**
  - **Procedural** — functions and data
  - **Structured** — control flow with blocks
  - **Object-oriented**
    - Class-based — classes + instances + inheritance
    - Prototype-based — objects delegating to objects
    - Trait-based — Rust-style composition
    - Mixin-based — reusable behaviour fragments
  - **Event-driven imperative** — event loop + handlers
- **Declarative**
  - **Functional**
    - Pure — referentially transparent
    - Impure (with IO) — effects at the edges
    - Total — every function terminates
    - Reactive — time-varying values (FRP)
  - **Logic** — facts and rules (Prolog)
  - **Constraint** — find values satisfying constraints (SAT/SMT)
  - **Rule-based** — rules as data (Drools, Rete)
  - **Dataflow** — graph of nodes exchanging values
  - **DSL** — domain-specific syntax
  - **Configuration** — declarative settings
  - **Template-driven** — templates producing output
- **Reactive**
  - **FRP** — behaviours and events
  - **ReactiveX** — composable async streams
  - **Actor** — isolated processes with mailboxes
  - **CSP** — communicating sequential processes
  - **Stream processing** — continuous queries over streams
- **Mixed**
  - **Functional core, imperative shell**
  - **OO model, functional services**
  - **Declarative config, imperative orchestration**
  - **Functional event-sourced core, OO adapters**

## Integration Style

- **In-process**
  - Function call
  - Method call
  - Shared memory
- **Remote procedural**
  - **RPC** — Remote Procedure Call
  - **gRPC** — typed, streaming-capable
  - **JSON-RPC**
  - **SOAP**
- **HTTP**
  - **REST** — resources, verbs, status codes
  - **HTTP RPC** — endpoints as actions
  - **HATEOAS** — hypermedia-driven
- **Query languages**
  - **GraphQL** — client-specified queries
  - **OData**
- **Messaging**
  - **Point-to-point** — one consumer
    - Message queue
    - SQS
  - **Publish / subscribe** — fan-out
    - Event bus
    - SNS
    - NATS
  - **Distributed log**
    - Kafka
    - Kinesis
    - Pulsar
  - **Broker** — RabbitMQ
- **Shared state**
  - Shared database (anti-pattern)
  - Shared cache
  - Shared filesystem
- **Batch**
  - File transfer
  - Periodic jobs
  - ETL
- **Webhook / callback**
  - Push notification
  - Callback URL
- **Service discovery**
  - DNS
  - Consul
  - etcd
  - Kubernetes Services

## Persistence Style

- **State-oriented** (state is the truth)
  - **CRUD** — create / read / update / delete
  - **Relational** — tables, rows, foreign keys, ACID
  - **Document** — whole-document read/write
  - **Key-value** — simple lookup by key
  - **Graph** — nodes and edges
  - **Time-series** — points indexed by time
  - **Ledger** — double-entry accounting
- **Event-oriented** (events are the truth)
  - **Event sourcing** — append events, fold to state
  - **Append-only log** — all writes are appends
  - **Snapshot + log** — periodic snapshot, replay log
  - **CQRS + ES** — events + projections
- **Read-side** (derived views)
  - **Projection** — recompute from events
  - **Materialised view** — precomputed query result
  - **Cache** — fast, approximate
  - **Search index** — inverted index
- **Schema evolution**
  - Backwards-compatible additions
  - Expand / contract migration
  - Versioned events
  - Deprecation window

## Failure Style

- **Modelling failure**
  - **Exception** — throw on error, catch at boundary
    - Checked — compiler enforced
    - Unchecked — runtime only
    - Stack unwinding
  - **Result type** — `Result<T, E>`, `Either<L, R>`
  - **Option / Maybe** — value or absence
  - **Error code** — return an integer
  - **Sentinel** — return null on failure
  - **Panic / abort** — crash the process
  - **Failure as data** — error as first-class value
- **Resilience**
  - **Retry** — try again
    - With backoff
    - With jitter
    - With idempotency key
  - **Circuit breaker** — fail fast when downstream is bad
  - **Bulkhead** — isolate failure domains
  - **Timeout** — give up after a while
  - **Fallback** — degrade gracefully
  - **Hedged request** — race two attempts
  - **Idempotency key** — safe to retry
- **Recovery**
  - **Compensation** — undo on failure (saga)
  - **Dead-letter queue** — park failed messages
  - **Poison message** — skip or quarantine
  - **Outbox** — exactly-once delivery
  - **Inbox** — exactly-once consumption
  - **Replay** — re-run from a point

## Concurrency Style

- **Thread-based**
  - **Thread pool** — pool of OS threads
  - **Lock-based** — mutexes, condition variables
  - **Read-write lock**
  - **Semaphore**
  - **STM** — software transactional memory
- **Task-based**
  - **Async / await** — cooperative multitasking
  - **Future / Promise** — a value to be filled later
  - **Coroutine** — user-space pause / resume
  - **Generator** — yield values
  - **Structured concurrency** — scoped lifetime
- **Actor-based**
  - **Actor** — isolated process with mailbox
  - **Supervision** — parent restarts children
  - **Mailbox** — message queue per actor
  - **Location transparency** — local or remote
- **Channel-based**
  - **CSP** — communicating sequential processes
  - **Channel** — typed queue between goroutines
  - **Select** — wait on multiple channels
- **Data-parallel**
  - **Map / reduce**
  - **Parallel collections**
  - **Vectorised operations**
- **Task-parallel**
  - **Fork / join**
  - **Work stealing**
  - **Parallel pipelines**

## Testing Style

- **Level of scope**
  - **Unit** — one unit in isolation
  - **Integration** — units together with adapters
  - **End-to-end** — the whole system
  - **Contract** — provider and consumer agree
  - **System** — the deployed system
- **Kind of check**
  - **Example-based** — specific inputs → outputs
  - **Property-based** — for all inputs, this holds
  - **Model-based** — a model generates test cases
  - **Fuzzing** — random inputs, look for crashes
  - **Snapshot** — output matches recorded
  - **Mutation** — inject bugs, check tests catch them
  - **Formal** — proof of correctness
  - **Specification** — test against a spec
- **Production checks**
  - **Chaos engineering** — inject failures in production
  - **Shadow testing** — mirror production traffic
  - **Canary analysis** — gradual rollout with metrics
  - **Synthetic monitoring** — probe from outside

## Operational Style

- **Observability**
  - **Logs** — discrete events
  - **Metrics** — numeric time series
  - **Traces** — causal chains across services
  - **Events** — domain-level facts
  - **Profiles** — performance hot spots
- **Reliability**
  - **SLI / SLO / SLA**
  - **Error budget**
  - **Incident response**
  - **Runbooks**
  - **Postmortems**
  - **Chaos engineering**
- **Deployment**
  - **Monolith deploy**
  - **Blue / green**
  - **Canary**
  - **Rolling**
  - **Shadow**
  - **Feature flag**
  - **A / B test**
- **Evolution**
  - **Backwards-compatible API**
  - **Schema evolution**
  - **Data migration**
  - **Expand / contract**
  - **Deprecation window**
- **Supply chain**
  - **SBOM**
  - **Signed builds**
  - **Reproducible build**
  - **Provenance**
  - **Vulnerability scanning**

---

# The Same Concern, Realised at Every Level

Take the invariant **"the account must never go negative"** — one concern, expressed at every level.

| Level | Realisation |
|---|---|
| 0 | Concern: **constraint** ("balance ≥ 0") |
| 1 | Pairing: **constraint + enforcement** ("balance ≥ 0, checked on every debit") |
| 2 | Primitive: **invariant** (inside the aggregate); **guard clause** (inside `debit`); **refinement type** (`NonNegativeBalance`) |
| 3 | Pattern: **aggregate enforces invariant**; **saga compensates** if a cross-aggregate transfer fails mid-way |
| 4 | Architecture: **hexagonal** keeps the invariant in the core so adapters cannot bypass it; **event sourcing** rejects invalid events before append |
| 5 | System: **microservices** — AccountService enforces; **event-driven** — invalid events rejected at the account aggregate; **cell-based** — per-cell enforcement |
| 6 | Platform: **SLO on `balance_never_negative`**; **alert** if any breach; **data mesh contract** for the balance data product includes the invariant |
| 7 | Ecosystem: **regulatory** — the invariant is a legal requirement, reported on breach; **consortium ledger** — consensus rules reject invalid entries; **federation settlement** — only if both sides' invariants held |

The same mechanism, but **named differently at each level** — `constraint`, `invariant`, `guard`, `aggregate`, `core`, `service`, `SLO`, `compliance`. The **ladder loops**: what was an abstraction at level 6 (SLO) is a concern at level 7 (regulatory requirement).

---

# One Fine Application

Pick one choice at each level. The result is a single design.

- **Level 2** (primitives)
  - Data: Aggregate + Value Object + Refinement type + Enum
  - Behaviour: Invariant + Contract + Guard clause + State machine + Result pipeline
  - Messaging: Domain event + Command + Query + Message envelope
- **Level 3** (patterns)
  - Persistence: Repository + Aggregate + Unit of Work + Outbox
  - Orchestration: Use case + Saga + Process manager
  - Control flow: Middleware + Pipeline + Policy
  - Messaging: Domain event publisher + Event handler + Command handler + Query handler
- **Level 4** (architectures)
  - Structure: Hexagonal
  - Data flow: CQRS + event sourcing
  - Coordination: Broker
  - Boundary: Anti-corruption layer
- **Level 5** (systems)
  - Deployment: Microservices
  - Integration: Event-driven
  - Isolation: Cell-based (per region)
- **Level 6** (platforms)
  - Compute: Kubernetes + Envoy
  - Data: Lakehouse + streaming
  - Developer: GitOps + CI/CD
  - Cross-cutting: OpenTelemetry + SPIRE + Vault
- **Level 7** (ecosystems)
  - Governance: Federated
  - Regulation: Regulatory (PSD2 + GDPR)
  - Value exchange: Consortium settlement

```python
# Level 2: primitives
@dataclass(frozen=True)
class Money: ...                                    # value object

class Account:                                      # entity, aggregate root
    id: AccountId
    balance: Money
    status: AccountStatus

    def debit(self, amount: Money) -> Result[None, Error]:
        if amount.amount > self.balance.amount:     # guard clause
            return Err(InsufficientFunds(self.id, amount))
        self.balance = Money(self.balance.amount - amount.amount, ...)
        return Ok(None)

# Level 3: patterns
class TransferUseCase:                              # use case
    def __init__(self, repo, outbox, uow): ...
    def execute(self, cmd): ...

class TransferSaga:                                 # saga
    def on(self, cmd): ...

class Outbox:                                       # outbox
    def add(self, event): ...

# Level 4: architecture
class AccountRepository(Protocol):                  # port
    def get(self, id): ...
    def save(self, a): ...

class PostgresAccountRepo:                          # adapter
    def get(self, id): ...

class EventStore:                                   # event sourcing
    def append(self, events): ...
    def fold(self, id): ...

# Level 5: system
#   AccountService (hexagonal, CQRS + event sourcing)
#   TransferService (hexagonal, saga)
#   Shared: event bus, outbox relay

# Level 6: platform
#   Kubernetes + Envoy + OpenTelemetry + SPIRE + Vault
#   SLO: 99.9% under 200ms

# Level 7: ecosystem
#   Federated coordinator for cross-bank transfers
#   Shared ledger with consortium consensus
#   Regulatory reporting (PSD2, GDPR)
```

---

# Design Principles

These hold across levels. A violation at one level shows up as a violation at another.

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

---

# Conclusion

The syntax traversal answered: *what forms exist?*
The design traversal answers: *what concepts exist, and how do they compose?*

At every level, the same cycle runs — **combine, name, reuse** — and the names produced at one level become the concepts of the next. The design space is huge; patterns name only the common combinations, but the structure is learnable:

- **Expressions** at level N are the **abstractions** of level N−1
- **Combinations** at level N are the **pairings and compositions** of those expressions
- **Abstractions** at level N are the **named patterns** that will be expressions at level N+1

A fine application is not one clever choice. It is a **coherent stack of choices across every level** — aggregate, use case, hexagonal, event sourcing, microservices, platform, ecosystem — with invariants preserved, boundaries respected, and dependencies pointing the right way.

Read code by descending: what is the aggregate? the use case? the architecture? the system? the platform? Reading this way tells you *what kind of system you are looking at*.

Write code by ascending: choose a domain model, then a use case, then an architecture, then a system, then a platform — each choice constrained by the ones below and constraining the ones above.

The ladder is a cycle here too: **the architecture you choose becomes the domain model the next system sees.** Microservices were a design choice; today they are a domain assumption. Kubernetes was an abstraction; today it is the environment. Every layer above becomes the ground for the next layer below.

---

*Report length: 8 design levels, ~150 named concepts, ~40 named patterns, 9 orthogonal aspects, one running problem threaded through every level. Every list is nested so alternatives are siblings and refinements are children.*
