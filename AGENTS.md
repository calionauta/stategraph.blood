# Agent Instructions

This is a 2-member Blood workspace (`workspace.blood` + member `package.blood` manifests):
- Root `.` (`stategraph`): **zero-dependency, zero-capability** (`deps: []`, `caps: []`) pure Sans-I/O cyclic StateGraph core, `migrations()`, `Store` interface, `InMemoryStore`, `FaultyStore`, deterministic simulation tests (`pkg/verify`), and benchmarks (`blood bench`).
- `sqlite/` (`stategraph.sqlite`): optional pure-Blood SQLite WAL adapter (`deps: [stategraph, bsqlite]`) implementing atomic `commit_new_run`, `commit_step`, and `claim_pause_resume` transactions.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood pkg fetch`, `blood --frozen check`, `blood test`, `blood bench`, `blood lint src/*.blood sqlite/src/*.blood`, and `bandage --fail-on warn && bandage complexity` after edits.
- Never add `bsqlite` or host I/O dependencies to root `package.blood` — keep `deps: []` and `caps: []`.
- Never silence real findings with `blood-lint.json` allow lists or unjustified `bandage-ignore-next-line` comments.

## Language & Docs

- All code, identifiers, filenames, comments, and documentation must be in **English**.
- `README.md` is the only doc page.
