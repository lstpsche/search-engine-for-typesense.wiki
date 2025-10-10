[← Back to Index](Home)

This is what is currently developed (🟣), verified (debugged 🟢), and planned (🔴)

- Core lifecycle
  - 🟢 Schema compile/diff/apply/rollback (Collections/Aliases)
    - Compile model DSL → Typesense schema
    - Apply with blue/green + retention; rollback via alias
    - Docs: [Collections](https://typesense.org/docs/0.25.x/api/collections.html), [Aliases](https://typesense.org/docs/0.25.x/api/aliases.html)

- Indexing
  - 🟢 JSONL bulk import (Documents → Import)
    - Docs: [Bulk import](https://typesense.org/docs/0.25.x/api/documents.html#bulk-import)
  - 🟣 Delete by filter (Documents → Delete by query)
    - Docs: [Delete by query](https://typesense.org/docs/0.25.x/api/documents.html#delete-documents-by-query)
  - 🟣 Partitioned rebuild (engine feature; orchestrated via DSL/CLI)
  - 🟢 Data sources:
    - 🟢 ActiveRecord
    - 🟢 SQL
    - 🟢 Lambda

- Client and execution
  - 🟢 Single-search (documents.search)
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)
  - 🟣 Multi-search (federated)
    - Docs: [Multi-search](https://typesense.org/docs/0.25.x/api/multi-search.html)
  - 🟢 URL caching knobs `use_cache`, `cache_ttl`
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)

- Relation DSL → Search parameters
  - 🟢 Query basics: `q`, `query_by`
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)
  - 🟢 Filters: `filter_by` (compiled from AST; templates supported)
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)
  - 🟣 Sort: `sort_by`
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)
  - 🟣 Field selection: `include_fields`, `exclude_fields`
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)
  - 🟣 Pagination: `page`, `per_page`
    - Docs: [Pagination](https://typesense.org/docs/0.25.x/api/search.html#pagination)
  - 🟣 Grouping: `group_by`, `group_limit`, `group_missing_values`
    - Docs: [Grouping](https://typesense.org/docs/0.25.x/api/search.html#grouping)
  - 🟣 Highlighting: `highlight_fields`, `highlight_full_fields`, `highlight_affix_num_tokens`, `highlight_start_tag`, `highlight_end_tag`, `snippet_threshold`
    - Docs: [Highlighting](https://typesense.org/docs/0.25.x/api/search.html#highlighting)
  - 🟣 Faceting: `facet_by`, `max_facet_values`, `facet_query`
    - Docs: [Faceting](https://typesense.org/docs/0.25.x/api/search.html#faceting)
  - 🟣 Ranking/typo/prefix: `num_typos`, `drop_tokens_threshold`, `prioritize_exact_match`, `query_by_weights`, `infix` (via DSL `prefix`)
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)

- Synonyms & Stopwords
  - 🟣 Runtime toggles: `enable_synonyms` (`use_synonyms`), `remove_stop_words` (`use_stopwords`)
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)
  - 🟣 Admin APIs: upsert/list/get/delete per collection
    - Docs: [Synonyms API](https://typesense.org/docs/0.25.x/api/synonyms.html), [Stopwords API](https://typesense.org/docs/0.25.x/api/stopwords.html)

- Curation (query-time)
  - 🟣 `pinned_hits`, `hidden_hits`, `override_tags`, `filter_curated_hits`
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)

- Engine-specific extensions (not native Typesense features)
  - 🟣 JOINs DSL (compile-time `$assoc.field` selection/filter/sort; adapter-side only)
  - 🟣 Presets (merge/only/lock) with pruning and conflicts
  - 🟣 Hit limits: early cap (`limit_hits`) and post-fetch validation (`validate_hits!`)
  - 🟣 Partition planner/dispatcher (inline or ActiveJob)
  - 🟣 DX helpers (`explain`, `dry_run!`, `to_params_json`, `to_curl`)
  - 🟣 Observability (events, compact logging, optional OpenTelemetry)

- Not yet implemented
  - 🔴 Geo search (filters and distance sort)
    - Docs: [Geo search](https://typesense.org/docs/0.25.x/api/search.html#geosearch)
  - 🔴 Vector search (ANN, `vector_query`, hybrid)
    - Docs: [Vector Search](https://typesense.org/docs/0.25.x/api/vector-search.html)
  - 🔴 Overrides management (CRUD)
    - Docs: [Overrides API](https://typesense.org/docs/0.25.x/api/overrides.html)
  - 🔴 Exhaustive/cutoff knobs: `exhaustive_search`, `search_cutoff_ms`
    - Docs: [Search parameters](https://typesense.org/docs/0.25.x/api/search.html)
  - 🔴 Advanced faceting extras (nested/sampling/custom facet sort)
    - Docs: [Faceting](https://typesense.org/docs/0.25.x/api/search.html#faceting)

Backlinks: [Home](Home), [CLI](CLI), [Configuration](Configuration), [Relation](Relation), [Compiler](Compiler), [Indexer](Indexer)
