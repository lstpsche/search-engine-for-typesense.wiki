[← Back to Index](Home)

Related: [Relation](Relation), [Materializers](Materializers)

## Models and the Collection Registry

**SearchEngine** provides a minimal model layer to prepare for future hydration of Typesense documents into Ruby objects. A thread-safe registry maps Typesense collection names to model classes.

- **Registry**: `SearchEngine.register_collection!(name, klass)` and `SearchEngine.collection_for(name)`
- **Base class**: `SearchEngine::Base` with `collection` and `attribute` macros

### Declare a model

```ruby
class SearchEngine::Product < SearchEngine::Base
  collection :products

  # id is reserved and is not declared via `attribute`
  attribute :name, :string
end
```

### Lookup

```ruby
SearchEngine.collection_for(:products)
#=> SearchEngine::Product
```

### Errors

- Unknown collection: raises `ArgumentError` with a helpful message
- Duplicate registration: re-registering the same mapping is a no‑op; attempting to map a collection to a different class raises `ArgumentError`

### Document identity (identify_by)

Every Typesense document must include a unique String `id`. The gem computes this automatically per record and injects it during indexing.

- Default: `record.id.to_s`
- Override with `identify_by`:

```ruby
class SearchEngine::Product < SearchEngine::Base
  collection :products

  # Use a method name on the source record
  identify_by :uuid

  # or a custom proc
  # identify_by ->(r) { "#{r.shop_id}-#{r.id}" }

  index do
    source :active_record, model: ::Product
    map do |r|
      { name: r.name } # any provided :id here will be ignored
    end
  end
end
```

Rules and behavior:

- `attribute :id, ...` is invalid and raises. Use `identify_by`.
- Any `id` returned from `index -> map` is ignored.
- Inspect output renders `id` first regardless of whether it was declared.

### Inheritance

Attributes declared in a parent class are inherited by subclasses. A subclass may override an attribute by redeclaring it:

```ruby
class SearchEngine::Item < SearchEngine::Base
  attribute :name, :string
end

class SearchEngine::Book < SearchEngine::Item
  attribute :name, :text # overrides only for Book
end
```

### Flow (registry lookup)

```mermaid
flowchart LR
  A[Collection name] --> B[SearchEngine registry]
  B -->|hit| C[Model class]
  B -->|miss| D[[Error: Unregistered collection]]
  C --> E[Future: hydration from Typesense document]
```

See also: [Materializers](Materializers).

### Thread-safety and reload-friendliness

The collection registry uses a copy-on-write Hash guarded by a small Mutex. Reads are lock-free and writes are atomic, which makes it safe under concurrency and friendly to Rails code reloading in development.

See also: [Relation](Relation).
