# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `jisho` | 辞書 | dictionaries — maps and records as values: `keys`, `values`, `entries`, `size`, `empty?`, `has?` (true for a key holding nil), `put`, `delete`, `need` (raises `:not_found`), `update`, `select`, `merge` (b wins) and `from_entries`, each returning a new map | 2026-10-22 | KEEP | The plain noun for the subject (辞書 = a dictionary, a keyed lookup of words to meanings), ratified as a verb-graph space. Clean: 0 repo names containing it under `pleme-io/`, 0 design docs. Not a substring of any distribution name and no near-homophone in it. Prefix none: names are namespaced (`jisho::keys`), 0 `^def` prefixes needed. First consumer: the verb graph's wave-0 map verbs. |
