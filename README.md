# stategraph.blood

Standalone pure-Blood cyclic **StateGraph** engine with a strict **zero-dependency, zero-capability** Sans-I/O core (`deps: []`, `caps: []`) and an optional SQLite WAL adapter (`stategraph.sqlite`, `path: "sqlite"`).

- **Pure core (`.` / `stategraph`)**: `SCHEMA_VERSION`, `migrations()`, `SCHEMA_SQL`, `Graph`, `Graph.validate_all()`, `CompiledGraph`, `step()`, `plan_time_travel()`, `build_lineage()`, `build_revision_chain()`, `Store` service interface, `InMemoryStore`, `FaultyStore`, `assert_trace()`, typed `GraphError` with `.code()` and `.hint()`, `pkg/verify` deterministic simulation tests, and `blood bench` micro-benchmarks.
- **SQLite WAL adapter (`sqlite/` / `stategraph.sqlite`)**: `apply_migrations()`, `SqliteStore` implementing atomic single-transaction `commit_new_run`, `commit_step`, and `claim_pause_resume` (`BEGIN IMMEDIATE ... COMMIT`).

## Installation

### 1. Embedded Sans-I/O Core Only (Zero Deps, Zero Grants — e.g. `dag.blood`)

```blood
Dep {
    name: "stategraph"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.0" }
    caps: []
}
```

### 2. Standalone with SQLite WAL Persistence

```blood
Dep {
    name: "stategraph"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.0" }
    caps: []
}
Dep {
    name: "stategraph.sqlite"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.0", path: "sqlite" }
    caps: [.Clock, .Fs, .Random, .Stdio]
}
```

Add the transitive `bsqlite` grant in `workspace.blood`:

```blood
Grant { via: ["stategraph.sqlite", "bsqlite"], caps: [.Clock, .Fs, .Stdio] }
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

// Use `stategraph.InMemoryStore` for zero-I/O tests, or `stategraph.sqlite.SqliteStore(db_path)` for WAL persistence.
provide { stategraph.InMemoryStore, std.sys.Clock.Fixed, std.sys.Random.Fixed } {
    let res = stategraph.start<TurnState>(g, "run-1", init, handler, stategraph.RunOptions { max_steps: 20, now_ms: .Some(1_000) })?
}
```

## Error Contract & Accumulating Validation

- `Graph.compile()` fails fast on the first topology violation.
- `Graph.validate_all()` collects every topology error in one pass.
- `GraphError.code(e)` returns a stable machine-readable code (`"TOPOLOGY_ERROR"`, `"UNKNOWN_NODE"`, `"PAUSE_TOKEN_MISMATCH"`, etc.) and `GraphError.hint(e)` returns an actionable remediation hint.

## Versioned Migrations

`stategraph.migrations()` returns ordered, idempotent `Migration` entries (`SCHEMA_VERSION = 1`), and `stategraph.SCHEMA_SQL` remains the single DDL source of truth for both `stategraph.sqlite.apply_migrations()` and external single-DB embedders such as [`calionauta/dag.blood`](https://github.com/calionauta/dag.blood).

## Verification

```sh
blood pkg fetch
blood --frozen check
blood test
blood bench
blood lint src/*.blood sqlite/src/*.blood
bandage --fail-on warn && bandage complexity
```

## License

MIT
