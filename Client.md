[← Back to Index](Home)

Related: [Relation](Relation), [Multi-search](Multi-search), [DX](DX)

## SearchEngine::Client

A thin wrapper around the official `typesense` Ruby gem that provides single-search and federated multi-search. It enforces that cache knobs live in URL/common params (never in per-search bodies) and normalizes gem/network failures into `SearchEngine::Errors`.

### Usage

```ruby
client = SearchEngine::Client.new
client.search(collection: "products", params: { q: "milk", query_by: "name" }, url_opts: { use_cache: true })
client.multi_search(
  searches: [
    { collection: "products", q: "milk", query_by: "name", per_page: 5 },
    { collection: "brands",   q: "mil",  query_by: "name", per_page: 3 }
  ],
  url_opts: { use_cache: true, cache_ttl: 30 }
)

# Top-level convenience returning raw
SearchEngine.multi_search_raw(common: { query_by: SearchEngine.config.default_query_by }) do |m|
  m.add :products, Product.per(5)
  m.add :brands,   Brand.per(3)
end

# Clear server-side cache (Typesense `/operations/cache/clear`)
SearchEngine::Cache.clear
```

> Note: The default Typesense client connection timeout is 60 minutes, to avoid aborting long-running writes. You can override it, and you can introduce retry jitter by using a Range for `retries[:backoff]`. See [Configuration](Configuration#timeouts--retries).

Example override:

```ruby
SearchEngine.configure do |c|
  c.timeout_ms = 3_600_000
  c.retries = { attempts: 3, backoff: 10.0..60.0 }
end
```

### Cache management

- `SearchEngine::Cache.clear` issues a `POST /operations/cache/clear` via the client and returns the symbolized Typesense response. Call it after large imports or schema changes when you need fresh cached results immediately.
- Emits `search_engine.cache.clear` (see [Observability](Observability)) so subscribers/loggers capture cadence and duration; uses the injected client from `SearchEngine.config.client` when present.
- Reference: [Typesense cluster operations → Clear cache](https://typesense.org/docs/29.0/api/cluster-operations.html#clear-cache).

### Request flow

```mermaid
sequenceDiagram
  participant App
  participant SE as SearchEngine::Client
  participant TS as Typesense::Client
  participant API as Typesense HTTP API
  App->>SE: search(collection, params, url_opts)
  SE->>SE: validate & merge defaults
  SE->>TS: call search (URL/common cache params)
  TS->>API: POST /collections/:c/documents/search?use_cache&cache_ttl
  API-->>TS: 2xx JSON or non‑2xx
  TS-->>SE: normalized response or error
  alt success
    SE-->>App: parsed JSON
  else error
    SE-->>App: raise SearchEngine::Errors::*
  end
```

### URL/common params vs body

| Parameter   | Location    |
|-------------|-------------|
| `use_cache` | URL/Common  |
| `cache_ttl` | URL/Common  |
| `q`         | Body/Params |
| `query_by`  | Body/Params |
| `filter_by` | Body/Params |
| `per_page`  | Body/Params |

### Errors

Public errors are exposed via `SearchEngine::Errors`:

- `Timeout`: request exceeded timeout budget
- `Connection`: DNS/socket/TLS/connect failures
- `Api`: non‑2xx Typesense responses (carries `status` and `body`)
- `InvalidParams`: wrapper pre‑call validation problems

See `lib/search_engine/errors.rb` for details.

### Internals boundary

- `SearchEngine::Client::RequestBuilder` assembles concrete request shapes (HTTP method, path, body) from compiled params. It has no network concerns.
- `SearchEngine::Client::HttpAdapter` executes an assembled request using the injected `Typesense::Client`. It has no knowledge of Typesense domain semantics.
- These roles clarify responsibilities; there is no change to public behavior.

#### Troubleshooting

- **Timeout / Connection**: Check host/port/protocol and network reachability.
- **API errors**: Inspect `status` and server body. 4xx are not retried; 5xx/429 may be transient.

Backlinks: [Home](Home)

See [Observability](Observability) for emitted events and compact logging.
