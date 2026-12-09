---
module: http4k-fanbelt-redis
license: Apache-2.0
---

# http4k-fanbelt-redis Reference

Redis support for Fanbelt, using Lettuce: a pub/sub backplane `Transport` (so nodes learn which topics changed) and a shared `PresenceBackend`. A satellite of `http4k-fanbelt` (core, `AppInfra`, presence concepts in `fanbelt.md`). Storage is not provided here: use a SQL module for documents.

## Construction

Both classes have two constructors: from a `Uri` (the class creates and shuts down its own `RedisClient`) or from an existing Lettuce `RedisClient` (borrowed, never shut down by Fanbelt).

```kotlin
val transport = RedisTransport(Uri.of("redis://localhost:6379"))                      // owned client
val transport = RedisTransport(client, ChannelName.default)                           // borrowed client

val presence = RedisPresenceBackend(Uri.of("redis://localhost:6379"), KeyPrefix.of("myapp:presence"))
val presence = RedisPresenceBackend(client)                                           // KeyPrefix.default = "fanbelt:presence"
```

Wire into the app's infrastructure (see `fanbelt.md`):

```kotlin
val node = AppInfra(AppRuntime(), transport = RedisTransport(Uri.of(redisUrl))).apply { start() }
```

Closing `AppInfra` closes the transport; a borrowed client stays usable (`client.connect().use { it.sync().ping() }` still returns `PONG`).

## RedisTransport

- Channels are `"<channel>:<interest>"`; `interested(Interest)` subscribes and `uninterested` unsubscribes. A node therefore only receives a tenant's changes while it has watchers there (`RedisBackplaneTest`).
- Messages carry `"<node uuid> <topic>"`; a node ignores its own sends.
- Subscribing waits up to 1 second; if Redis does not answer it emits `BackplaneSubscribeDelayed(interest)` and carries on rather than blocking.
- Connection loss emits `BackplaneDisconnected`; Lettuce reconnects and the transport calls `reconnected()`.
- `send` before `start` fails with "RedisTransport not started".

## RedisPresenceBackend

Presence is stored in Redis shared by every node:

- a sorted set per topic (`<prefix>:<topic>`) scoring each `connectionId|member` entry by its expiry in epoch millis;
- a hash per topic (`<prefix>:values:<topic>`) for the value a member carries;
- a set (`<prefix>:keys`) indexing topics for sweeping.

`join` renews entries (pipelined), `leave` removes one, `set` writes a carried value only if the member is currently live (returns whether it did), `present(topic|topics, now)` reads unexpired members with their values, and `sweep(now)` removes expired entries and returns the topics that changed. Reads skip expired entries, so a skipped sweep only delays the redraw.

Sweeping is coordinated: `SET <prefix>:sweeping 1 NX PX <window>` (default window 5 s), so nodes sharing a prefix sweep once per window between them; a node that loses the race returns an empty set (`RedisPresenceBackendTest`).

## Testing

Tests use a Testcontainers `redis:7-alpine` and share a `redisUrl` fixture:

```kotlin
val redisUrl: String by lazy {
    val redis = GenericContainer<Nothing>("redis:7-alpine"); redis.addExposedPort(6379); redis.start()
    "redis://${redis.host}:${redis.getMappedPort(6379)}"
}

class RedisTransportTest : TransportContract() {
    override fun transport() = RedisTransport(Uri.of(redisUrl))
    override fun dropConnections() { /* client.connect().use { it.sync().clientKill(KillArgs.Builder.typePubsub()) } */ }
}

class RedisPresenceBackendTest : PresenceBackendContract() {
    override fun backend() = RedisPresenceBackend(Uri.of(redisUrl), KeyPrefix.of("presence-${UUID.randomUUID()}"))
}
```

Extend `TransportContract` / `PresenceBackendContract` (from `http4k-fanbelt` test fixtures) for conformance. A unique `KeyPrefix` per test isolates keys. Use `eventually { }` from `fanbelt-testing.md` to await pub/sub delivery; `RedisOutageTest` pauses the container to simulate an outage. For non-Docker tests use `InMemoryCluster` (`fanbelt-testing.md`). Docker is required.

## Gotchas

- `RedisPresenceBackend.start()` must be called before use (it creates the connection), and `close()` when done; it is a lifecycle component, so check `fanbelt.md` for whether your wiring starts it for you. Tests that construct one directly must call both.
- Pick a distinct `KeyPrefix` per app when sharing a Redis (`KeyPrefix` is a non-blank string value).
- Presence calls time out after 1 second per command (`waited()`), throwing on a stalled Redis.
- Passing your own `RedisClient` means you shut it down.
- Use the same `ChannelName` on every node of one app.
