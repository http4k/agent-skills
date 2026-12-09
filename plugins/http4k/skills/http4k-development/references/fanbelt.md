---
module: http4k-fanbelt
license: Apache-2.0
---

# http4k-fanbelt Reference

Fanbelt builds live, multi-user, multi-tenant web apps on top of Datastar. Server-rendered HTML regions are painted once over plain HTTP, then an SSE stream redraws only the regions whose underlying state changed. Writers run operations that report which topics changed, the bus fans those topics out (across nodes via a transport), and every connected viewer's regions re-read and re-render. Presence ("who is here, carrying what") is a first-class state kind. For Datastar basics see `references/web-datastar.md`; for testing see `references/fanbelt-testing.md`.

Backend modules extend the core: `http4k-fanbelt-postgres`, `-mysql`, `-exposed`, `-jooq` (SQL storage, locks, presence) and `-redis` (backplane transport and shared presence). The core ships in-memory implementations of everything, which is the default.

## Mental Model

| Concept | What it is |
|---|---|
| `Feature<Domain, Actor>` | One area of the app. Declares states, rules, operations, jobs, visits as `by` delegates |
| State | A named, keyed read of the tenant's data. `state` (stored), `derived` (computed), `presence` (who is here) |
| Rule | A derived state returning `Access<Found>`: `Allowed(found)`, `Denied` (403), `Hidden` (404), `Rejected(errors)` |
| Operation | A write: `(Domain, Actor, Input) -> Outcome<Result>`; returns `Changes.of(topics)` naming what changed |
| Topic | The unit of change notification. `state.topic(key)` for stored states, `job.topic(key)` for jobs |
| Visit | What arriving on a page means (usually joining a presence); returns a `Subscription` that undoes it on leave |
| Job | Background work on one key, triggered when an operation's `Changes` names the job's topic |
| Region | One HTML fragment showing one state; redrawn when that state's topics fire |
| Page | First paint (HTTP) plus live SSE stream for a `Layout` of regions |
| Tenant / `Workspace` / `Scope` | Everything is partitioned per tenant. `Workspace` routes a request to its tenant; `Scope` is the per-tenant handle for reads, executes, bus, presence |
| `AppInfra` | Storage + bus (backplane) + presence + runtime shared by all features |
| `AppRuntime` | Clock, random, events, scheduler, outbound HTTP, OpenTelemetry |
| `Node` | A runnable app: `PolyHandler` + infra + jobs; owns lifecycle, can `asServer(...)` |

The write path: HTTP route -> `Workspace.execute(operation)` -> operation runs in a tenant transaction -> `Changes(topics)` -> bus publishes -> regions subscribed to those topics re-read -> only changed HTML (compared by digest) is pushed to viewers.

## Defining a Feature

Domain values are http4k `Value` types. Rows implement `Identified<ID>` and live in `Table`s keyed by tenant automatically.

```kotlin
class PersonName private constructor(value: String) : StringValue(value) {
    companion object : NonBlankStringValueFactory<PersonName>(::PersonName)
}

class GreetingId private constructor(value: String) : StringValue(value) {
    companion object : NonBlankStringValueFactory<GreetingId>(::GreetingId) {
        val THE = of("the")
    }
}

data class Greeting(val text: String, val by: PersonName, override val id: GreetingId = GreetingId.THE) : Identified<GreetingId>

val GREETINGS = TableName.of("greeting")

object GreetingFeature : Feature<Table<GreetingId, Greeting>, PersonName>({ it(GREETINGS, Greeting::class) }) {
    // stored state: read straight from the domain; auto-watches its own topic
    val greeting by state { it.get(GreetingId.THE) }

    // rule: Access result; Denied = visible but not allowed, Hidden = pretend it doesn't exist
    val setter by rule { ctx, person -> if (ctx.read(greeting)?.by == person) Allowed(Unit) else Denied }

    // unguarded operation; field-level validation via Rejected
    val say by operation { greetings, person, text: String ->
        if (text.isBlank()) return@operation Rejected(FieldName.of("text"), "Say something")
        greetings.delete(GreetingId.THE)
        greetings.insert(Greeting(text.trim(), person))
        Changes.of(greeting.topic())          // publish: who reads `greeting` redraws
    }

    // operation guarded by a rule; the rule's Found value is the 4th lambda param when used
    val clear by operation(setter) { greetings, _, _ ->
        greetings.delete(GreetingId.THE)
        Changes.of(greeting.topic())
    }

    // a rule that finds something, and an operation returning a Result for the route's Feedback
    val shareable by rule { ctx, _ -> ctx.read(greeting)?.let(::Allowed) ?: Hidden }
    val share by operation { greetings, _, _: Unit ->
        greetings.get(GreetingId.THE)?.let { Changes.of(emptySet(), it.text) } ?: Rejected(FieldName.of("text"), "Nothing to share")
    }

    // presence: who is watching; visit: joins on arrival, leaves on close
    val watching by presence(PersonName)
    val arrive by visit { scope, person -> scope.join(watching, person) }
}
```

Declaration forms (all `protected` on `Feature`, all registered by property name via delegation):

- `state { domain -> model }` / `state(KeyFactory) { domain, key -> model }`: stored, topic = state name + key.
- `derived { ctx -> model }` / `derived { ctx, key -> model }`: computed from other states. Reads through `ctx.read(...)` are tracked; `ctx.watch(topic)` adds an explicit topic dependency; `ctx.stale(instant)` schedules a time-based redraw.
- `rule { ctx, actor -> Access }`, `rule { ctx, actor, key: K -> Access }`.
- `operation { domain, actor, input -> Outcome }`, plus overloads taking a `rule` first (and optionally `key = { input -> key }`).
- `visit { scope, actor, input -> Subscription }`, plus rule-guarded overloads (a refused visit opens nothing and emits `VisitRefused` for `Denied`/`Hidden`).
- `job(KeyFactory, name = null) { scope, key -> ... }`.
- `presence(Members)`, `presence(Members, Keys)`, `presence(Members, carrying = Carried)`, `presence(Members, Keys, Carried)`.

The delegate name is the identity: renaming a `val` renames the state/operation/job (and its topics, `JobName`, trace names). A property that is not `by`-delegated is not registered.

### Outcomes

```kotlin
Changes.of(greeting.topic())              // publish topics
Changes.of(setOf(a, b), createdId)        // publish and hand a result to Feedback
Changes.none()                            // accepted, nothing anyone reads changed
Rejected(FieldName.of("text"), "msg")     // per-field errors (HTTP route turns into error signals)
Denied                                    // 403 - actor can see it, can't do this
Hidden                                    // 404 - as far as the actor knows it isn't there
```

`Changes` has an internal constructor: always build it via `Changes.of`/`Changes.none`.

## Presence

```kotlin
object Hotel : Feature<Unit, Who>({}) {
    val lobby by presence(Who, carrying = Room)   // keyless, each member carries a Room
    val inRoom by presence(Who, Room)             // keyed by Room

    val checksIn by visit { scope, guest, room: Room ->
        val inLobby = scope.join(lobby, guest)
        val inSuite = scope.join(inRoom, guest, room)
        scope.carry(lobby, guest, room)
        Subscription { inSuite.close(); inLobby.close() }
    }
}

scope.read(Hotel.lobby)            // Map<Who, Room?>
scope.read(Hotel.inRoom, suite).keys // Set<Who>
```

- A presence state reads as a `Map<Member, Carried?>` (members only when no `carrying`).
- `carry` only succeeds for someone who has joined; `Workspace.carry(presence, actor, key, value)` is the HTTP handler form and returns 204, or 404 (and `CarryRefused`) if the member isn't present.
- Presence is leased: members renew on a heartbeat and drop out after a TTL (`FANBELT_PRESENCE_HEARTBEAT`, `FANBELT_PRESENCE_TTL`). Closing the SSE connection leaves immediately.
- When more than one argument is a `ValueFactory`, name `carrying =` explicitly or Kotlin resolves to the keyed overload.

## Pages, Regions, Layouts

```kotlin
val greeting = Region("greeting", renderer, GreetingFeature.greeting) { greeting, who: PersonName -> GreetingView(greeting, who) }
val watching = Region("watching", renderer, GreetingFeature.watching) { present -> WatchingView(present.keys.map { it.value }) }

val page = Page(
    workspace,
    Layout(listOf(greeting, watching), renderer, signals = GreetingSignals()) { shell -> GreetingPageView(shell) },
    Viewing(person, GreetingFeature.arrive { it.actor }),
)
```

- `Region(id, renderer, [key = { request -> K }], state, fallback = null) { model[, actor][, key] -> ViewModel }`. Overloads choose whether the view receives the actor (whoever `Viewing` admitted) and the key.
- `Layout(regions, renderer, subject = null, signals = null) { shell[, admitted] -> ViewModel }`. `subject` (must be one of `regions`) decides 404 vs 200 on first paint: if its state is `null`, the page responds NOT_FOUND.
- `PageShell` gives the page view: `shell.regions.getValue("id")` (rendered HTML to inline), `shell.connect` (the `data-init` attribute that opens the SSE stream), `shell.signals` (initial `data-signals` JSON), `shell.base` (for `<base href>`).
- `Viewing` forms (actor from the request, optional key, optional rule, optional `leaveTo`, optional `onConnect`):

```kotlin
Page(workspace, layout)                                     // open to anyone in the tenant, no actor
Viewing(person)                                             // actor only
Viewing(person, key)                                        // actor and key, no rule
Viewing(person, key, rule, leaveTo = { Uri.of("/") })       // rule guards view; Denied/Hidden redirect-ish to leaveTo
Viewing(person, rule)                                       // rule on the actor alone
Viewing(person, GreetingFeature.arrive { it.actor })        // onConnect: a Visit bound from Admitted
```

- Visits bind to pages with a mapper: `Hotel.checksIn({ admitted -> Who.of(admitted.actor) }) { Room.of(it.found) }` (actor mapper, then input mapper); a no-input visit takes just the actor mapper. When the page's actor and key are already the visit's, use `Hotel.checksIn(scope, admitted)` or pass `Hotel.checksIn { it.actor }`-style binding as in the example.
- Mount a page with `"/" bind page` (an `infix String.bind(Page)` yielding a `PolyHandler` with HTTP and SSE). The page's SSE endpoint is the same path with `GET`.
- While streaming, the page sends a keep-alive ping every `FANBELT_STREAM_KEEPALIVE`, sends a randomised SSE retry (500ms-5s) so reconnect storms spread out, and re-checks the viewer's rule whenever its topics change, closing the stream and sending the viewer to `leaveTo` if access is revoked.
- Redraws dedupe by digest: unchanged HTML is not re-sent. Render once per distinct view model, shared across viewers of the same tenant+key.

## Region HTML Contract

A region's rendered HTML must be exactly one root element carrying `id="<region id>"`:

```kotlin
private fun watching(view: WatchingView) = """<div id="watching">${view.names.joinToString("") { "<span>${it.escaped()}</span>" }}</div>"""
```

Rendering a region whose output does not start with an element with that `id` fails with `check` ("region x must render one root element with id=..."). That failure is caught per region: viewers see a placeholder (`fallback` view model, or a default placeholder with the id), and `RedrawFailed` is emitted. An empty-state region still needs the root element: `<div id="greeting"></div>`.

The page template wires Datastar:

```kotlin
private fun page(shell: PageShell) = $$"""<!doctype html>
<html>
<head>
  <base href="$${shell.base}">
  <script type="module" src="https://cdn.jsdelivr.net/gh/starfederation/datastar@v1.0.4/bundles/datastar.js"></script>
</head>
<body data-init="$${shell.connect.escaped()}" data-signals="$${shell.signals.escaped()}">
  <form data-on:submit="@post('say')">
    <input data-bind:text aria-label="Greeting">
    <p data-show="$errors.text" data-text="$errors.text"></p>
  </form>
  $${shell.regions.getValue("greeting")}
  $${shell.regions.getValue("watching")}
</body>
</html>"""
```

Relative action URLs (`@post('say')`) resolve against `<base href>`, which `Workspace` sets to the tenant's root; omit the `<base>` and tenant-scoped routes break.

## Workspace and Tenancy

```kotlin
val workspace = Workspace(infra, "/{board}")                 // tenant from the path variable
val workspace2 = Workspace(infra, "/", { acme }, { Uri.of("/") })  // explicit tenant(request) and root(tenant)
```

- Routes mounted via `workspace.routes(poly(...))` are guarded: an unknown tenant gets 404 for HTTP and SSE alike. The tenant must have been created first.
- Create and delete tenants with a `Tenancy`. `PlainTenancy` is the do-nothing default:

```kotlin
PlainTenancy.create(infra, TenantId.of("acme"))     // Outcome<Tenant>; Rejected if it already exists
PlainTenancy.delete(infra, TenantId.of("acme"))

object Companies : Tenancy<Domain, Admin>(MyFeature) {      // share a feature's domain and rules
    val create by creating { domain, admin, input: Setup -> domain.seed(input); Changes.none() }
    val delete by deleting { domain, admin -> if (admin.owner) Allowed(Unit) else Denied }
}
workspace.create(Companies.create, tenant, admin, setup)
workspace.delete(Companies.delete, tenant, admin)
```

- Deleting a tenant removes its rows and publishes its existence topic; connected pages with `Existence` watching close their streams, and its jobs and pages go with it.
- `workspace.directory { dir -> ... }` reads across all tenants (`Directory<Tenant>`); `directory(name, type)` for your own tenant-keyed tables.

## Routes: execute and read

```kotlin
val actions = routes(
    "/say" bind POST to workspace.execute(GreetingFeature.say, person, reset = setOf(GreetingSignals::text)) { signals: GreetingSignals -> signals.text },
    "/clear" bind POST to workspace.execute(GreetingFeature.clear, person) { },
    "/share" bind POST to workspace.execute(GreetingFeature.share, person, feedback = GoTo { Uri.of("shared") }) { _: GreetingSignals -> },
    "/shared" bind GET to workspace.read(GreetingFeature.shareable, person) { greeting -> Response(OK).body(shared(greeting)) },
)

val node = Node(workspace.routes(poly(listOf(actions), "/" bind page)), infra)
```

- `execute(operation, actor, [key], [reset], [feedback]) { signals[, key] -> input }`: reads Datastar signals (`request.datastarModel<Signals>()`) for the input. `actor`/`key` are `(Request) -> T` lambdas; a lens failure inside them gives 400 (never an exception). Overloads exist for no actor and for raw `(Request) -> Input`.
- Response mapping: `Changes` -> `Feedback.accepted` (default `ErrorSignals()` clears errors; `reset` also resets those signal fields to their defaults; `GoTo { uri }` redirects using the result), `Rejected` -> `Feedback.rejected` (per-field error signals for `$errors.<field>`), `Denied` -> 403, `Hidden` -> 404.
- `workspace.read(rule, actor, [key]) { found[, actor][, key] -> Response }` serves a plain HTTP read guarded by a rule; `Rejected` -> 403, refusals -> their status plus `ReadRefused`.
- `FieldName`s in `Rejected` must match the signal names the template shows as `$errors.<name>`.

## Authentication Guard

```kotlin
val principal = RequestContextKey.required<User>(contexts)  // any RequestLens<Principal>
val guard = Authenticated(principal) { request -> request.bearerToken()?.let(::lookupUser) }   // 401 by default

routes(guard.then(workspace.routes(...)))   // a PolyFilter: applies to HTTP and SSE alike
```

`Authenticated(principal: RequestLens<Principal>, onRefused: HttpHandler = { Response(UNAUTHORIZED) }) { request -> Principal? }` returns a `Guard`; a `null` principal runs `onRefused` (SSE connections get that response's status then close). Put it outside the `Workspace` so unauthenticated users learn nothing about tenant existence.

## Jobs

```kotlin
object Orders : Feature<Unit, Unit>({}) {
    val charge by job(OrderId) { scope, id -> /* side effects; scope.tenant is the tenant */ }

    val checkout by operation { _, _, ids: List<String> ->
        Changes.of(ids.map { charge.topic(OrderId.of(it)) }.toSet())   // names the job in Changes
    }
}

val node = Node(handler, infra, Orders.charge)    // jobs must be handed to the Node (or Jobs(infra, ...))
```

- A job is triggered when an operation's `Changes` includes `job.topic(key)`; the trigger is recorded durably in the same transaction as the operation's writes, so it survives crashes and is replayed on `start()`.
- Jobs run on the node's scheduler, take a named lock per `job/tenant` (`storage.locks`), and a failing run emits `JobFailed` and is retried after about a second. A job is "done" once the ledger entry is marked, so write jobs to be idempotent (at-least-once).
- `job(keys, name = ...)` overrides the persisted `JobName`; default is the property name. Two jobs sharing a `JobName` fail `Jobs` construction with `require`.
- Each run is traced as a span linked to the operation that scheduled it.

## Infrastructure Wiring

```kotlin
val runtime = AppRuntime()                       // clock, random, events, scheduler, http, openTelemetry (all defaulted)
val infra = AppInfra(runtime)                    // in-memory storage, local transport, in-memory presence
val infra2 = AppInfra(
    runtime,
    transport = PostgresTransport(...),          // cross-node bus (Postgres/Redis module)
    presenceBackend = RedisPresenceBackend(...), // shared presence
    env = Environment.from(...),                 // FANBELT_* tuning
    storage = { runtime -> /* DocumentStorage, e.g. an SQL-backed one */ InMemoryDocumentStorage() },
)

val node = Node(workspace.routes(poly(...)), infra, myJob)
node.asServer(Undertow(8080)).start()            // starts runtime parts, then the server; stop() closes them
```

- `Lifecycle` (`start()`/`close()`) is implemented by `AppRuntime`, `AppInfra`, `Jobs`, `Node`. `Node` starts parts in order (runtime, infra, jobs) and closes in reverse, swallowing close errors.
- `AppRuntime(...)` wraps events with timestamp, name and OpenTelemetry trace decoration, and outbound `http` with OpenTelemetry client tracing. `runtime.withEvents(e)` / `withHttp(h)` return decorated copies sharing the same scheduler and clock.
- Tuning via `Environment` keys: `FANBELT_REDRAW_LIMIT` (default 8 concurrent redraws per infra), `FANBELT_PRESENCE_HEARTBEAT` (10s), `FANBELT_PRESENCE_TTL` (30s), `FANBELT_STREAM_KEEPALIVE` (2s), `FANBELT_BACKPLANE_HEAL` (5m).
- Bus layering: `Backplane` (internal) = local in-memory bus + a pluggable `Transport` (`send(topics)`, `start(runtime, received, reconnected)`, optional `interested`/`uninterested`). It subscribes the transport only to topics someone locally cares about, republishes a slice of topics every `FANBELT_BACKPLANE_HEAL / 30` and on reconnect so missed messages self-heal. A failed `transport.send` is reported as `BackplaneSendFailed`, never thrown to the writer.

## Storage

`DocumentStorage` is the persistence SPI: `write { tenants -> ... }` (transactional) and `read { }`, plus `locks(name) { }` for cross-node mutual exclusion. Operations receive `Table<ID, T>`s through `Tables`:

```kotlin
interface Table<ID, T> {
    fun get(id: ID): T?
    fun insert(row: T)
    fun update(id: ID, change: (T) -> T)
    fun delete(id: ID)
    fun delete(where: Where<T>)
    fun count(where: Where<T> = everything()): Int
    fun page(where: Where<T> = everything(), order: Order<T> = Oldest, after: Cursor? = null, limit: Int? = null): Rows<T>
}
```

Query DSL (property-reference based, works on nested fields via `/` and on `Value` types):

```kotlin
table.page(
    where = (Order::status eq Status.OPEN) and (Order::total gt Money.of(100)),
    order = descending(Order::placedAt),
    limit = 20,
)
// Where combinators: and, or, eq, neq, oneOf, contains, gt, lt, between, everything()
// Order: Oldest, Newest (insertion order, cursor-paged) or ascending/descending(field) (no cursor)
```

Backends: `InMemoryDocumentStorage()` (default) and SQL ones (`PostgresDatabase`/MySQL dialects wired into `ExposedDocumentStorage(...)` or `JooqDocumentStorage(...)`). SQL modules also provide `tables.exposed { ... }` / `tables.jooq { dsl -> ... }` escape hatches for hand-written SQL inside an operation. Rows are stored as JSON documents.

## Events

Everything observable is an http4k `Event` emitted to `runtime.events`: `Redrawn(region, key, changed)`, `RedrawFailed`, `RedrawWaited`, `AccessWaited`, `PageRefused`, `OperationRefused`, `VisitRefused`, `ReadRefused`, `CarryRefused`, `JobFailed`, `SubscriberFailed`, `BackplaneSendFailed`, `BackplaneReconnected`, `PresenceJoinFailed`. Refusal events carry the actor and key, so audit and abuse detection hang off `events`. Metrics include `fanbelt.redraw.duration` (histogram by region and `changed`/`unchanged`/`failed`) under instrumentation name `org.http4k.fanbelt`.

## Testing

Core tests (and the `testFixtures` shipped for backend authors) run entirely in-memory with a deterministic scheduler and no server. The standard recipe:

```kotlin
private val scheduler = TestScheduler()                       // from http4k-fanbelt-testing
private val events = mutableListOf<Event>()
private val scope = AppInfra(AppRuntime(scheduler = scheduler, events = recordingBareEvents(events)))
    .apply { start() }
    .scope(acme)

val visit = scope.open(Hotel.checksIn, alex, suite)           // run a visit directly
assertThat(scope.read(Hotel.inRoom, suite).keys, equalTo(setOf(alex)))
visit.close()

scope.execute(MyFeature.say, actor, "hello")                  // run an operation, get the Outcome
scheduler.runUntilIdle()                                      // drain bus/redraw/job work deterministically
```

Helpers used across core tests (define similar ones in your project):

```kotlin
val acme = TenantId.of("acme")
fun acmeWorkspace(infra: AppInfra) = Workspace(companies(infra, acme), "/", { acme }, { Uri.of("/") })
fun companies(infra: AppInfra, vararg tenants: TenantId) = infra.apply { tenants.forEach { PlainTenancy.create(this, it) } }
```

- A page can be exercised without a server: build a `RecordingSse(request)` implementing `Sse`, call `page.sse(request).consumer(stream)`, then assert on `stream.received` (Datastar patch events), `stream.pings`, and `stream.closed`.
- Publish a topic by hand to simulate another writer: `workspace.scope(Request(GET, "/")).bus.publish(topic)` followed by `scheduler.runUntilIdle()`.
- Rule/access flows are tested by mutating the data a `DerivedState` reads and publishing the topic it `watch`es; the stream closes and `PageRefused`/`VisitRefused` events appear.
- Record events with `recordingBareEvents(list)` (unwraps `MetadataEvent`) and assert on e.g. `VisitRefused(VisitName.of("staysIn"), Caller.Porter, null, StateName.of("guest"), Denied)`.
- For tracing assertions use an `InMemorySpanExporter` backed `OpenTelemetrySdk` passed to `AppRuntime(openTelemetry = ...)`.
- `testFixtures` ship abstract contracts for implementers of the SPIs: `DocumentStorageContract`, `PagingContract`, `LocksContract`/`SessionLocksContract`, `TransportContract`, `PresenceBackendContract`, `TenancyContract`, and SQL contracts. A custom `DocumentStorage`, `Transport`, `PresenceBackend` or `Locks` should subclass the matching contract.
- Reusable test tooling (test runtime, in-memory cluster, `TestTenant`, `eventually`, marble diagrams, Selenium/Playwright element reads, driver-per-layer example app) lives in the `http4k-fanbelt-testing` module: see `references/fanbelt-testing.md`.

## Virtual Threads and the Scheduler

The default `VirtualThreadScheduler()` has one platform daemon thread (`fanbelt-timer`) that only keeps time; every task (bus fan-out, redraw, job, SSE write) runs on its own virtual thread. Consequences:

- Blocking inside a derived state, a region view, or an operation (JDBC, outbound HTTP, `await`) does not starve other work. A slow region or slow SSE consumer doesn't hold a carrier thread.
- Do not use `synchronized` around blocking calls in your own state code: on older JVMs that pins the carrier thread. Prefer `ReentrantLock`.
- `FanbeltScheduler` is `Executor` + `schedule(delay, task)` + `every(interval, task)`; each returns a `Subscription` whose `close()` cancels. `every` is fixed-delay (the next run is scheduled after the task completes).
- `AppRuntime.close()` closes the scheduler; if you pass in a shared scheduler, you own its lifecycle decisions (Node closes the runtime, which closes the scheduler).
- Redraws are bounded by a fair semaphore of `FANBELT_REDRAW_LIMIT` permits across the whole infra; raise it if a view is slow and viewers see lag, lower it to protect the database.
- In tests inject `TestScheduler` so nothing runs concurrently, and call `runUntilIdle()`/advance time explicitly instead of sleeping.

## Gotchas

- `infra.start()` (or `Node.start()` / `node.asServer(...).start()`) is mandatory before anything publishes: `Backplane.publish` fails `check(started)` with "add the bus to the App's Node", and presence `join` fails with "SharedPresence isn't started". Forgetting `.apply { start() }` in tests produces this.
- Jobs only run if passed to `Node(handler, infra, myJob)` (or `Jobs(infra, ...)`). A job declared on a feature but never registered silently never runs, and its recorded trigger stays pending.
- Tenants must exist before their routes work: `Workspace.routes` 404s unknown tenants. In tests create them with `PlainTenancy.create(infra, tenant)`.
- An operation must name the topics it changed: forgetting `Changes.of(state.topic(key))` writes data but nobody's regions redraw. Naming a keyed state's topic needs the key (`state.topic(key)`); unkeyed states use `state.topic()`.
- Regions only redraw for topics the state actually read: `derived` states that read data outside `ctx.read(...)` must call `ctx.watch(topic)` themselves.
- A write belongs to one tenant per transaction: `check` fails with "A write belongs to one tenant" if an operation tries to touch another tenant's rows. Reads inside rules/states are read-only: attempting a write fails with "A read is read-only".
- `Table.insert` of an existing id fails ("already has a row"); `update` can't change the row's id (`require`): delete and insert instead.
- Paging: `limit` must be at least 1, ordering by a field (`ascending`/`descending`) cannot take a `Cursor`, and filtered/ordered field names must be plain identifiers (no characters that need backticks).
- `Layout.subject` must be one of its `regions` or construction throws. Region ids should be unique per page; each region must render a single root element with `id=<region id>`.
- `SharedPresence` requires `FANBELT_PRESENCE_TTL > 2 * FANBELT_PRESENCE_HEARTBEAT`, otherwise construction throws (members would drop between renewals).
- `Tenancy` creation/deletion run as operations: creating an existing tenant yields `Rejected("tenant", "... already exists")`; deleting a missing one yields `Rejected("tenant", "... doesn't exist")`.
- Signals classes used with `execute` need defaults for every field (the `reset` mechanism builds defaults from `"{}"`), and `reset` takes `KProperty1` references to those signal fields.
- Key lenses (`actor`, `key` lambdas in `Viewing`, `Region`, `execute`) should throw lens failures (e.g. `Cookies.required`, `Path`, `Query.required`); failures are converted to 400 instead of 500. Don't swallow them with defaults.
- A refused page request shows `Response(status).html(leaving(...))`, i.e. a Datastar redirect element to `leaveTo` (default `/`), not a bare 403; test refusals by status and by the emitted `PageRefused` event.
- Job and operation names are part of persisted data and traces: don't rename `by` properties casually in a deployed app.
- Use one `AppInfra` per app and share it between `Workspace`, `Node` and tenancies; separate infras have separate buses and won't see each other's publishes.
