---
module: http4k-fanbelt-testing
license: Apache-2.0
---

# http4k-fanbelt-testing Reference

Test support for Fanbelt apps: drive an app through an emulated browser or a real one, assert on action outcomes, wait for asynchronous effects, set up tenants and storage, run several in-process nodes, and draw marble diagrams of what happened. A satellite of `http4k-fanbelt` (core concepts such as `Feature`, `Tenancy`, `AppInfra`, `Node`, `Region`, `Page` in `fanbelt.md`). It exposes (as `api`) `http4k-testing-webdriver-datastar`, `http4k-testing-playwright`, `http4k-testing-tracerbullet`, time4k, JUnit 5 and Hamkrest.

## Testing at three levels with one contract

The module's example suite defines one behavioural contract (`GreetingContract`) and runs it against three drivers, so the same scenarios cover the domain, the emulated UI and a real browser:

```kotlin
interface GreetingDriver { fun visitor(name: String): Visitor }
interface Visitor { fun watches(); fun says(text: String): Verdict; fun clears(): Verdict; fun sees(): String?; fun leaves(); fun watchers(): Set<String> }

interface GreetingContract {
    val driver: GreetingDriver

    @Test fun `a greeting appears live for everyone watching`() {
        val ann = driver.visitor("ann"); val bob = driver.visitor("bob")
        bob.watches()
        assertThat(ann.says("hello"), equalTo(Accepted))
        eventually { assertThat(bob.sees(), equalTo("hello")) }
    }
    @Test fun `only whoever set the greeting can clear it`() {
        // ...
        assertThat(bob.clears(), refusedAs(Denied))
    }
}

class GreetingDomainTest : GreetingContract { override val driver = DomainGreetingDriver() }   // no HTTP
class GreetingUiTest : GreetingContract { override val driver = UiGreetingDriver() }           // emulated browser
// PlaywrightGreetingDriver                                                                       // real Chromium
```

## Verdict

`Verdict` is how an action turned out as a test sees it: `Accepted`, `Rejected(reasons)` (`Rejected("Say something")` or `Rejected(setOf(...))`), `Denied`, `Hidden`, `Unavailable` (the page never offered the action, e.g. no button).

- `Outcome<*>.asVerdict()` converts a feature outcome (`Changes` -> `Accepted`, `Rejected` -> `Rejected(errors.values)`, `Denied`, `Hidden`).
- UI drivers derive it from the response: HTTP 403 -> `Denied`, 404 -> `Hidden`, otherwise visible error texts -> `Rejected`, none -> `Accepted`.
- `refusedAs(Denied)` is a Hamkrest matcher matching `Denied` or `Unavailable`: a user whose button is not rendered counts as refused. Use it when either "not offered" or "refused" is a valid way to enforce a rule.

## eventually

```kotlin
fun <T> eventually(within: Duration = 5s, interval: Duration = 25ms, check: () -> T): T
```

Retries `check` until it stops throwing (any exception or `AssertionError`) and returns its value; rethrows the last failure at the deadline. JVM `Error`s other than `AssertionError` fail immediately. `untilAClosedTabIsNoticed` (6 s) is the window to use after a browser tab closes against a real clock.

```kotlin
eventually { assertThat(bob.sees(), equalTo("hello")) }
eventually(untilAClosedTabIsNoticed) { assertThat(bob.watchers(), equalTo(setOf("bob"))) }
```

## Emulated browser: asFanbeltWebDriver

Wraps an app's `HttpHandler` in a `DatastarWebDriver` (Selenium `WebDriver` that models datastar signals, `data-*` attributes and SSE patches; see `testing-webdriver-datastar.md`). It also holds each response until the scheduler's background work ran (`WaitForBackgroundWork`), so what the user sees matches a live server.

```kotlin
class UiGreetingDriver(events: Events = RecordingEvents()) : GreetingDriver {
    private val scheduler = TestScheduler()
    private val runtime = TestRuntime(scheduler).withEvents(events)
    private val infra = AppInfra(runtime)
    private val node = GreetingApp(runtime) { infra }.apply { start() }
    init { companies(infra, acme) }                       // create the tenant (fanbelt test fixture helper)

    override fun visitor(name: String): Visitor = object : Visitor {
        private val browser = ClientFilters.SetCookie(personCookie(PersonName.of(name)))
            .then(node.handler.toHttpHandler())
            .asFanbeltWebDriver(scheduler)               // plugins = listOf(...) for datastar plugins
        override fun says(text: String): Verdict {
            browser.get("http://localhost/acme/")
            browser.findElement(By.cssSelector("input.text")).run { clear(); sendKeys(text); submit() }
            return browser.verdictAt(By.cssSelector(".error"))   // reads last action status, else error texts
        }
        override fun leaves() { browser.close(); scheduler.runUntilIdle() }   // closing the driver closes its streams
    }
}
```

`WebElement.textAs(ValueFactory)`, `textAs<EnumType>()`, `attributeAs(name, factory)` and `attributeAs<EnumType>(name)` parse element text/attributes into value types or enums; they throw `IllegalArgumentException` if the value is refused and `IllegalStateException`/`checkNotNull` message "<tag> has no <attribute>" if the attribute is missing or empty.

## Real browser: Playwright

For a real Chromium against a real Jetty server. The scheduler must be pumped because there is no test thread advancing it:

```kotlin
class PlaywrightGreetingDriver : GreetingDriver, AutoCloseable {
    private val scheduler = TestScheduler(Instant.now())
    private val pump = scheduler.pumping()                                  // AutoCloseable; runs work on a daemon thread
    private val runtime = AppRuntime(clock = scheduler.clock, scheduler = scheduler)
    private val infra = AppInfra(runtime)
    private val server = GreetingApp(runtime) { infra }.asServer(Jetty(0)).start()
    private val playwright = Playwright.create()
    private val browser = Http4kBrowser(playwright.chromium().launch(), server.uri())
    // visitor: browser.newPage(personCookie(me)).apply { navigate("/acme/") }
}
```

Helpers (package `...testing.playwright`):

- `Http4kBrowser.newPage(cookie: Cookie): HttpPage` opens a page with the cookie set for the base URI.
- `page.posting { action }` runs an action that POSTs and returns once datastar has applied the response to the DOM (it waits on the `datastar-fetch` finished event, then an animation frame; fails after 5 s if no fetch finishes).
- `page.verdictAt(errorSelector) { action }` is `posting` plus a `Verdict` (403/404, then error texts).
- `page.navigates(errorSelector, to) { action }` for actions that redirect: `Accepted` if the URL changes to one ending in `to` within 1 s, else `Rejected` with the error texts.
- `Locator.textAs(factory)`, `textAs<Enum>()`, `attributeAs(...)` as for WebElement.

```kotlin
override fun says(text: String) = page.verdictAt(".error") {
    page.locator("input.text").fill(text)
    page.locator("input.text").press("Enter")
}
```

Playwright tests need browsers installed and a free port (implement `PortBasedTest`). After a tab closes, call `scheduler.noticeClosedTabs()` (advances time over a few keep-alives) and assert inside `eventually(untilAClosedTabIsNoticed)`.

## Domain level: TestTenant

Drives features for one tenant without HTTP. `TestTenant()` builds an app of its own with an in-memory storage and a `TestRuntime`; the tenant (`acme`) does not exist until a step creates it.

```kotlin
val tenant = TestTenant().apply { given(PlainTenancy.create) }            // or given(Boards.start, "p1") for the app's own creation
val tenant = TestTenant { storage }                                       // keep rows in storage you provide (InMemoryDocumentStorage)
val tenant = TestTenant(infra, TenantId.of("acme"))                       // attach to an existing AppInfra (needs a TestScheduler runtime)

tenant.execute(GreetingFeature.say, me, "hello")        // -> Verdict
tenant.given(GreetingFeature.say, me, "hello")          // setup: returns the result or fails if not accepted
tenant.create(creation) / delete(deletion)              // -> Verdict; given(creation, ...) -> Tenant
val greeting = tenant.read(GreetingFeature.greeting)?.text
val who = tenant.read(GreetingFeature.watching).keys    // presence state
val sub = tenant.open(GreetingFeature.arrive, me)       // a visit; sub.close() leaves
tenant.carry(presence, member, key, value)
tenant.tables { it<PinId, Pin>(PINS).page().items }     // read storage directly
tenant.runs(job)                                        // start jobs
tenant.tick(Duration.ofSeconds(5)); tenant.settle()
```

Every action settles the scheduler first. `read` also keeps a watch: if a state's value changes between reads without its topic being published (and it did not just become stale), the read throws `changed without being published`, catching missing `Changes.of(topic)` in operations.

## Infrastructure: TestRuntime, TestScheduler, InMemoryCluster

- `TestRuntime` is a deterministic `AppRuntime`: its `clock` comes from the `TestScheduler`, `random = Random(0)`, `events` is a `RecordingEvents`, `http` defaults to 501, OpenTelemetry is a no-op. Time moves only when you move it.
- `TestScheduler(start = Instant.EPOCH)`: `tick(by)` advances time running due work, `runUntilIdle()` runs everything due now, `pumping()` runs work on a thread for real servers, `noticeClosedTabs()`.
- `WaitForBackgroundWork(scheduler)` is a `Filter` that runs the scheduler after each response.
- `InMemoryCluster(runtime = TestRuntime(), storage = { InMemoryDocumentStorage() })` is several in-process nodes sharing storage, an `InMemoryBroker` backplane and in-memory presence:

```kotlin
val cluster = InMemoryCluster()
val infra = cluster.node()(cluster.runtime)          // call node() again for more nodes; they share storage/broker/presence
val node = Node(PolyHandler({ Response(OK) }), infra, orders.charge).apply { start() }
companies(infra, acme)
infra.scope(acme).execute(orders.checkout, "42")
cluster.tick(Duration.ZERO)                          // advances time and runs until idle
node.dies()                                          // close a node: its in-flight jobs are not re-run by it; a live node must finish them
cluster.tick(Duration.ofSeconds(5))
```

`InMemoryCluster { storage }` (a lambda) uses storage you hold, to assert on rows afterwards (`GivenStorageTest`).

## Marbles (visualisation)

`MarbleEvents` is an `Events` sink and JUnit 5 extension that turns Fanbelt trace events into a timeline: lanes for each actor's operation, topic, region and browser, one column per trace, in order. Glyphs: `✓` changes, `✗` rejected, `⊘` denied/hidden, `●` happened, `○` dropped (a redraw with no change, a patch not sent).

```kotlin
@ExtendWith(ApprovalTest::class)
class GreetingMarblesTest {
    @RegisterExtension val marbles = MarbleEvents()
    private val driver = UiGreetingDriver(events = marbles)          // pass it as the app's Events

    @Test fun `a greeting reaches everyone watching`(approver: Approver) {
        val ann = driver.visitor("ann"); val bob = driver.visitor("bob")
        listOf(ann, bob).forEach { it.watches() }
        marbles.alias(PersonName.of("ann"), "ann")                    // readable lane names; longest key replaced first
        marbles.record { ann.says("hello"); bob.says("   ") }         // only record the interesting part
        approver.assertApproved(HtmlMarbles.render("name", marbles.timeline()).content)
    }
}
```

ASCII output example (`AsciiMarbles`): `ann reserve @acme  -✓----------------`. By default it renders `AsciiMarbles` and `HtmlMarbles` into `build/reports/marbles` after each test and prints on failure (`reportingMode = OnFailure`); customise `renderers`, `persistence`, `namer`, `reporter`, `renderingMode`, `reportingMode`. Implement `MarbleRenderer { render(name, timeline): TraceRender }` for other formats. `Timeline.of(events, aliases)` can be built directly.

## Gotchas

- `TestTenant(infra)` requires the infra's runtime scheduler to be a `TestScheduler` (it errors otherwise).
- A tenant must exist before a step runs: `given(PlainTenancy.create)`, the app's creation, or `companies(infra, acme)` for infra-level tests.
- In emulated-browser tests nothing runs in the background unless the scheduler runs: use `asFanbeltWebDriver(scheduler)`, `tick`, or `runUntilIdle()`.
- Use `eventually` for cross-visitor effects; do not `Thread.sleep`.
- `eventually` retries any exception, which can hide real bugs behind a timeout: keep the lambda to the assertion only.
- Real-browser tests: `scheduler.pumping()` must be closed, and `TestScheduler.close()` is a no-op.
- Closing a WebDriver closes its SSE streams, but the server only drops presence after the scheduler runs (`scheduler.runUntilIdle()`/`noticeClosedTabs()`).
