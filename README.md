# bidama-jisho

jisho (辞書): dictionaries — maps and records as values: `keys`, `values`, `entries`, `size`, `empty?`, `has?` (true for a key holding nil), `put`, `delete`, `need` (raises `:not_found`), `update`, `select`, `merge` (b wins) and `from_entries`, each returning a new map

jisho (辞書): a blue bidama: dictionaries — maps and records as values

## Use

In a project's Bluefile:

```
source("bidama-jisho", "github:pleme-io/bidama-jisho", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("jisho", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/jisho/jisho.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/jisho` with its history.
