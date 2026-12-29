# Agent Instructions

Standalone pure-Blood cyclic StateGraph package (`deps: [bsqlite]` only) split into a pure Sans-I/O core (`src/core.blood`, `src/timetravel.blood`) and an optional SQLite WAL persistence/runner shell (`src/store.blood`, `src/runner.blood`).

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood pkg fetch`, `blood --frozen check`, `blood test`, `blood lint src/*.blood`, and `bandage --fail-on warn` after edits.
- Keep touched functions within `bandage` complexity limits (`max = 25` in `bandage.toml`). Never silence real findings with `blood-lint.json` allow lists or unjustified `bandage-ignore-next-line` comments.

## Architectural Boundaries

- Keep `src/core.blood` and `src/timetravel.blood` strictly Sans-I/O: zero `needs { ... }`, zero `bsqlite`, zero `Store`.
- Keep `package.blood` minimal (`deps: [bsqlite]` only, zero HTTP/console/DAG dependencies).
- Keep all code, identifiers, filenames, comments, and documentation in **English**.

## Where Docs Live

- `README.md` = setup, usage, API overview, Sans-I/O embedding, and toolchain upgrade steps (only doc page).
