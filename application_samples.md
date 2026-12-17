A complete list isn't possible, since names vary, but these 12 types cover nearly any application. "Also" lists ones we hadn't discussed.

| Type | Job | From our discussion | Also |
|---|---|---|---|
| Triggers | Decide *when* to run | routes, cron, scheduler, price feed, game loop, collector | webhook, file watcher, CLI |
| Input adapters | Turn raw input into typed data | parser, protocol parser, channel adapters, device connection, extract | decoder, serialiser |
| Guards | Allow or reject | auth, permissions, policy, rate limiter, validation, risk checks, anti-cheat, kill switch | circuit breaker, quota |
| Decision logic (pure) | Decide *what* should happen | logic, pricing rules, strategy, game rules, state machine, transform, alert rules | scoring, ML model |
| Orchestration | Run steps in order, handle failure | dispatcher, command router, reconciler, orchestrator, retries, backfill, failover | workflow engine, saga |
| Effect executors | Touch the outside world | effects, workers, HTTP client, payments, email, notifier, agents, order call, load | file or hardware driver |
| Data stores | Remember things | repository, user/session/position stores, cache, device registry, save, search, shards | blob store, migrations |
| Messaging | Move data between parts | queue, event bus, events, buffer, dead-letter, gateway, state sync | stream, pub/sub broker |
| Output | Present results | renderer, pages, dashboards, graph, reply, run report, admin | API responses, export |
| Observability | Show what happened | logger, metrics, health, heartbeat, audit, alerts | tracing, profiler |
| Coordination | Keep many instances consistent | locks, leader election, partitions, idempotency and dedupe, matchmaking | transactions, consensus |
| Platform | Start, configure, maintain | config, secrets, startup engine, REPL, backtester, firmware updates, retention, downsampling | feature flags, dependency wiring, test harness, deploy |

**How they connect**

```
trigger -> input adapter -> guard -> decision -> orchestration -> effects
                                        |              |
                                   data stores     messaging
                                        |
                                     output
```

Observability, coordination and platform cut across all of these.

Some modules fit two types. An audit log is both a store and observability, and a scheduler both triggers and orchestrates. Classify by the **main promise** it makes to its caller.



------

Different types of moduels in applications. I think a scale like: 
expressions, statements, recipe/function (deisgn + syntax + steps), modules, service/script, application, system. works great.

Looking into the modules described below. Each can have it's own subtype auth can 
have google, openai... (which affects the renderer too), cart can have some monitoring part 
which affects decision like listing, or ads.  
When thigs reach  a certain scale, refunds can be it's own service (with seprate dashabord, user access, ML models or decision trees for identification or rating/scoring).
 

Each level **adds** to the one before.

| Domain | L1: it works | L2: others rely on it | L3: failures matter | L4: scale |
|---|---|---|---|---|
| Online shop | pages, cart, orders store | auth, payments, email, admin | job queue, inventory locks, refunds, audit | search, cache, separate order and stock services |
| Chat bot | receive, parse, reply | command router, user store, permissions | queue, dedupe, rate limit, delivery status | session store, multiple workers, channel adapters |
| Monitoring | collector, store, graph | dashboards, alert rules, notifier | buffering, alert dedupe, retention, self-health | agents, sharding, downsampling, HA |
| IoT / alarm | device connection, event handler | protocol parser, device state, notifications | reconnect, heartbeat, command acks, event log | device registry, gateway, firmware updates |
| Data pipeline | extract, transform, load | scheduler, validation, run log | checkpoints, retries, dead-letter, backfill | orchestrator, partitions, parallel workers |
| Game | input, update, render loop | scenes, entities, assets, save | server authority, state sync, anti-cheat | matchmaking, lobbies, regional servers |
| Trading bot | price feed, strategy, order call | backtester, position store, config | risk checks, order state machine, reconciliation, kill switch | multi-exchange adapters, event log, failover |

**The core flow**

```
shop:       request -> pricing rules -> order + payment -> page
bot:        message -> parse command -> action          -> reply
monitoring: sample  -> evaluate rule -> store + notify  -> graph
alarm:      frame   -> state machine -> notify          -> status
pipeline:   batch   -> transform     -> load            -> run report
game:       input   -> update rules  -> new state       -> frame
trading:    tick    -> strategy      -> risk -> order   -> position
```

**What drives the extra modules**

- **Money** (shop, trading) brings idempotency, audit and reconciliation.
- **Unreliable links** (IoT, monitoring) bring buffering, reconnects and heartbeats.
- **Large volume** (pipeline, monitoring) brings batching, partitions and retention.
- **Low latency** (game, trading) keeps state in memory and moves slow work off the main path.
- **Untrusted users** (shop, game, bot) bring auth, rate limits and server-side checks. 


Here's a python code with simple implementation of aobve:
```python
"""Core flow of common modules. TODO = plumbing left out on purpose."""
import logging
import time
from collections import OrderedDict, deque


# ---- Renderer: desired tree in, minimal changes out ----
class Renderer:
    def __init__(self):
        self.prev = {}  # key -> props (flat tree for brevity)

    def render(self, tree: dict):
        for key, props in tree.items():
            if key not in self.prev:
                self._add(key, props)
            elif self.prev[key] != props:
                self._update(key, props)
        for key in self.prev.keys() - tree.keys():
            self._remove(key)
        self.prev = dict(tree)  # caller must pass new props dicts, not mutate old ones

    def _add(self, key, props): ...     # TODO: create the screen element
    def _update(self, key, props): ...  # TODO: patch it
    def _remove(self, key): ...         # TODO: delete it


# ---- Cache: may forget at any time ----
class Cache:
    def __init__(self, capacity=100):
        self.data = OrderedDict()  # key -> (value, expires)
        self.capacity = capacity

    def set(self, key, value, ttl):
        self.data[key] = (value, time.monotonic() + ttl)
        self.data.move_to_end(key)
        if len(self.data) > self.capacity:
            self.data.popitem(last=False)  # evict least recently used

    def get(self, key, default=None):
        if key not in self.data:
            return default
        value, expires = self.data[key]
        if time.monotonic() >= expires:
            del self.data[key]
            return default
        self.data.move_to_end(key)
        return value


# ---- Repository: objects <-> storage ----
class UserRepo:
    def __init__(self, db):
        self.db = db  # sqlite3 connection

    def save(self, user: dict):
        if not user.get("id"):
            raise ValueError("id required")
        with self.db:  # commit on success, rollback on error
            self.db.execute(
                "INSERT INTO users(id, name) VALUES(:id, :name) "
                "ON CONFLICT(id) DO UPDATE SET name = :name",
                user,
            )

    def find(self, user_id):
        row = self.db.execute(
            "SELECT id, name FROM users WHERE id = ?", (user_id,)
        ).fetchone()
        return {"id": row[0], "name": row[1]} if row else None


# ---- Queue: at-least-once delivery ----
class Queue:
    def __init__(self, visibility=30):
        self.ready = deque()
        self.in_flight = {}  # id -> (msg, redeliver_at)
        self.visibility = visibility
        self.next_id = 0

    def publish(self, msg):
        self.next_id += 1
        self.ready.append((self.next_id, msg))  # TODO: persist to disk

    def consume_one(self, handler):
        now = time.monotonic()
        for msg_id, (msg, deadline) in list(self.in_flight.items()):
            if now >= deadline:  # never acked, so requeue
                del self.in_flight[msg_id]
                self.ready.append((msg_id, msg))
        if not self.ready:
            return
        msg_id, msg = self.ready.popleft()
        self.in_flight[msg_id] = (msg, now + self.visibility)
        try:
            handler(msg)  # must be idempotent
        except Exception:
            logging.exception("handler failed")  # TODO: dead-letter after N tries
            return
        del self.in_flight[msg_id]  # ack


# ---- Event bus: publisher doesn't know listeners ----
class EventBus:
    def __init__(self):
        self.subs = {}

    def on(self, event, fn):
        self.subs.setdefault(event, []).append(fn)

    def emit(self, event, data):
        for fn in list(self.subs.get(event, [])):
            try:
                fn(data)
            except Exception:
                logging.exception("subscriber failed")


# ---- Parser: pure, bad input is a normal result ----
def parse_kv(text: str):
    """'a=1;b=2' -> ({'a': '1', 'b': '2'}, None) or (None, error)"""
    result = {}
    for i, token in enumerate(text.split(";")):
        key, sep, value = token.partition("=")
        if not sep or not key.strip():
            return None, f"bad pair at position {i}: {token!r}"
        result[key.strip()] = value.strip()
    return result, None


# ---- Scheduler: runs around the time, not exactly ----
class Scheduler:
    def __init__(self):
        self.jobs = []

    def every(self, interval, fn):
        self.jobs.append({"interval": interval, "fn": fn, "next": time.monotonic() + interval})

    def run(self):
        while self.jobs:
            job = min(self.jobs, key=lambda j: j["next"])
            time.sleep(max(0, job["next"] - time.monotonic()))
            try:
                job["fn"]()  # TODO: run in a worker, skip if still running
            except Exception:
                logging.exception("job failed")
            job["next"] = time.monotonic() + job["interval"]  # missed runs are dropped


# ---- HTTP client: retry only what is safe to repeat ----
def request(send, method, url, timeout=5, retries=3):
    """send(method, url, timeout) -> (status, body). TODO: connection pool."""
    safe = method in {"GET", "HEAD", "PUT", "DELETE", "OPTIONS"}
    attempts = retries + 1 if safe else 1
    for n in range(attempts):
        last = n == attempts - 1
        try:
            status, body = send(method, url, timeout)
            if status not in (502, 503, 504) or last:
                return status, body
        except (TimeoutError, ConnectionError):
            if last:
                raise  # outcome unknown: server may have done it
        time.sleep(2 ** n)  # TODO: add jitter


# ---- Rate limiter: token bucket, caller enforces ----
class RateLimiter:
    def __init__(self, capacity, rate):
        self.capacity, self.rate = capacity, rate
        self.buckets = {}  # key -> (tokens, last_seen)

    def allow(self, key):
        now = time.monotonic()
        tokens, last = self.buckets.get(key, (self.capacity, now))
        tokens = min(self.capacity, tokens + (now - last) * self.rate)
        ok = tokens >= 1
        self.buckets[key] = (tokens - 1 if ok else tokens, now)
        return ok  # TODO: lock for threads, expire idle keys


# ---- Reconciler: safe to rerun ----
def reconcile(desired: dict, read_actual, create, update, delete):
    actual = read_actual()
    for name, spec in desired.items():
        if name not in actual:
            create(name, spec)
        elif actual[name] != spec:
            update(name, spec)
    for name in actual.keys() - desired.keys():
        delete(name)  # assumes we own everything read_actual returns


# ---- Logger: never break the caller ----
class Logger:
    LEVELS = {"debug": 10, "info": 20, "error": 40}

    def __init__(self, sink, level="info", max_buffer=1000):
        self.sink, self.min = sink, self.LEVELS[level]
        self.buffer = deque(maxlen=max_buffer)  # full -> oldest dropped

    def log(self, level, msg, **fields):
        if self.LEVELS[level] >= self.min:
            self.buffer.append({"ts": time.time(), "level": level, "msg": msg, **fields})

    def flush(self):  # TODO: call from a background thread
        batch = list(self.buffer)
        self.buffer.clear()
        try:
            self.sink(batch)
        except Exception:
            pass  # batch is lost, caller unaffected
```
