# stategraph.blood

Standalone pure-Blood cyclic **StateGraph** engine split into a strict **zero-dependency, zero-capability** core (`pkg/stategraph`, `deps: []`, `caps: []`) and an optional SQLite WAL adapter (`pkg/stategraph-sqlite`, `deps: [stategraph, bsqlite]`).

- **`pkg/stategraph` (`stategraph`)**: `SCHEMA_VERSION`, `migrations()`, `SCHEMA_SQL`, `Graph`, `Graph.validate_all()`, `CompiledGraph`, `step()`, `plan_time_travel()`, `build_lineage()`, `build_revision_chain()`, `Store` service interface, zero-cap `start`/`resume`/`continue_run`/`revert`/`fork`, `InMemoryStore`, `FaultyStore`, `assert_trace()`, typed `GraphError` with `.code()` and `.hint()`, `pkg/verify` deterministic simulation tests, and `blood bench` micro-benchmarks.
- **`pkg/stategraph-sqlite` (`stategraph.sqlite`)**: `apply_migrations()`, `SqliteStore` (disk/WAL, seeds per-connection `bsqlite` RNG for Blood `0.0.27+`), `export_sqlite_bytes()`, and `SqliteStoreFromBytes` (in-memory SQLite snapshot store via `bsqlite.Database.open_memory_with_key`), implementing atomic single-transaction `commit_new_run`, `commit_step`, and `claim_pause_resume` (`BEGIN IMMEDIATE ... COMMIT`), wall-clock timestamps, and 256-bit CSPRNG pause tokens.

## Installation

### 1. Pure Zero-Dep Core Only (Zero Deps, Zero Grants — e.g. `dag.blood`)

```blood
Dep {
    name: "stategraph"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.2", path: "pkg/stategraph" }
    caps: []
}
```

### 2. Standalone with SQLite WAL Persistence

```blood
Dep {
    name: "stategraph"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.2", path: "pkg/stategraph" }
    caps: []
}
Dep {
    name: "stategraph.sqlite"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.2", path: "pkg/stategraph-sqlite" }
    caps: [.Clock, .Fs, .Random, .Stdio]
}
```

Add the transitive `bsqlite` grant in `workspace.blood`:

```blood
Grant { via: ["stategraph.sqlite", "bsqlite"], caps: [.Clock, .Fs, .Random, .Stdio] }
```

## Quick Start

```blood
let g = stategraph.Graph.new("review_turn")
    .node("draft", "Draft")
    .node("gate", "Gate", ["refine", "ship"])
    .node("publish", "Publish", [], true)
    .edge(stategraph.START, "draft")
    .edge("draft", "gate")
    .branch("gate", "refine", "draft")
    .branch("gate", "ship", "publish")
    .edge("publish", stategraph.END)
    .compile()?

// Pure zero-I/O execution with InMemoryStore, or swap in stategraph.sqlite.SqliteStore(db_path).
provide { stategraph.InMemoryStore } {
    let res = stategraph.start<TurnState>(g, "run-1", init, handler, stategraph.RunOptions { max_steps: 20 })?
}
```

## Error Contract & Accumulating Validation

- `Graph.compile()` fails fast on the first topology violation.
- `Graph.validate_all()` collects every topology error in one pass.
- `GraphError.code(e)` returns a stable machine-readable code and `GraphError.hint(e)` returns an actionable remediation hint.

## Versioned Migrations

`stategraph.migrations()` returns ordered, idempotent `Migration` entries (`SCHEMA_VERSION = 1`), and `stategraph.SCHEMA_SQL` remains the single DDL source of truth for both `stategraph.sqlite.apply_migrations()` and external single-DB embedders such as [`calionauta/dag.blood`](https://github.com/calionauta/dag.blood).

## Verification

```sh
blood pkg fetch
blood --frozen check
blood test
blood bench
blood lint pkg/stategraph/src/*.blood pkg/stategraph-sqlite/src/*.blood
bandage --fail-on warn && bandage complexity
```

## License

MIT
