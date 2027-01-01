# JKX sourcemap database

This repository holds the schema 6 source mapping register for [JKX](https://github.com/mrnuku/jkx). The initial snapshot preserves the [schema 5 register at ced1f7a2](https://github.com/mrnuku/jkx-sourcemap/tree/ced1f7a2c0f39caa621674a9a8826173b23078f5) and its legacy commit lookup table.

## Reading the register

The resolverator symbol server checks `schema6.json` and loads every listed partition into in-memory SQLite. Use the versioned sourcemap API to read, review or edit the data. The SQL files use a restricted interchange grammar. The server validates and decodes each row without running arbitrary SQL.

- `responsibility`, `outcome` and `variant` retain the ordered decisions and results.
- `mapping`, `link` and `review` retain the connection between source blocks, implementations and their historical reviews.
- `payload` stores shared facts. A `$r` value references a fact ID. `sequence` records ordered lists of IDs. `impact` records how a change affects a reviewed decision.
- `meta` contains register metadata and edit receipts. `changes` partitions carry incremental updates in manifest order.

## Historical commit IDs

`legacy-commits.tsv` maps each historical JKX or engine baseline ID to a commit in the published JKX history. Each row has two full Git IDs separated by a tab. Both generations of older IDs resolve directly to their final commit, so several rows can share a destination. Each source occurs once and no destination is itself an alias.

The original IDs in evidence stay unchanged. Use the register revision pinned by your JKX checkout. Older JKX tools expect unique destinations. In a matching full JKX checkout, run `python tools/jkx/sourcemap_commits.py REVISION` to translate a historical ID.

## Contributing

Journal edits locally. Request an explicit checkpoint to export the changed rows before committing. Inspect the SQL tail and manifest diff. Use explicit compaction for a separate maintenance commit. Avoid hand edits to generated files. Commit the register before updating the matching JKX submodule pointer.

Only portable source mapping data belongs here. Keep service state, SQLite files, caches, compiler databases and retail sources out of Git.
