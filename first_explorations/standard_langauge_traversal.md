# The Ladder of Code — Nested Edition

*Expressions, combinations, abstractions: an exhaustive **nested** taxonomy. Categories nest arbitrarily; siblings are alternatives; children refine the parent. The nesting applies to all three lists — expressions group by kind, combinations group by shape, abstractions group by what they hide.*

---

## How to Read This

Each layer has three nested taxonomies. Two rules:

1. **A bullet's children are its sub-kinds.** `Numeric → Integral → Hexadecimal` means "a hexadecimal literal is an integral numeric literal." The nesting depth is not fixed — go as deep as the domain has structure.
2. **The same shape of nesting applies to combinations.** "Arithmetic" contains "addition, subtraction, …"; "Higher-order call" contains "function-as-argument, function-as-return, currying, …". Combinations are *patterns*; nesting them groups patterns by shape, which is exactly how a reader recognises them when they see them in code.

The ladder loops: the *Abstractions* of layer N are the *Expressions* of layer N+1.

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

# Layer 0 — Primitive Expressions (Atoms)

*The layer with no combinations. Everything here is treated as indivisible.*

### Expressions

- **Numeric**
  - **Integral**
    - Decimal — `42`, `-7`
    - Hexadecimal — `0xFF`
    - Octal — `0o17`
    - Binary — `0b1010`
    - Big-integer — `12345678901234567890n`
    - With digit separators — `1_000_000`
    - With suffix — `42u`, `42L`
  - **Non-integral**
    - Float — `3.14`
    - Scientific — `1e10`, `3.14e-2`
    - Float suffix — `3.14f`
    - Decimal — `Decimal("0.1")`
    - Rational — `1/3r`
    - Complex — `3+4i`
- **Boolean** — `true`, `false`
- **Empty / absent**
  - Null / nil / none / undefined
  - Unit — `()`
- **Text**
  - **Character** — `'a'`
  - **String**
    - Plain — `"hello"`
    - Raw — `r"\n"`
    - Multi-line / here-doc
    - Interpolated — `f"{x}"`
    - Byte-string — `b"abc"`
    - Escape sequences inside — `\n`, `\t`, `\u{1F600}`
    - Encoding-prefixed — `u"…"`, `B"…"`
- **Collection literal** (empty or seeded)
  - Empty — `()`, `[]`, `{}`, `{:}`
  - **Seeded**
    - Tuple — `(1, 2)`
    - List — `[1, 2, 3]`
    - Set — `{1, 2, 3}`
    - Map — `{"a": 1}`
    - Array — `[|1; 2; 3|]`
    - Deque / queue
    - Byte array — `bytearray([1,2,3])`
- **Temporal**
  - Date — `2024-01-01`
  - Time — `12:30:00`
  - Timestamp
  - Duration — `5ms`
  - Interval
- **Network / identity**
  - URL
  - IP address — `127.0.0.1`
  - MAC — `aa:bb:cc:dd:ee:ff`
  - UUID
  - Email
- **Structured literal**
  - Colour — `#ff00aa`
  - Regex — `/ab+c/`
  - Path
  - Version — `v1.2.3`
  - Semver range — `>=1.0,<2.0`
  - MIME type
  - Content-type
- **Identifier**
  - Simple — `x`
  - Qualified — `std::io::println`
  - Underscore / wildcard — `_`
  - Special — `self`, `this`, `super`, `parent`
  - Prefixed — `$x`, `@x`, `#x`
  - Enum variant — `Color::Red`
  - Unit variant — `None`
  - Global — `@name`
  - Annotation symbol
  - **Comment** — `// …`
  - **Directive** — `#pragma once`, `#!/usr/bin/env`
- **Type literal**
  - Concrete — `Int`, `String`
  - Generic — `List<Int>`
  - Type variable — `T`
  - Existential / any
  - Void / never — `Never`, `!`
- **Reference expression**
  - Reference — `&x`
  - Dereference — `*x`
- **Placeholder** — `?`
- **Delimiter** — `(`, `)`, `[`, `]`, `{`, `}`
- **Keyword token** — `if`, `for`, `return`
- **Reserved word**
- **EOF marker**
- **Whitespace token**

### Combinations

*None.* Juxtaposition and ordering only — the parser consumes these as a flat stream.

### Abstractions

*None formally named.* Constant-folding is an implicit one but has no surface syntax.

```python
42
"hello"
true
x
0xFF
3.14e-2
[1, 2, 3]
2024-01-01
r"\n"
```

---

# Layer 1 — Primitive Combinations

*Operators and built-in applications. Trees exist, but nothing can name them.*

### Expressions

- Literals (L0)
- Variables (L0)
- Built-in names — `print`, `len`, `min`, `max`
- Built-in types — `int`, `str`, `bool`

### Combinations

- **Arithmetic**
  - **Binary** — `+`, `-`, `*`, `/`, `%`, `**`, `//`
  - **Unary** — `-x`, `+x`
- **Comparison**
  - **Equality** — `==`, `!=`, `===`, `!==`
  - **Ordering** — `<`, `>`, `<=`, `>=`
  - **Three-way** — `<=>`
  - **Identity** — `is`, `is not`
  - **Membership** — `in`, `not in`
  - **Type check** — `typeof`, `instanceof`, `is`
  - **Chained** — `0 < x < 10`
- **Logical**
  - **Boolean ops** — `&&`, `||`, `!`
  - **Word forms** — `and`, `or`, `not`
  - **Exclusive** — XOR, NAND, NOR
  - **Short-circuit** — `a && b`, `a || b`
- **Bitwise**
  - `&`, `|`, `^`, `~`
  - Shifts — `<<`, `>>`, `>>>`
  - Rotation
- **String**
  - **Concatenation** — `+`, `..`
  - **Repetition** — `"ab" * 3`
  - **Formatting** — `"{}".format(x)`, `%s`
  - **Interpolation call** — `f"{x}"`
  - **Indexing** — `s[0]`
  - **Slicing** — `s[1:3]`
  - **Length** — `len(s)`
  - **Methods** — `split`, `join`, `trim`, `upper`, `lower`, `replace`, `find`
  - **Parsing** — `int("42")`, `float("3.14")`
  - **Encoding** — `json.dumps`, `base64.b64encode`
  - **Decoding** — `json.loads`, `base64.b64decode`
  - **Hashing** — `hash(x)`, `sha256(x)`
- **Collection**
  - **Indexing** — `a[0]`, `a[-1]`
  - **Slicing** — `a[::2]`, `a[1:5]`
  - **Concatenation** — `[1] + [2]`
  - **Repetition** — `[0] * 10`
  - **Length** — `len(a)`
  - **Field access** — `o.f`, `o["f"]`, `o?.f`
  - **Map access** — `m[k]`, `m.get(k, default)`
  - **Spread / rest** — `...xs`, `*args`
  - **Pair construction** — `a, b`
- **Assignment**
  - **Simple** — `x = 5`
  - **Compound** — `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `&=`, `|=`, `^=`, `<<=`, `>>=`
  - **Logical** — `&&=`, `||=`, `??=`
  - **Increment / decrement** — `++x`, `x--`
- **Conditional (expression form)**
  - Ternary — `a ? b : c`
  - Null coalescing — `a ?? b`
  - Elvis — `a ?: b`
- **Type coercion**
  - Cast — `(int) x`, `x as int`, `int(x)`
  - Promotion / coercion
  - Assertion
  - Autoboxing
- **Call**
  - Built-in call — `print("hi")`
  - Built-in method call — `"abc".upper()`
  - Constructor — `new Foo()`
  - Comma operator — `(a, b)`
- **Range construction** — `1..10`, `1..=10`, `range(a, b, step)`
- **Environment / side-effect primitives**
  - Random draw
  - Time now — `time.time()`
  - Env lookup — `os.environ["X"]`
  - System call — `os.open(...)`
  - Exit — `sys.exit(n)`

### Abstractions

*None formally named.*

```python
1 + 2
x < y
print("hi")
"abc".upper()
m.get(k, default)
0 < x < 10
[0] * 10
```

---

# Layer 2 — First-Order Abstractions

*The five backbone abstractions: bind, call, branch, sequence, IO.*

### Expressions

- Built-in applications (L1)
- Constants
- Parameters

### Combinations

- **Nesting**
  - Parenthesisation — `(a + b) * c`
  - Nested calls — `f(g(h(x)))`
  - Calls with computed arguments — `f(1 + 2)`
  - Type-annotated expressions
- **Arguments**
  - **Positional** — `f(1, 2, 3)`
  - **Keyword** — `f(b=2)`
  - **Default** — `f(a=1)`
  - **Spread** — `f(*xs)`
  - **Rest** — `f(*args)`
  - **Multiple** — `f(1, 2, 3)`
- **Results**
  - **Used** — `y = f(x)`
  - **Discarded** — `f(x)` as a statement
  - **Returned onward** — `return f(x)`

### Abstractions

- **Binding**
  - `let`
  - `var`
  - `const`
  - Immutable / mutable bindings
  - Typed binding — `let x: Int = 5`
  - Destructuring — `let (a, b) = p`
  - Shadowing
- **Function definition**
  - **Name & body** — `def f(a, b): …`
  - **Parameter forms**
    - Positional
    - Keyword-only
    - Positional-only
    - Default
    - Optional
    - Rest — `*args`
    - Destructured — `def f((a, b)): …`
    - Typed — `def f(a: Int): …`
  - **Return forms**
    - Single — `return x`
    - Multiple — `return x, y`
    - Implicit / void
    - Early return
    - Type-annotated return
  - **Entry-point conventions** — `main`, `def __init__`
  - **Passing semantics**
    - Pass-by-value
    - Pass-by-reference
    - Pass-by-sharing
- **Control**
  - **Branch**
    - `if`
    - `else`
    - `elif` / `else if`
    - Guard clause
    - `switch` / `case` / `default`
    - Fallthrough
    - `match` / `arm`
    - Match with binding
    - Match with guard
    - Pattern binding
  - **Sequence**
    - `do` / `begin`
    - Block expression — `{ a; b }`
    - Semicolon sequencing
- **Scope**
  - Block scope
  - Function scope
  - Global scope
  - Lexical vs dynamic
- **IO**
  - `print`, `println`
  - `printf` / formatted output
  - `read` / input
  - **Files** — open, close, read, write
  - `assert`
  - `throw` / `raise`
  - `exit`
  - Error-value construction
- **First-class function**
  - Function name as value
  - Assign function to a name
  - Return function as value (basic — see L4)

```python
def add(a, b):
    return a + b

if x < y:
    print("less")
else:
    print("not less")

let total = a + b + c
```

---

# Layer 3 — First-Order Combinations

*Composition, nesting, recursion, loops, blocks, local helpers.*

### Expressions

- User functions (L2)
- Conditionals (L2)
- Lets (L2)
- Sequences (L2)

### Combinations

- **Composition**
  - Function composition — `f(g(x))`
  - Chained calls — `a.b().c().d()`
  - Application operator — `a | b | c` (Unix), `$`, `&`, `∘`
  - Pipeline — `f |> g |> h`
- **Nesting**
  - `if` inside `if`
  - `if` inside `else`
  - `let` inside `if`
  - `let` inside `let`
  - `let` inside a function body
  - `match` inside a match arm
  - Ternary chains — `a ? b : c ? d : e`
- **Recursion**
  - Direct — `f(n) = f(n-1) + …`
  - Mutual — `f ↔ g`
  - Tail — `f(n, acc)`
  - Accumulator recursion
  - Trampolined
  - Guarded
  - Structural
- **Iteration**
  - `while` — `while c: body`
  - `do … while`
  - `for` over range
  - `for` over list
  - `for` over map
  - `for` over characters
  - Enumerated — `for i, x in enumerate(xs)`
  - Zipped — `for a, b in zip(xs, ys)`
  - Infinite — `while true: …`
  - `loop` with `break`
  - `loop` with `continue`
  - `loop` with label
  - Nested `loop`
  - `loop` with early return
- **Lambda**
  - Lambda — `(x) => x + 1`
  - IIFE
  - Local named helper — `let helper = x => …`
  - Local function inside a function
  - Nested function definitions
  - Lambda with default argument
  - Lambda inside lambda
  - Lambda capturing outer scope
- **Loops-as-functions** (the "abstraction-in-progress" forms)
  - `while_(cond, body)`
  - `for_(xs, body)`
  - `if_(cond, then, else)`
  - `repeat(n, body)`
  - `until(cond, body)`
  - `retry(fn, n)`
- **Guard / early-return patterns**
  - Guard clause — `if !c: return`
  - Early return — `if c: return x; …`
- **Sequence-in-expression**
  - Sequence inside an expression
  - Sequence inside a lambda
  - Block argument

### Abstractions

- **`while`** — built from `if` + recursion
- **`for`** — iteration over a collection
- **Block** — a named group of statements
- **Local helper** — a function local to another
- **Lambda** — an unnamed function
- **Guard clause** — a named form of early return
- **Early-return** — a named form of control flow
- **Tail-call pattern** — a named form of recursion
- **Sequence** — a named form of ordering

```python
def fact(n):
    if n <= 1:
        return 1
    return n * fact(n - 1)

def while_(cond, body):
    if cond():
        body()
        while_(cond, body)

for x in xs:
    if x > 0:
        print(x)
```

---

# Layer 4 — Second-Order Abstractions

*Higher-order functions, closures, error handling, iterators, data structures.*

### Expressions

- Functions (L3)
- Conditionals (L3)
- Recursion (L3)
- Loops (L3)

### Combinations

- **Higher-order call**
  - Function as argument — `f(g)`
  - Function as return value — `def f(): return lambda: …`
  - Currying — `f(1)(2)(3)`
  - Partial application — `f(1, ?)`
  - Function composition chain — `compose(f, g, h)`
  - Pipeline construction
- **Closures**
  - Capturing outer scope — `def f(x): return lambda: x`
  - Capturing loop variable
  - Closure as value
  - Closure as callback
- **Combinators**
  - `compose`, `pipe`
  - `curry`, `flip`
  - `const`, `identity`, `always`, `noop`
  - `memoize`
- **Collection operations**
  - **Transform** — `map`, `flatMap`
  - **Filter** — `filter`, `takeWhile`, `dropWhile`, `take`, `drop`
  - **Reduce** — `reduce`, `foldl`, `foldr`
  - **Structure** — `zip`, `unzip`, `head`, `tail`, `init`, `last`, `first`, `last`
  - **Query** — `any`, `all`, `find`, `findIndex`, `count`
  - **Group** — `groupBy`, `partition`, `sortBy`, `sort` with comparator
  - **Simplify** — `reverse`, `unique`, `flatten`, `chunk`, `interleave`, `slice`, `concat`, `append`, `prepend`
- **Comprehensions**
  - List comprehension — `[f(x) for x in xs if p(x)]`
  - Set comprehension
  - Dict comprehension
  - Generator expression
- **Iteration**
  - Iterator protocol — `next()`, `StopIteration`
  - Iterable protocol
  - Lazy evaluation
  - Stream of values
  - Manual `next()`
  - `for` over iterator
  - `while` over iterator
  - `enumerate` / `range` objects
- **Error handling**
  - `try` / `catch` / `throw`
  - `finally`
  - `?` propagation
  - Error type construction
  - **Error values**
    - `Result`
    - `Option` / `Maybe`
    - `Either`
  - Matching on `Result` / `Option` / `Either`
  - Default value on `None`
- **Destructuring**
  - Assignment — `a, b = pair`
  - In `let`
  - In parameters
  - In `for`
- **Wrappers**
  - `memoize`
  - `once`
  - `debounce`
  - `throttle`
  - `retry`
  - `timeout`
- **Callbacks & registration**
  - Callback registration / invocation
  - Event handler registration
  - Observer registration
  - Listener registration
  - Basic pub / sub
  - Decorator function — `def dec(fn): …`
  - Decorator application — `@dec`
  - Decorator stack — `@a @b @c`
- **Null safety**
  - Optional chaining chain — `a?.b?.c`
  - Null-safe access chain
- **Function-returning-function-returning-function**

### Abstractions

- **`map`** — apply to each
- **`filter`** — keep matching
- **`reduce`** — combine all
- **`compose`** / **`pipe`** — compose
- **Closure** — captured scope
- **`try` / `catch`** — error handling
- **`Result`** — "may fail"
- **`Option`** — "may be missing"
- **`Either`** — "one of two"
- **Iterator** — traversal
- **Generator** — lazy sequence
- **List comprehension** — filter + map
- **Callback** — "do this later"
- **Observer** — "notify me"
- **Decorator** — wrapping
- **Memoize** — "don't recompute"
- **`for` over iterable** — iteration
- **Pattern match** — conditional destructuring
- **Pair / tuple / triple** — grouping
- **List / dict / set** — collections

```python
def map(f, xs):
    if not xs:
        return []
    return [f(xs[0])] + map(f, xs[1:])

try:
    risky()
except ValueError as e:
    handle(e)

result = [f(x) for x in xs if p(x)]
memo = lambda f: (lambda cache: lambda x: cache.setdefault(x, f(x)))({})
```

---

# Layer 5 — Second-Order Combinations

*Pipelines, monads, async, protocols, classes, modules, concurrency.*

### Expressions

- HOFs (L4)
- Closures (L4)
- Data structures (L4)
- Error values (L4)

### Combinations

- **Pipelines**
  - `map`-`filter`-`reduce` chain
  - Method chaining — `xs.map(f).filter(p).reduce(g)`
  - Fluent interface
  - Builder chain — `Builder().setA(1).setB(2).build()`
  - Query-builder chain
- **Promise / async**
  - Promise chain — `.then().then().catch()`
  - `async` function
  - `await` expression
  - `await` of a gather
  - `async` for-loop
  - `async` generator
  - `Future` / `Promise` creation
  - `Future` composition
  - `async` iterator consumption
- **Monads / applicatives**
  - `bind` — `m >>= f`
  - `map` — `m <$> f`
  - `apply` — `mf <*> mx`
  - `do` notation block
  - For-comprehension block
  - `Result` chain
  - `Option` chain
  - `Either` chain
  - Monad transformer stack
- **Type-level**
  - Generic instantiation — `List<Int>`
  - Generic function — `def f<T>(x: T): T`
  - Generic constraint — `T: Comparable`
  - Type-class instance
  - Trait bound
  - Protocol conformance
  - Interface implementation
  - Abstract-class extension
- **Object-oriented**
  - Composition of objects — `A(b: B(c: C))`
  - Inheritance chain
  - Multiple inheritance
  - Mixin composition
  - Delegation
  - Encapsulation boundary
  - Visibility modifier — `private`, `public`, `protected`
  - Static member access
  - Class method call
  - Constructor call chain
  - Factory method call
  - Factory function call
  - Dependency injection — `f(dep)`
  - Service-locator lookup
  - Registry lookup
  - Plugin lookup
- **Concurrency**
  - Event-bus publish / subscribe
  - Message-queue send / receive
  - Channel send / receive
  - Coroutine launch / await
  - Fiber yield
  - Thread spawn / join
  - Lock acquire / release
  - Semaphore acquire
  - Atomic compare-and-swap
- **Reactive / streaming**
  - Observable subscription
  - Signal / slot connection
  - Pub / sub topic subscription
  - Stream transformation
  - Stream backpressure
- **Resilience**
  - Retry with exponential backoff
  - Circuit-breaker wrap
  - Bulkhead wrap
  - Timeout wrap
  - Idempotency-key wrap
- **Module system**
  - `module` declaration
  - `namespace` block
  - `package` declaration
  - `import` / `export`
  - Qualified import
  - Renamed import
  - Wildcard import
  - Cyclic import
  - Re-export
  - Module as namespace
  - Module as singleton
  - Module as closure
- **Optics**
  - Lens get / set / over
  - Optic composition

### Abstractions

- **Pipeline**
- **Fluent interface**
- **Builder**
- **Promise** / **Future**
- **`async` / `await`**
- **Monad** / **Functor** / **Applicative**
- **Protocol** / **Interface** / **Trait**
- **Generics**
- **Type class**
- **Class** / **Object**
- **Module** / **Package** / **Namespace**
- **Dependency injection**
- **Actor**
- **Channel**
- **Coroutine**
- **Observable** / **Reactive stream**
- **Circuit breaker** / **Bulkhead** / **Retry**
- **Memoize**
- **Lens** / **Optic**
- **Event** / **Message**
- **Registry**

```python
result = (pipeline(xs)
          .map(lambda x: x * 2)
          .filter(lambda x: x > 10)
          .reduce(lambda a, b: a + b, 0))

async def fetch_all(urls):
    return await asyncio.gather(*[fetch(u) for u in urls])

class Money:
    def __init__(self, cents): self.cents = cents
    def __add__(self, o): return Money(self.cents + o.cents)

safe_div = lambda a, b: Result.Ok(a / b) if b else Result.Err("divide by zero")
```

---

# Layer 6 — Third-Order Abstractions

*Frameworks, DSLs, macros, effect systems, type inference, libraries.*

### Expressions

- Classes (L5)
- Protocols (L5)
- Async (L5)
- Monads (L5)
- Generics (L5)

### Combinations

- **Object composition**
  - Dependency-injection graph
  - Mixin stack
  - Inheritance chain
  - Service-call chain
  - Reactive-stream graph
- **Framework callbacks**
  - Route registration — `@app.route(…)`
  - Lifecycle hook — `on_startup`
  - Middleware registration
- **DSL**
  - Query expression — `SELECT … WHERE …`
  - Query construction
  - Template rendering
  - Schema definition
- **Macro**
  - Invocation — `macro!(…)`
  - Expansion
  - Hygiene constraint
  - Generated code
- **Decorator / annotation**
  - Composition — `@a @b @c`
  - Annotation-driven processing
- **Reflection**
  - `getattr(o, name)`
  - `dir(o)`
- **Type inference**
  - Constraint
  - Query
  - Checking
- **Effects**
  - Effect declaration — `effect IO`
  - Effect handling — `handle … with …`
  - Capability acquisition / check
- **Contracts & invariants**
  - Contract declaration
  - Contract enforcement — `assert`
  - Property-based test — `@given`
  - Fuzzing campaign
  - Symbolic-execution path
  - Static-analysis query
  - Lint rule application
  - Formatter application
- **Dispatch**
  - Runtime type check
  - Dynamic dispatch — `getattr`
  - Virtual dispatch
  - Multiple dispatch
  - Type guard
- **Generic / template instantiation**
- **Recursion schemes**
  - Catamorphism
  - Anamorphism
  - Hylomorphism
- **ECS / FRP / lens composition**
  - ECS query — `query(Position, Velocity)`
  - FRP signal graph
  - Lens / optic composition

### Abstractions

- **Framework** / **Microframework**
- **DSL** (internal / external)
- **Macro** (syntactic / procedural)
- **Metaprogramming**
- **Code generation**
- **Reflection** / **Introspection**
- **Annotation processor**
- **Aspect**
- **Effect system** / **Algebraic effects**
- **Capability system**
- **Type inference** / **Type checker**
  - Hindley-Milner
  - Bidirectional
  - Gradual
  - Refinement
  - Linear / affine
  - Session types
- **Contract** / **Invariant**
- **Formal specification**
- **Property-based test**
- **Symbolic execution**
- **Static analysis** / **Linter** / **Formatter**
- **Virtual dispatch** / **Multiple dispatch**
- **Generic programming**
- **Template metaprogramming**
- **Trait** / **Concept**
- **ECS** / **FRP** / **Lens** / **Optic**
- **Recursion scheme**
- **Monad transformer**

```sql
SELECT name FROM users WHERE age > 18;
```

```python
@dataclass
class Point:
    x: int
    y: int

class User(Model):
    name = String()
    age  = Integer()

@app.route("/users/<id>")
def get_user(id): ...
```

```rust
fn read_file(path: &str) -> Result<String, io::Error> { ... }
```

```haskell
-- an effect system: IO is a type-level abstraction over "does IO"
f :: Int -> IO Int
f x = do
  putStrLn "hi"
  return (x + 1)
```

---

# Layer 7 — Third-Order Combinations

*Architectures, RPC, queues, orchestration, build systems, CI/CD, observability.*

### Expressions

- Frameworks (L6)
- DSLs (L6)
- Macros (L6)
- Packages (L6)

### Combinations

- **Application architectures**
  - MVC / MVVM / MVP wiring
  - CQRS split — command side + query side
  - Event-sourced wiring
  - Hexagonal — ports + adapters
  - Clean / Onion / Layered wiring
  - Microservice topology
  - Service-mesh topology
  - API-gateway topology
  - BFF composition
  - Federation composition
- **Distribution**
  - Sharding split
  - Partitioning split
  - Replication setup
  - Leader election
  - Distributed lock
  - Lease acquisition
  - Heartbeat emission
  - Gossip exchange
  - Failure detection
  - Consensus participation
- **Messaging**
  - Event-bus publish / subscribe
  - Command-bus dispatch
  - Query-bus dispatch
  - Queue producer / consumer
  - Kafka topic produce / consume
  - RabbitMQ exchange publish / queue consume
  - Pub/sub topic subscribe
- **RPC**
  - RPC call
  - gRPC call
  - REST call
  - GraphQL query
  - SOAP call
  - WebSocket message
- **Transactions**
  - Saga orchestration
  - Distributed transaction
  - Two-phase commit
  - Eventual consistency
  - Read-replica lag handling
- **Orchestration**
  - Kubernetes manifest / deployment / service / ingress
  - Docker image
  - Docker compose stack
  - Service discovery lookup
  - Load-balancer routing
  - CDN cache configuration
- **Build & release**
  - CI pipeline stage
  - CD pipeline stage
  - Build step / test step / publish step / release step
  - Feature-flag toggle
  - Canary rollout
  - Blue/green switch
  - A/B-test assignment
  - Monorepo / multi-repo build
  - Package-manager install
  - Dependency-graph resolution
  - Lockfile pin
  - Semver range
  - Changelog entry
  - Release tag
- **Observability**
  - Log emission
  - Metric emission
  - Trace span
  - Alert rule
  - Dashboard query
  - SLI / SLO definition
  - Runbook step
  - Incident declaration
- **Security**
  - Auth flow
  - Authz check
  - OAuth grant
  - OIDC token
  - JWT verification
  - RBAC role check
  - ABAC attribute check
  - ACL entry
  - Capability grant
  - Secret fetch
  - Key rotation
  - TLS handshake
  - Certificate renewal
  - Rate-limit enforcement
  - Circuit-breaker trip
  - Bulkhead isolation
  - Retry policy
- **Traffic control**
  - Sidecar injection
  - Ambassador routing
  - Adapter translation
  - Proxy forwarding
  - Gateway routing

### Abstractions

- **Application architecture**
  - MVC / MVVM / MVP
  - CQRS
  - Event sourcing
  - Hexagonal / Clean / Onion / Layered
  - Microservices / Service mesh
  - API gateway / BFF / Federation
- **Distribution**
  - Sharding / Partitioning / Replication
  - Leader election / Distributed locks / Leases
  - Heartbeats / Gossip / Failure detection
  - Consensus
- **Messaging**
  - Message queue / Kafka / RabbitMQ
  - Pub / sub / Event bus
  - Command bus / Query bus
  - Saga
  - Distributed transaction / Two-phase commit
  - Eventual consistency
  - CAP
- **RPC**
  - RPC / gRPC
  - REST / GraphQL / SOAP
  - WebSocket
- **Orchestration**
  - Kubernetes / Docker
  - Service discovery / Load balancing
  - API gateway / CDN
- **Build & release**
  - CI / CD
  - Build graph / Monorepo / Multi-repo
  - Package manager / Dependency graph / Lockfile
  - Semantic versioning / Changelog / Release process
  - Feature flag / Canary / Blue-green / A/B testing
- **Observability**
  - Logs / Metrics / Traces
  - Alerts / Dashboards
  - SLI / SLO
  - Runbooks / Incident response
- **Security**
  - Auth / Authz
  - OAuth / OIDC / JWT
  - RBAC / ABAC / ACL / Capabilities
  - Secrets / Key management
  - TLS / Certificate management
  - Rate limiting / Circuit breaking / Retries / Bulkheads
- **Traffic**
  - Sidecar / Ambassador / Adapter / Proxy / Gateway

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: api
          image: myapi:1.2
```

```python
@command
def transfer_money(src, dst, amount): ...

@query
def get_balance(account): ...

@app.route("/api/users/<id>")
def get_user(id): ...
```

```makefile
build/api: src/api/*.go
	go build -o build/api ./src/api
```

---

# Layer 8 — Fourth-Order Abstractions

*Platforms, runtimes, languages, ML frameworks, orchestration objects.*

### Expressions

- Architectures (L7)
- Distributed primitives (L7)
- Orchestration objects (L7)

### Combinations

- **Topologies**
  - Microservice topology
  - Event-driven flow
  - CI / CD pipeline graph
  - Cloud resource graph
  - Serverless function graph
  - Stream-processing topology
  - Batch-processing DAG
- **Compute graphs**
  - Query-engine plan
  - ML training graph
  - ML inference graph
  - Distributed-training topology
  - Model-serving graph
  - RAG pipeline
  - Agent graph
  - Experiment-tracking run
  - Feature-store pipeline
- **Data flows**
  - Data-lineage graph
  - Data-catalog entry
  - BI dashboard
  - Notebook execution graph
  - ETL job
  - ELT job
  - Stream job
  - Lakehouse query
  - Warehouse query
  - Presto query
  - DuckDB query
- **Runtime execution**
  - Container runtime execution
  - VM execution
  - Hypervisor schedule
  - Language-runtime execution
  - JIT compilation
  - AOT compilation
  - Interpretation
  - Transpilation
  - Bundling / minification / linking / loading
- **Verification runs**
  - Verification run
  - Proof check
  - Model-checking run
  - SAT-solving run
  - SMT-solving run
  - Constraint-solving run
  - Symbolic-algebra computation
- **Autodiff**
  - Gradient accumulation
  - Distributed training step
  - Checkpoint save / restore

### Abstractions

- **Cloud platform** — AWS, GCP, Azure
- **PaaS** — Heroku, Vercel
- **Serverless** — Lambda, Cloud Functions
- **Container platform**
- **Orchestration** — K8s, Nomad, ECS
- **IaaS** / **FaaS** / **DBaaS**
- **Managed services**
  - CDN as a service
  - Queues as a service
  - Object / block / file storage
  - Managed database / cache / search / ML
- **Language runtime**
  - JVM / CLR / Python interpreter / Ruby interpreter
  - Node.js / Deno / Bun
  - WASM
  - Browser engine / JS engine (V8, SpiderMonkey, JSC)
- **Compiler toolchain**
  - LLVM / GCC / Clang
  - JIT / AOT / Interpreter / Transpiler
  - Bundler / Minifier / Optimizer / Linker / Assembler
- **Programming language itself**
- **Compiler as a service**
- **Formal-verification platform**
  - Proof assistant (Coq, Lean, Isabelle)
  - Model checker
  - SAT / SMT solver
  - Symbolic algebra system
- **ML framework** — PyTorch, TF, JAX
  - Autograd
  - Distributed training
  - Model serving
  - Feature store
  - Vector database
  - RAG framework
  - Prompt framework
  - Agent framework
- **Data-processing framework**
  - Streaming (Flink, Spark Streaming)
  - Batch (Hadoop, Spark)
  - Query engine (Presto, DuckDB)
  - Lakehouse / Data warehouse / Data lake
  - ETL platform
  - Data catalog
  - Lineage tool
  - BI tool
  - Notebook
  - Experiment tracker
  - Model registry
  - MLOps pipeline

```python
app = App(
    service("api", image="myapi:1.2", replicas=3),
    service("db",  engine="postgres"),
    route("/api", "api"),
)
```

```python
import torch
x = torch.randn(3, requires_grad=True)
y = (x ** 2).sum()
y.backward()
```

```coq
Theorem add_comm : forall n m : nat, n + m = m + n.
Proof. intros. induction n. auto. simpl. rewrite IHn. auto. Qed.
```

---

# Layer 9 — Meta-Abstractions

*Compilers, optimizers, specifications, OS abstractions, proof assistants.*

### Expressions

- Platforms (L8)
- Languages (L8)
- Runtimes (L8)

### Combinations

- **Cross-language pipelines**
  - Cross-language pipeline
  - Polyglot architecture
- **Compiler pipeline**
  - Parse → typecheck → lower → optimize → codegen
  - Query plan / rewrite
  - Optimization pass
  - Lowering pass
  - Code-generation pass
  - Link pass
  - Verification pass
- **Specifications**
  - Proof check
  - Spec validation
  - Schema validation
  - Grammar derivation
  - Parse tree / AST construction
  - IR construction / transformation / lowering
  - Bytecode emission / object-file emission
  - Linking / loading
- **Linking & calling**
  - Name mangling
  - ABI call
  - FFI call
- **OS interfaces**
  - Syscall invocation
  - Interrupt handling
  - Device-driver call
  - Process spawn / Thread spawn
  - File open / read / write
  - Socket open / read / write
  - Pipe open / read / write
  - Signal send / receive
  - IPC send / receive
  - Virtual-memory page map
  - Memory allocation / deallocation
  - Garbage collection
  - Memory-order enforcement / fence
- **Generators & preprocessors**
  - Parser-generator run
  - Lexer-generator run
  - Macro expansion
  - Preprocessing
  - Build-graph evaluation
  - Incremental build
  - Reproducible build

### Abstractions

- **Compiler toolchain**
  - Compiler / Interpreter / JIT / Transpiler
  - Decompiler / Disassembler / Debugger / Profiler
  - Static analyzer / Linter / Formatter / Type checker
- **Verification**
  - Verifier / Theorem prover / Proof assistant
  - SAT / SMT / Constraint solver
- **Query & logic**
  - Query optimizer / Relational algebra / Relational calculus
  - Datalog / Logic programming / Prolog
  - Unification / Term rewriting
- **Theory**
  - Lambda calculus / SKI combinators
  - Category theory / Type theory / Dependent types
  - Linear logic / Session types
  - π-calculus / Process calculi / CCS / CSP
  - Petri nets / State machines / Automata
  - Turing machines / Register machines
- **Runtime formats**
  - Bytecode VM — JVM, CLR, BEAM, Lua, Python, Ruby
  - Bytecode / Object-file / ELF / Mach-O / PE
  - Linker / Loader / Debug-info (DWARF)
  - ABI / FFI / C calling convention
  - Name mangling / Object model
  - GC algorithm / Allocator
  - Memory model / Concurrency model / Consistency model / Memory ordering
- **Specification languages**
  - OpenAPI / Protobuf / WSDL / JSON Schema
  - Schema language / IDL
  - Grammar language — BNF, EBNF, PEG
  - Parser generator — yacc, ANTLR, tree-sitter
  - Lexer generator
  - Macro system — Rust, Lisp, C
  - Preprocessor
  - Build system — Make, Bazel, Buck
  - Package manager as a build abstraction
- **OS abstractions**
  - Process / Thread / File / Socket / Pipe / Signal / IPC
  - Virtual memory / Page / Syscall / Interrupt / Device driver
  - Filesystem / OS namespace / cgroup
  - Container / Hypervisor / VM (OS-level)

```
source -> parse -> typecheck -> lower -> optimize -> codegen
                                                        |
                                                        v
                                                    bytecode
```

```protobuf
message User {
  string name = 1;
  int32  age  = 2;
}
```

```python
plan = optimize(
    Join(Filter(Scan("users"), age__gt=18), Scan("orders"), on="user_id")
)
```

```asm
mov rax, 60      ; sys_exit
xor rdi, rdi
syscall
```

---

# Layer 10 — Ecosystem Abstractions

*Protocols, consensus, security, observability, package ecosystems.*

### Expressions

- Meta-abstractions (L9)

### Combinations

- **Protocol-stack traversal**
  - Packet flow
  - Connection lifecycle
  - TLS handshake
  - DNS resolution
  - Route advertisement
- **Distributed coordination**
  - Peer discovery
  - Consensus proposal / vote / commit
  - Log replication
  - Vector-clock merge
  - Lamport-clock increment
  - HLC update
- **Content addressing**
  - Merkle-tree build
  - Merkle-proof verify
  - Content-addressed fetch
  - Git push / pull / fetch / merge
- **Package ecosystems**
  - Package publish / install / resolve
  - Package sign / verify
  - SBOM generation
  - Reproducible-build verify
- **Security handshakes**
  - Auth code exchange
  - Token issuance / verification
  - Signature verification
  - Certificate chain validation
  - CT-log inclusion check
  - DNSSEC validation
  - DoH / DoT query
  - ESNI negotiation
- **Observability pipelines**
  - OTLP export
  - Prometheus scrape
  - StatsD emit
  - Jaeger span / Zipkin span
  - Syslog emit / JSON-log emit
  - Trace propagation
  - Metric aggregation
  - Alert firing
  - Incident escalation
- **Key & secret rotation**
  - Secrets rotation
  - Key rotation
  - Cloud-API call
  - IAM policy evaluation
  - STS assume-role
  - KMS encrypt / decrypt
  - HSM sign
  - TPM quote
  - Enclave attestation
- **Supply-chain verification**
  - SLSA provenance check
  - Sigstore verify
  - CVE lookup
- **Trust & threat**
  - Trust-model evaluation
  - Threat-model evaluation

### Abstractions

- **Transport & network**
  - TCP / UDP / QUIC
  - HTTP/1.1 / HTTP/2 / HTTP/3
  - DNS / TLS / SSH
  - SMTP / IMAP / FTP
  - WebSocket / WebRTC
  - gRPC / Thrift / MQTT / AMQP / STOMP / XMPP / SIP
  - NTP / SNMP / BGP / OSPF / RIP / ARP / ICMP / DHCP / NAT
  - VPN / IPsec / WireGuard
  - Ethernet / Wi-Fi / Bluetooth / USB / PCI / SATA / NVMe / HDMI / DisplayPort
- **Consensus & coordination**
  - Consensus — Raft, Paxos, PBFT, HotStuff, Tendermint
  - CRDTs
  - Operational transforms
  - Distributed hash tables
  - Chord / Kademlia
  - Raft log
  - Vector clocks / Lamport clocks / HLC / Version vectors
  - Merkle trees
  - Content addressing — IPFS, Git
  - Git itself
- **Package ecosystems**
  - npm / PyPI / crates.io / Maven / Go modules
  - API marketplaces
- **Identity & security**
  - OAuth / OIDC / SAML
  - JWT / JOSE / JWK
  - PKI / X.509 / Certificate authorities / CT logs
  - DNSSEC / DoH / DoT / ESNI
- **Observability**
  - OTLP / OpenTelemetry
  - Metrics — Prometheus, StatsD
  - Tracing — Jaeger, Zipkin
  - Logging — syslog, JSON logs
  - Distributed tracing
  - Service-mesh protocols — xDS
  - Envoy
- **Infrastructure coordination**
  - etcd / ZooKeeper / Consul / Vault
  - Secrets management
- **Cloud control**
  - Cloud APIs — S3, EC2
  - IAM / STS / KMS / HSM / TPM
  - Secure enclaves / Attestation
- **Supply chain**
  - SLSA / sigstore
  - Reproducible builds
  - SBOM
  - CVE databases
  - Package signing
- **Trust & threat**
  - Trust models
  - Threat models

```
client --HTTP--> edge --DNS--> service --RPC--> db
           |               |
           +--- trace -----+--- metrics
```

```rust
raft.propose(Entry { term: 7, data: b"x=1" }).await?;
```

```yaml
tracing:
  exporter: otlp
  sampling: 0.01
metrics:
  exporter: prometheus
```

---

# Summary Table

| Layer | Abstractions produced | Example |
|---:|---|---|
| 0 | atoms | `42`, `"hi"`, `true` |
| 1 | none (trees only) | `1 + 2`; `x < y` |
| 2 | def, let, if, do, print | `def add(a,b): return a+b` |
| 3 | loops, blocks, recursion | `fact(n) = n * fact(n-1)` |
| 4 | map/filter/reduce, closures, try, iterators | `map(lambda x: x*2, xs)` |
| 5 | protocols, generics, monads, async, modules, classes | `async def f(): await g()` |
| 6 | frameworks, DSLs, macros, effect systems | `SELECT * FROM t WHERE x > 1` |
| 7 | architectures, RPC, queues, k8s, build systems | `kind: Deployment` |
| 8 | platforms, runtimes, languages, ML frameworks | `service('api', image=...)` |
| 9 | compilers, optimizers, specs, OS, proof assistants | `parse -> typecheck -> codegen` |
| 10 | HTTP, consensus, auth, observability, ecosystems | `client -> HTTP -> service` |

---

# Orthogonal Axes

The ladder is not one ladder. Different families climb at different rates and interact.

- **Control flow**
  - Branch (`if`)
  - Loop (`while`)
  - Exception (`try`/`catch`)
  - Coroutine (`async`/`await`)
  - Effect (`effect`/`handle`)
  - Actor (`receive`)
- **Data**
  - Literal
  - Struct
  - ADT
  - Generic
  - Type class
  - Schema
  - Data mesh
- **Computation**
  - Value
  - Function
  - HOF
  - Composition
  - Monad
  - Stream
  - Distributed job
- **Naming / scope**
  - `var`
  - `let`
  - Closure
  - Module
  - Package
  - Namespace
  - Service
- **Effects**
  - `print`
  - IO
  - `try`/`catch`
  - `async`
  - Effect system
  - Capability
- **Meta**
  - Macro
  - Codegen
  - Compiler
  - DSL
  - Language design

---

# Observations

1. **Each abstraction reifies a combination pattern.** The pattern is the shape, the abstraction is the name.
2. **Abstractions hide but never eliminate.** Every abstraction has a lower-level implementation; the ladder is always underneath.
3. **The cost of an abstraction is its leak.** An abstraction that leaks forces you to reason at two levels at once.
4. **Laddering rate differs by axis.** Type systems lag control flow; effect systems lag data structures; meta-abstractions climb fastest.
5. **Composing abstractions creates new combinations — and new bugs.** The bug surface of layer *n+1* is the interaction of layer-*n* abstractions.
6. **The loop is the point.** There is no top layer; the ladder is a cycle, not a stack.
7. **Reading code is climbing the ladder in reverse.** To understand a program you descend from its highest abstraction to the layer where the semantics are defined.
8. **Writing code is choosing a rung.** Every line you write is a decision about which layer to operate at.

---

# Conclusion

Code is a stratified object. At every level the same three operations occur — **combine, name, reuse** — and the names produced at one level become the atoms of the next.

Understanding a system means knowing which layer you are reasoning at, which layer leaks into it, and which combination pattern the abstraction above you is really naming.

The ladder is infinite in both directions: below layer 0 are electrons and transistors; above layer 10 are organisations, protocols, and markets. The same cycle runs at every scale — expressions, combinations, abstractions — and the names change but the shape does not.
