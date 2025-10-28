[← Back to Index](Home)


Quick reference for common issues. Each section links to deeper docs.

Related: [Observability](Observability), [CLI](CLI), [Testing](Testing)

## Joins

- Missing or invalid association name
  - Ensure you declared it on the model with `belongs_to :name` or `has :name`
  - See [Joins → DSL](Joins#dsl)
- Joined fields not appearing in selection
  - Use nested include fields and prefix joined fields with `$assoc.field`
  - See [Field selection](<Field Selection>)

## Grouping

- `group_limit` ignored
  - Provide a positive integer; omitted when `nil`
  - See [Grouping → Mapping](Grouping#grouping-%E2%80%94-overview--compiler-mapping)
- Unexpected missing‑values behavior
  - Set `missing_values: true` explicitly
  - See [Grouping → State → Params](Grouping#grouping-%E2%80%94-overview--compiler-mapping)

## Presets

- Defaults not applied
  - Confirm `default_preset` on the model and `presets.enabled`
  - See [Presets → Config & Default](Presets#config--default-preset)
- `:lock` mode not locking as expected
  - Check `locked_domains` normalization and compiler pruning
  - See [Presets → Modes](Presets#strategies-merge-only-lock)

## Curation

- Hidden IDs still visible
  - Ensure `filter_curated_hits` is set when you want hidden hits excluded
  - See [Curation → DSL](Curation#dsl)
- Order of pinned hits unstable
  - Pin order is first‑occurrence; avoid duplicates
  - See [Curation → Inspect/explain](Curation#materializers--explain)

## CLI

- Task arguments parsed incorrectly
  - Quote args and avoid spaces inside brackets
  - See [CLI → Usage](CLI#usage)
- `doctor` exits with 1
  - Run with `VERBOSE=1` or `FORMAT=json` for details
  - See [CLI → Doctor flow](CLI#doctor-flow)

## DX

- `to_curl` shows API key
  - Keys are redacted; update to latest, or file an issue with a snippet
  - See [DX](DX)
- `dry_run!` performs I/O
  - `dry_run!` compiles only; check for accidental client calls
  - See [DX → Helpers](DX#helpers--examples)

## Schema

- Drift not detected
  - Use aliases correctly; compare compiled vs active physical
  - See [Schema → Diff](Schema#diff-shape)
- Rollback unavailable
  - Retention may be insufficient; ensure previous physical retained
  - See [Schema → API](Schema#api)

## Indexer

- 413 Payload Too Large
  - Batches split recursively; reduce `batch_size`
  - See [Indexer → Retries & backoff](Indexer#retries--backoff)
- Memory spikes
  - Ensure streaming JSONL and avoid materializing large arrays
  - See [Indexer → Memory notes](Indexer#memory-notes)

## Testing

- Stub not capturing calls
  - Ensure `SearchEngine.config.client = SearchEngine::Test::StubClient.new`
  - See [Testing → Quick start](Testing#quick-start)

## Observability

- Missing events
  - Wrap calls with instrumentation helpers and enable subscriber
  - See [Observability → Events](Observability#events)
- Too much PII in logs
  - Redaction rules mask secrets and filter literals; use `params_preview`
  - See [Observability → Redaction rules](Observability#payload-reference)

## Deletion

- No effect / deleted 0 docs
  - Verify `into:` points to the intended physical (or rely on alias)
  - Ensure filter is correct; try `rel.dry_run!` first to preview
  - See [Deletion](Deletion)
- Empty input error
  - `delete_by` requires a non-blank String or a non-empty Hash
  - See [Deletion → Model-level](Deletion#model%E2%80%91level-delete_by)
- `Model.cleanup` skipped
  - Ensure you declared `stale` rules or `stale_filter_by` (nested inside `index` or top-level); otherwise cleanup logs a skip and returns `0`
  - Remember rules are OR-ed; verify at least one resolves to a non-empty filter
