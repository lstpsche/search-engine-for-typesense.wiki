[← Back to Index](Home)


Related: [Observability](Observability), [Field selection](<Field Selection>), [Troubleshooting → Joins](Troubleshooting#joins), [References & JOINs — Deep dive](References%20Joins%20Deep%20Dive)

Server‑side joins require lightweight association metadata declared on your model class. This page documents the model‑level DSL, the per‑class registry, how the relation compiles joined selections/filters/sorts, and the instrumentation emitted during compile. It also documents the client‑side fallback for shared‑key joins when a Typesense reference is unavailable.

See example: `examples/demo_shop/app/controllers/books_controller.rb`.

## Overview

- **Declare** associations on your model with `belongs_to :name`, `has_one :name`, and `has_many :name` (options: `collection:`, `local_key:`, `foreign_key:`; `async_ref:` for belongs_to).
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

Declare associations on your model using `belongs_to` / `belongs_to_many` / `has_one` / `has_many`:

```ruby
class SearchEngine::Book < SearchEngine::Base
  collection "books"
  attribute :id, :integer
  attribute :author_id, :string  # Reference fields must be :string or [:string]

  # Auto‑resolve keys for a one‑to‑one/one‑to‑many style link
  belongs_to :author

  # For outgoing has‑style links (deterministic)
  has_many :orders, foreign_key: :book_id
end
```

- `name` (Symbol/String): logical association name.
- `collection` (Symbol/String): target Typesense collection name (auto‑resolved from `name`).
- `local_key` (Symbol/String): local attribute used as the join key (auto‑resolved; overrideable).
- `foreign_key` (Symbol/String): foreign key in the target collection (auto‑resolved; overrideable).
- `async_ref` (Boolean, belongs_to / belongs_to_many only): mark the reference asynchronous in schema.

### Declaring references

When declaring a `belongs_to` or `belongs_to_many` association, the `local_key` attribute must be declared with type `:string` or `[:string]` in your model. Typesense requires reference fields to be strings, and the schema compiler validates this during compilation.

```ruby
class SearchEngine::Order < SearchEngine::Base
  collection :orders

  # Reference fields must be :string or [:string]
  attribute :customer_id, :string
  attribute :product_ids, [:string]  # Array of references

  belongs_to :customer, local_key: :customer_id
  belongs_to_many :products, local_key: :product_ids
end
```

If you declare a reference field with a different type (e.g., `:integer`), schema compilation will raise an error with guidance to update the attribute declaration.

### Auto‑resolution rules

- `belongs_to` / `belongs_to_many` (association‑name based):
  - `collection`: plural of the first argument
  - `local_key`: `singular(name)_ids` when the argument is plural; else `singular(name)_id`
  - `foreign_key`: `singular(name)_id`
- `has_one` (deterministic):
  - `collection`: plural of the first argument
  - `local_key`: `<current_singular>_id`
  - `foreign_key`: `<current_singular>_id`
- `has_many` (deterministic):
  - `collection`: plural of the first argument
  - `local_key`: `<current_singular>_id`
  - `foreign_key`: `<current_singular>_ids`

Override defaults with explicit `collection:`, `local_key:`, or `foreign_key:`.

## Instance association readers (AR-like hop)

Declaring `belongs_to`, `belongs_to_many`, `has_one`, or `has_many` also defines an instance method with the same name that resolves referenced records using the join config.

Example:

```ruby
module SearchEngine
  class Author < Base
    collection :authors
    attribute :author_id, :integer
    attribute :category_id, :integer, optional: true

    belongs_to :category
    has_many :reviews, foreign_key: :author_ids
  end
end

module SearchEngine
  class Category < Base
    collection :categories
    attribute :category_id, :integer

    has_many :authors, foreign_key: :category_id
    has_many :reviews
  end
end

module SearchEngine
  class Review < Base
    collection :reviews
    identify_by :review_id
    attribute :book_id, :string  # Reference fields must be :string
    attribute :author_ids, [:string], empty_filtering: true  # Array references must be [:string]
    attribute :category_ids, [:string], empty_filtering: true

    belongs_to :authors, async_ref: true
    belongs_to :categories, async_ref: true
  end
end

author = SearchEngine::Author.take
author.category
# => #<SearchEngine::Category ...> or nil

author.reviews
# => #<SearchEngine::Relation [...]]> (chainable)

author.reviews.where(published: true)
# => #<SearchEngine::Relation [...]]>
```

Behavior:

- belongs_to (singular name): returns a single record via `find_by(foreign_key: local_value)`; returns nil when local value is nil.
- belongs_to (plural or when local value is an Array): returns a `Relation` scoped with `where(foreign_key: local_array)`; empty array yields an empty relation.
- has_one (any name): returns a single record via `find_by(foreign_key: local_value)`; returns nil when local value is nil.
- has_many (any name): always returns a `Relation` scoped with `where(foreign_key: local_value)`; nil local value yields an empty relation.
- belongs_to_many (any name): always returns a `Relation` scoped with `where(foreign_key: local_value)`; nil local value yields an empty relation. Use for shared-key one‑to‑many joins.

Notes:

- Methods are defined at declaration time; resolution uses the per‑class `join_for(:name)` and `SearchEngine.collection_for(cfg[:collection])`.
- Returned `Relation` is fully chainable (`where`, `order`, `joins`, etc.).
- Asynchronous belongs_to (`async_ref: true`) works the same; if the referenced target is missing, the singular call returns nil.

Backlinks: [Models](Models) · [Relation](Relation)

### Shared‑key example (generic)

```ruby
module SearchEngine
  class Order < Base
    collection :orders
    attribute :order_id, :integer

    # one order → many shipments via shared order_id
    belongs_to_many :shipments, local_key: :order_id, foreign_key: :order_id
  end
end

module SearchEngine
  class Shipment < Base
    collection :shipments
    attribute :order_id, :integer

    # reverse hop: many shipments → one order
    has_one :order, local_key: :order_id, foreign_key: :order_id
  end
end

# Filtering by a joined field
SearchEngine::Order
  .joins(:shipments)
  .where(shipments: { carrier: 'UPS' })
```

### Client‑side fallback for shared‑key joins

When Typesense lacks a suitable reference for a declared join (common for shared‑key many‑to‑many semantics, or when the target key is not unique), the engine transparently falls back to a two‑step client‑side rewrite during hydration:

1. Pre‑query the joined collection to fetch the set of foreign key values that satisfy the joined predicates.
2. Rewrite the base relation to `IN(local_key, <keys>)` and retry as a single collection search.

This preserves the developer experience of a single‑hop join while avoiding extra technical collections.

Supported (v1):
- `where` on joined fields with Eq/In (AND‑combined)
- Multiple joined associations (AND semantics across assocs)

Not supported in fallback (errors raised):
- Sorting by joined fields
- Selecting nested joined fields in the same relation
- OR with joined predicates, ranges or negations on joined fields

Auto‑inference of join keys:
- Keys are taken from explicit `local_key`/`foreign_key` when provided.
- Otherwise, the resolver infers a single shared attribute between base and target, preferring names ending with `_id`. Ambiguity raises `InvalidJoinConfig` with candidates.

Example (generic):

```ruby
class SearchEngine::Enrollment < SearchEngine::Base
  collection :enrollments
  attribute :student_id, :integer
  attribute :course_id, :integer
end

class SearchEngine::Student < SearchEngine::Base
  collection :students
  attribute :student_id, :integer
  belongs_to_many :enrollments, local_key: :student_id, foreign_key: :student_id
end

class SearchEngine::Course < SearchEngine::Base
  collection :courses
  attribute :course_id, :integer
  has_many :enrollments, foreign_key: :course_id
end

# Filter students by a joined field on enrollments (fallback engages if no Typesense reference)
SearchEngine::Student
  .joins(:enrollments)
  .where(enrollments: { course_id: 42 })
```

Note on quoting and type coercion:

- Joined-field values are coerced using the target model’s attribute types. If a joined field is typed as `:string`, numeric inputs are converted to strings and quoted in `filter_by` (e.g., `$calculated_products(store_id:="1070")`). This ensures Typesense matches on the correct type and improves fallback pre-query accuracy.

### Reference‑less joins: preflight fallback

When the base collection’s join key references a different collection than the one you’re filtering on (e.g., `orders.order_id → customers.id`, but your join is to `shipments.order_id`), Typesense cannot resolve `$shipments(...)` on the server. The engine now detects this case before sending the request and automatically applies the client‑side fallback:

1. Inspect compiled schema for a field‑level `reference` matching the association’s `{ collection }.{ foreign_key }`.
2. If missing, pre‑query the joined collection with the inner predicates, collect matching `{ foreign_key }` values.
3. Rewrite the base relation to `IN(local_key, <keys>)` and execute as a single search.

Effects and guarantees:

- Applies across materializers: `.to_a`, `.count`, `.exists?`, `.find_by`, `.ids`, `.pluck`, and console preview.
- Supports `Eq`/`In` on joined fields (AND‑combined). OR/ranges/negations on joined fields are rejected.
- Selecting nested joined fields or sorting by joined fields is not supported in fallback.
- Ordering can differ between preview and full materialization without an explicit sort; add a deterministic `order(...)` to stabilize.

Observability:

- Emits `search_engine.joins.client_side_fallback` when fallback is engaged.

Troubleshooting fallback:

- “No reference field found”: fallback engages automatically if `.joins(...)` is present.
- “Sorting by joined fields is not supported”: move sorting to base fields or post‑process results.
- “Selecting joined fields is not supported”: fetch base results, then load related records via instance readers.
- “Ambiguous join keys”: specify `local_key:`/`foreign_key:` explicitly on the association.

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

- **Unknown association**: Declare it on the model via `belongs_to :name`, `has_one :name`, or `has_many :name`.
- **Join not applied**: Chain `.joins(:assoc)` before filtering/sorting/selecting nested fields.
- **Unknown joined field**: Verify the target collection’s attributes and spelling; suggestions may be provided.
- **Multi‑hop path**: Only `$assoc.field` is supported. Denormalize deeper paths first.

### Migration note

Legacy `has` has been removed and will raise an error. Replace usages with `has_one` or `has_many` explicitly.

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
class SearchEngine::Review < SearchEngine::Base
  collection :reviews
  attribute :review_id, :string

  belongs_to :book, async_ref: true
  # Example reference: "books.book_id;async" (exact key depends on auto‑resolution/overrides)
end
```
Use asynchronous references when ingestion order cannot be guaranteed.
