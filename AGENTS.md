# Agent Instructions

This is a 2-member Blood workspace (`workspace.blood` + member `package.blood` manifests):
- `pkg/stategraph` (`stategraph`): **zero-dependency, zero-capability** (`deps: []`, `caps: []`) pure Sans-I/O cyclic StateGraph core, `migrations()`, `Store` interface, pure `runner` (`start`/`resume`/`revert`/`fork`), `InMemoryStore`, `FaultyStore`, deterministic simulation tests (`pkg/verify`), and benchmarks (`blood bench`).
- `pkg/stategraph-sqlite` (`stategraph.sqlite`): optional pure-Blood SQLite WAL adapter (`deps: [stategraph, bsqlite]`) implementing atomic `commit_new_run`, `commit_step`, and `claim_pause_resume` transactions, wall clock, and CSPRNG pause tokens.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood pkg fetch`, `blood --frozen check`, `blood test`, `blood bench`, `blood lint pkg/stategraph/src/*.blood pkg/stategraph-sqlite/src/*.blood`, and `bandage --fail-on warn && bandage complexity` after edits.
- Never add `bsqlite`, `Clock`, `Random`, or host I/O dependencies to `pkg/stategraph/package.blood` — keep `deps: []` and `caps: []`.
- Never silence real findings with `blood-lint.json` allow lists or unjustified `bandage-ignore-next-line` comments.
- **Scope & stdlib first:** Check `blood guide packages`, `std.sig`, and `pkg.sig` before writing helpers — never duplicate official Blood primitives (`html`, `std.Redacted`, `std.enc`, `std.url`, `std.bytes` SIMD), and keep test-only or optional tooling in separate `pkg/*` workspace members (`test_deps`).
- **Orthogonal, immediate-mode APIs:** Keep one primary verb per operation — let Blood carry the semantics (`mut buf`, defaulted `options = ...` with struct labels, `Vec.push`, `linear` frame tokens) instead of adding single-field wrappers, preset variants, or intermediate trees/buffers that force double passes.

## Language & Docs

- All code, identifiers, filenames, comments, and documentation must be in **English**.
- `README.md` is the only doc page.
