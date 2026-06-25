# Pool

`IPool<TPoolItem>` is a thread-safe object pool for expensive-to-create, reusable instances — connections, clients, sockets. It hands items out under a lease, takes them back on release, and caps how many exist at once. That cap is a hard ceiling, so the pool doubles as a concurrency throttle. When you want pooled reuse without that ceiling, the [unbounded pool](Unbounded-Pools) variant never blocks a lease.

Pool ships as the [`MSL.Pool`](https://www.nuget.org/packages/MSL.Pool/) NuGet package and targets .NET 10.

## Where to go next

- New to Pool? Install it and lease your first item — start with [Installation](Installation), then the [Quickstart](Quickstart).
- Building against it? The guides walk through each capability: [Leasing and releasing](Leasing-and-Releasing), [Item factories](Item-Factories), [Preparation strategies](Preparation-Strategies), [Named pools](Named-Pools), [Unbounded pools](Unbounded-Pools), and an end-to-end [SMTP connection pool](SMTP-Connection-Pool) recipe. Read [Avoiding footguns](Avoiding-Footguns) before you ship.
- Looking something up? The reference covers the [IPool API](IPool-API), [Pool options](Pool-Options), [Dependency injection](Dependency-Injection) extensions, and [Metrics](Metrics).
- Curious how it works inside? [How leasing works](How-Leasing-Works) traces a single lease; [The capacity gate](The-Capacity-Gate) explains the `SemaphoreSlim` design.

## When to reach for Pool

Reach for Pool when an object is expensive to create and safe to reuse, and you want a hard ceiling on how many exist at once:

- Connection pools — SMTP, database, or any long-lived network connection
- Clients that hold a socket or session and cost real time to construct
- Bounded concurrency — `MaxSize` caps concurrent leases, so the pool throttles load
- Items that idle out — a connection the server drops after inactivity, re-checked on each lease

Skip Pool when the object is cheap to construct — allocate it directly. For stateless reset-and-reuse objects with no async readiness step, [`Microsoft.Extensions.ObjectPool`](https://learn.microsoft.com/aspnet/core/performance/objectpool) is lighter. For `HttpClient`, use `IHttpClientFactory`.
