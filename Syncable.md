[← Back to Index](Home)

Related: [Models](Models), [Indexer](Indexer), [Deletion](Deletion), [Client](Client)

## Syncable (ActiveRecord Concern)

Keep a Typesense collection in sync with your ActiveRecord model. When enabled, the concern upserts on create/update and deletes on destroy, so your Typesense documents mirror your database rows.

### Quick start

```ruby
class Product < ApplicationRecord
  include SearchEngine::Syncable
  # Defaults: on: %i[create update destroy], collection: :products
  search_engine_syncable
end
```

Or with explicit options:

```ruby
class Order < ApplicationRecord
  include SearchEngine::Syncable
  search_engine_syncable collection: :orders, on: %w[create destroy]
end
```

### Defaults and validation

- **collection**: inferred from model name (snake_case plural, e.g., `Product` → "products").
  - Accepted when either:
    - a physical Typesense collection exists, or
    - a `SearchEngine::<Model>` is registered for that name (see [Models](Models)).
  - If neither exists, an error is raised with guidance.
- **on**: `[:create, :update, :destroy]` by default.
  - Accepts a single symbol/string or an array of symbols/strings; case-insensitive.

### What the concern does

- Registers callbacks on your AR model (installed once per class reload):
  - `after_create` → upsert document
  - `after_update` → upsert document
  - `after_destroy` → delete document
- Upserts are executed via your SearchEngine model: `SearchEngine::<Model>.upsert(record: ...)` using your mapping (see [Indexer](Indexer) and [Models](Models)).
- Deletes call `Client#delete_document` by id. If a SearchEngine model is available, its `identify_by` strategy is used; otherwise, it falls back to `record.id`.
- The target collection is resolved at runtime using alias → physical mapping when present (see [Schema](Schema)).

```mermaid
sequenceDiagram
  participant AR as ActiveRecord
  participant SE as SearchEngine::<Model>
  participant TS as Typesense

  AR->>AR: after_create/after_update
  AR->>SE: upsert(record)
  SE->>TS: POST /collections/:into/documents/import (action=upsert)

  AR->>AR: after_destroy
  AR->>TS: DELETE /collections/:into/documents/:id
```

### Instance helpers

- `record.search_engine_record` → fetch the associated Typesense document as a hydrated `SearchEngine::<Model>` instance.
  - Uses the SearchEngine model’s `identify_by` to compute id; falls back to `record.id`.
  - Returns `nil` when the model mapping is unavailable or the document is missing.

```ruby
doc = Product.first.search_engine_record
# => #<SearchEngine::Product ...> or nil
```

- `record.sync_search_engine_record` → map and upsert this ActiveRecord instance to the collection.
  - Returns `1` when upserted, `0` on error; logs failures under `search_engine_syncable`.

```ruby
Product.first.sync_search_engine_record
# => 1
```

### Requirements and limitations

- For **create/update** actions, a `SearchEngine::<Model>` must exist and define a mapping (so the AR record can be transformed to a document). Without it, configuration raises.
- For **destroy**-only setups, the concern can work against an existing physical collection (id is computed from the record when possible).

### Error handling

- Callback errors are logged and swallowed to avoid interrupting AR lifecycle callbacks.
- Monitor your logs for `search_engine_syncable` warnings/errors.
- If you prefer strict behavior (raise on failure), open an issue or implement a local wrapper that re-raises.

### Callbacks timing: after_* vs after_commit

- The concern uses `after_create/after_update/after_destroy` by default for immediacy.
- If your app requires Typesense writes only after the DB transaction commits, consider switching to `after_commit` equivalents in your app (be mindful of bulk/transaction semantics). The mapping/upsert/delete calls shown here are safe to use from `after_commit` hooks as well.

### Troubleshooting

- "Unknown collection": ensure a Typesense collection exists or define a `SearchEngine::<Model>` with `collection "name"`.
- "Upsert skipped: no SearchEngine model": create a SearchEngine model and mapping for the collection; see [Models](Models) and [Indexer](Indexer).
- "Cannot delete without id": ensure your SearchEngine model defines `identify_by` (or that the AR record’s `id` is usable).

### Reference

- Upserting helpers: [Upsert](Upsert)
- Deletion helpers: [Deletion](Deletion)
- Client wrapper: [Client](Client)


