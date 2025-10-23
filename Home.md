[← Back to Index](Home)

> [!NOTE]
> This project is not affiliated with [Typesense](https://typesense.org) and is a wrapper for the [`typesense` gem](https://github.com/typesense/typesense-ruby).

This portal helps you find core flows in ≤2 clicks. Start with Quickstart, then dive into Guides and API.

## Quickstart

- [Quickstart](Quickstart) — minimal setup and first query
- [Installation](Installation)
- [Configuration](Configuration)
- [Roadmap](Roadmap) - see available options

## Guides

- [Relation](Relation)
- [Query DSL](<Query DSL>)
- [Compiler](Compiler)
- [Field selection](<Field Selection>)
- [JOINs](Joins)
- [References & JOINs — Deep dive](References%20Joins%20Deep%20Dive)
- [Grouping](Grouping)
- [Faceting](Faceting)
- [Presets](Presets)
- [Curation](Curation)
- [Materializers](Materializers)
- [Collections Graph](<Collections Graph>)
- [Upsert](Upsert)

## API

- [Client](Client)
- [Relation](Relation)
- [Schema](Schema)
- [Indexer](Indexer)
  - New stale cleanup DSL (`index { stale ... }`) and model helper (`Model.cleanup`) for OR-ing scoped and attribute-based filters into delete-by-filter workflows.
- [Multi-search](Multi-search)
- [Deletion](Deletion)
- [ActiveRecordSyncable](ActiveRecordSyncable)
- [Collections Graph](<Collections Graph>)

## CLI

- [CLI](CLI) — `search_engine:doctor`, schema lifecycle, indexing

## Observability

- [Observability](Observability) — events, logging subscriber, OpenTelemetry

## DX

- [DX](DX) — `explain`, `to_params_json`, `to_curl`, `dry_run!`
- [Ranking & typo tuning](Ranking)
- [Debugging](Debugging)

## Testing

- [Testing](Testing) — stub client and event matchers

## Troubleshooting

- [Troubleshooting](Troubleshooting) — common errors and fixes

## Contributing

- [Docs style guide](<Docs Style Guide>)
- Project overview: [README](https://github.com/lstpsche/search-engine-for-typesense#readme)

## Examples

- Demo app: `examples/demo_shop` — Quickstart in its README
- Seeds: `examples/demo_shop/lib/docs/seed_demo.rb`
- Multi-search controller: `examples/demo_shop/app/controllers/search_controller.rb`
- JOINs demo: `examples/demo_shop/app/controllers/books_controller.rb`
- Grouping demo: `examples/demo_shop/app/controllers/groups_controller.rb`
