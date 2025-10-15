[← Back to Index](Home)

Related: [CLI](CLI), [Troubleshooting](Troubleshooting#cli)

## TUIT — Terminal UI for Typesense

Interactive, menu-driven terminal UI to inspect and manage Typesense collections with SearchEngine models.

### Launch

```bash
bundle exec tuit
```

TUIT auto-loads your Rails app and host `app/search_engine` models to resolve logical collections.

### Main menu

- Collections
- API Keys
- Settings
- Quit

### Collections

- Lists resolved collections as `SearchEngine::Model (logical)` with total document count.
- Unresolved physical collections appear as raw names.

Selecting a resolved collection shows:

- Physical collections: lists all matching physical collections for the logical alias
- Drop collection: drops active physical and alias
- (Re)Indexate: full reindex (shown when not partitioned)
- (Re)Indexate full collection / (Re)Indexate partition: partitioned workflows
- Back: returns one level up

Selecting an unresolved physical collection shows:

- View schema
- Drop physical collection
- Back

Navigation rule: Back always goes one level up. After dropping a collection (logical or physical), the parent menu refreshes immediately.

### Partition input

- Single value or comma-separated list (numeric parsed as integers, others as strings), e.g. `42` or `foo,bar,42`.

### Tips

- If a model doesn’t appear resolved, ensure it inherits from `SearchEngine::Base` and defines `collection 'logical'`.
- TUIT prefers alias target first but lists all physicals that normalize to the logical name.

### Safety

- Drop actions require confirmation.

Backlinks: [CLI](CLI), [Troubleshooting](Troubleshooting#cli)


