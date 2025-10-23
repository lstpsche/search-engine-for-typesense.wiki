[← Back to Index](Home)


Related: [Observability](Observability), [Field selection](<Field Selection>), [Troubleshooting → Joins](Troubleshooting#joins), [References & JOINs — Deep dive](References%20Joins%20Deep%20Dive)

Server‑side joins require lightweight association metadata declared on your model class. This page documents the model‑level DSL, the per‑class registry, how the relation compiles joined selections/filters/sorts, and the instrumentation emitted during compile.

See example: `examples/demo_shop/app/controllers/books_controller.rb`.

## Overview

- **Declare** associations on your model with `belongs_to :name` and `has :name` (options: `collection:`, `local_key:`, `foreign_key:`; `async_ref:` for belongs_to).
- **Select** joins in queries with `Relation#joins(*assocs)`; names validated against the model’s registry.
- **Use** nested include fields for joined collections; `where`/`order` can target joined fields using `$assoc.field`.
- **Observe** compile‑time summaries via `search_engine.joins.compile` without exposing raw literals.

```mermaid
flowchart LR
  subgraph Relation state
    A[".joins(:authors)"] --> B["select_nested (include_fields)"]
    A --> C["ast (where)"]
    A --> D[orders]
  end
  B & C & D --> E[Compiler]
  E --> F["include_fields/filter_by/sort_by"]
  E --> G["_join context"]
```

## DSL

Declare associations on your model using `belongs_to` / `has`:

```ruby
class SearchEngine::Book < SearchEngine::Base
  collection "books"
  attribute :id, :integer
  attribute :author_id, :integer

  # Auto‑resolve keys for a one‑to‑one/one‑to‑many style link
  belongs_to :author

  # For outgoing has‑style links; default foreign_key would be :book_ids for plural arg
  has :orders, foreign_key: :book_id
end
```

- `name` (Symbol/String): logical association name.
- `collection` (Symbol/String): target Typesense collection name (auto‑resolved from `name`).
- `local_key` (Symbol/String): local attribute used as the join key (auto‑resolved; overrideable).
- `foreign_key` (Symbol/String): foreign key in the target collection (auto‑resolved; overrideable).
- `async_ref` (Boolean, belongs_to only): mark the reference asynchronous in schema.

### Auto‑resolution rules

- `belongs_to` (association‑name based):
  - `collection`: plural of the first argument
  - `local_key`: `singular(name)_ids` when the argument is plural; else `singular(name)_id`
  - `foreign_key`: `singular(name)_id`
- `has` (unchanged):
  - `collection`: plural of the first argument
  - `local_key`: `<current_singular>_id`
  - `foreign_key`: `<current_singular>_ids` when the argument is plural; else `<current_singular>_id`

Override defaults with explicit `collection:`, `local_key:`, or `foreign_key:`.

## Instance association readers (AR-like hop)

Declaring `belongs_to` or `has` also defines an instance method with the same name that resolves referenced records using the join config.

Example:

```ruby
module SearchEngine
  class Promotion < Base
    collection :promotions
    attribute :promotion_id, :integer
    attribute :promotion_label_id, :integer, optional: true

    belongs_to :promotion_label
    has :calculated_products, foreign_key: :promotion_ids
  end
end

module SearchEngine
  class PromotionLabel < Base
    collection :promotion_labels
    attribute :promotion_label_id, :integer

    has :promotions, foreign_key: :promotion_label_id
    has :calculated_products
  end
end

module SearchEngine
  class CalculatedProduct < Base
    collection :calculated_products
    identify_by :typesense_id
    attribute :product_id, :integer
    attribute :promotion_ids, [:integer], empty_filtering: true
    attribute :promotion_label_ids, [:integer], empty_filtering: true

    belongs_to :promotions, async_ref: true
    belongs_to :promotion_labels, async_ref: true
  end
end

promotion = SearchEngine::Promotion.take
promotion.promotion_label
# => #<SearchEngine::PromotionLabel ...> or nil

promotion.calculated_products
# => #<SearchEngine::Relation [...]> (chainable)

promotion.calculated_products.where(available: true)
# => #<SearchEngine::Relation [...]>
```

Behavior:

- belongs_to (singular name): returns a single record via `find_by(foreign_key: local_value)`; returns nil when local value is nil.
- belongs_to (plural or when local value is an Array): returns a `Relation` scoped with `where(foreign_key: local_array)`; empty array yields an empty relation.
- has (any name): always returns a `Relation` scoped with `where(foreign_key: local_value)`; nil local value yields an empty relation.
- If the target model declares the `foreign_key` as an array attribute, a scalar local value is wrapped into an Array so that IN‑semantics apply.

Notes:

- Methods are defined at declaration time; resolution uses the per‑class `join_for(:name)` and `SearchEngine.collection_for(cfg[:collection])`.
- Returned `Relation` is fully chainable (`where`, `order`, `joins`, etc.).
- Asynchronous belongs_to (`async_ref: true`) works the same; if the referenced target is missing, the singular call returns nil.

Backlinks: [Models](Models) · [Relation](Relation)

## Registry and Read APIs

- `joins_config` returns a frozen mapping `{ name(Symbol) => JoinConfig(Hash) }`.
- `join_for(name)` returns a single normalized config or raises `SearchEngine::Errors::UnknownJoin` with suggestions.

The registry is per‑class, immutable to callers, and uses copy‑on‑write for safe updates. Subclasses inherit parent declarations and may add new ones; duplicate names raise.

## Relation Usage

Use `Relation#joins(*assocs)` to select join associations on a query. Names are validated against the model’s `joins_config` and stored in the relation’s immutable state in the order provided. Multiple calls append:

```ruby
SearchEngine::Book
  .joins(:authors, :orders)
  .where(authors: { last_name: "Rowling" })
  .where(orders: { total_price: 12.34 })
  .order(authors: { last_name: :asc })
```

```mermaid
flowchart LR
  R[Relation] -- "joins(:authors)" --> S["State joins=[authors]"]
  S -- "joins(:orders)" --> S2["joins=[authors, orders]"]
```

- `joins` accepts symbols/strings; inputs are normalized to symbols.
- Unknown names raise `SearchEngine::Errors::UnknownJoin` with an actionable message that lists available associations.
- Order is preserved and duplicates are not deduped by default; explicit chaining is honored.
- For debugging, `rel.joins_list` returns the frozen array of association names in state.

Backlinks: [← Back to Index](Home) · [Relation](Relation) · [Compiler](Compiler) · [Observability](Observability#observability) · [Field Selection](<Field Selection>)

## Filtering and Ordering on Joined Fields

With joins applied, you can reference joined collection fields in `where` and `order` using nested hashes. Joined left‑hand‑sides render as `$assoc.field`.

| Input (Ruby) | Compiled filter_by | Compiled sort_by |
| --- | --- | --- |
| `where(authors: { last_name: "Rowling" })` | `$authors.last_name:="Rowling"` | – |
| `where(orders: { total_price: 12.34 })` | `$orders.total_price:=12.34` | – |
| `order(authors: { last_name: :asc })` | – | `$authors.last_name:asc` |
| `order("$authors.last_name:asc")` | – | `$authors.last_name:asc` |

Notes:

- Base fields continue to work unchanged (e.g., `where(active: true)`).
- Mixed base and joined predicates interleave as usual; the compiler preserves grouping semantics.
- Raw `order` strings are accepted as‑is; ensure you supply valid Typesense fragments.

### AST Path Diagram

The parser produces a normal predicate node with a joined field path for the LHS. The compiler renders it verbatim.

```mermaid
flowchart TD
  A[Hash input] -->|"{ authors: { last_name: 'Rowling' } }"| P[Parser]
  P -->|"LHS '$authors.last_name'"| N[AST::Eq]
  N --> C[Compiler]
  C -->|filter_by| F["$authors.last_name:='Rowling'"]
```

## Association Table Pattern

Render declared joins for a model to reason about relationships:

| Name    | Target collection | Local key   | Foreign key | Notes |
|---------|-------------------|-------------|-------------|-------|
| authors | authors           | author_id   | id          | one‑to‑many by author_id |
| orders  | orders            | id          | book_id     | order items linked to book |

## Mermaid Overview

```mermaid
flowchart LR
  subgraph Collections
    B[books]
    A[authors]
    O[orders]
  end

  B -- author_id = id --> A
  B -- id = book_id --> O
```

## Guardrails & errors

Backlinks: [← Back to Index](Home) · [Relation](Relation) · [Compiler](Compiler)

Misuse scenarios are validated early with actionable errors and suggestions:

- Unknown association on model → `SearchEngine::Errors::InvalidJoin` with guidance and suggestions.
- Incomplete association config (missing `local_key`/`foreign_key`) → `SearchEngine::Errors::InvalidJoinConfig`.
- Using joined fields without calling `.joins(:assoc)` → `SearchEngine::Errors::JoinNotApplied`.
- Unknown field within the joined collection → `SearchEngine::Errors::UnknownJoinField` (best‑effort; skipped if target model is unavailable).
- Multi‑hop paths (e.g. `$authors.publisher.name`) → `SearchEngine::Errors::UnsupportedJoinNesting`.
- Duplicate selections/orders are deduped; first mention wins.

### Troubleshooting

- **Unknown association**: Declare it on the model via `belongs_to :name` or `has :name`.
- **Join not applied**: Chain `.joins(:assoc)` before filtering/sorting/selecting nested fields.
- **Unknown joined field**: Verify the target collection’s attributes and spelling; suggestions may be provided.
- **Multi‑hop path**: Only `$assoc.field` is supported. Denormalize deeper paths first.

Backlinks: [README](https://github.com/lstpsche/search-engine-for-typesense#readme), [Field Selection](<Field Selection>)

## Nested field selection for joined collections

Backlinks: [← Back to Index](Home) · [Relation](Relation) · [Field Selection](<Field Selection>)

You can select fields from joined collections using a nested Ruby shape. These compile to Typesense `include_fields` with `$assoc(field,...)` segments.

```ruby
# Full relation example
SearchEngine::Book
  .joins(:authors)
  .include_fields(:id, :title, authors: [:first_name, :last_name])
```

Compiles to:

```
$authors(first_name,last_name),id,title
```

- **Input types**: mix base fields (`:id, "title"`) and nested hashes (`authors: [:first_name, :last_name]`).
- **Merging**: multiple calls merge and dedupe. First mention wins ordering; later calls append only new fields.

```ruby
# Merged across calls
SearchEngine::Book
  .include_fields(:id, authors: [:a])
  .include_fields(:title, authors: [:b, :a])
# => "$authors(a,b),id,title"
```

- **Ordering policy**: nested `$assoc(...)` segments are emitted first in association first-mention order, then base fields.
- **Validation**: association keys are validated against `klass.joins_config` (`UnknownJoin` on typos). Calling `.joins(:assoc)` before selecting nested fields is recommended; the compiler will still emit `$assoc(...)` even if `joins` wasn't chained yet.

### End-to-end example with filters and sort

```ruby
rel = SearchEngine::Book
  .joins(:authors)
  .include_fields(authors: [:first_name])
  .where(authors: { last_name: "Rowling" })
  .order(authors: { last_name: :asc })
rel.to_typesense_params
# => { q: "*", query_by: "name, description", include_fields: "$authors(first_name)", filter_by: "$authors.last_name:="Rowling"", sort_by: "$authors.last_name:asc" }
```

Internals: the returned params also include a reserved `:_join` key with join context for downstream components. See [Compiler](Compiler) for the exact shape.

See also: [Compiler](Compiler).

---

## Instrumentation

Backlinks: [Observability](Observability) · [Compiler](Compiler)

A compile‑time event is emitted per relation compile to summarize JOIN usage.

- **Event**: `search_engine.joins.compile`
- **Payload keys** (nil/empty omitted):
  - `collection` — fully‑qualified class name (e.g., `SearchEngine::Book`)
  - `join_count` — integer number of associations referenced
  - `assocs` — ordered short array of association names
  - `used_in` — `{ include: [...], filter: [...], sort: [...] }` with association names
  - `include_len` — character length of compiled include string
  - `filter_len` — length of `filter_by`
  - `sort_len` — length of `sort_by`
  - `duration_ms` — compile duration
  - `has_joins` — boolean

No raw filters or string literal values are included.

---

## Asynchronous references (belongs_to)

`async_ref: true` on `belongs_to` encodes the field‑level reference as `"<collection>.<foreign_key>;async"` in the compiled schema. Typesense will accept the document even when the referenced target document is not yet present, resolving the link once it becomes available.

```ruby
class SearchEngine::Promotion < SearchEngine::Base
  collection :promotions
  attribute :promotion_id, :string

  belongs_to :product, async_ref: true
  # Example reference: "products.product_id;async" (exact key depends on auto‑resolution/overrides)
end
```
Use asynchronous references when ingestion order cannot be guaranteed.
