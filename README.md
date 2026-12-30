# stategraph.blood

Standalone pure-Blood cyclic **StateGraph** engine split into a strict **zero-dependency, zero-capability** core (`pkg/stategraph`, `deps: []`, `caps: []`) and an optional SQLite WAL adapter (`pkg/stategraph-sqlite`, `deps: [stategraph, bsqlite]`).

- **`pkg/stategraph` (`stategraph`)**: `SCHEMA_VERSION`, `migrations()`, `SCHEMA_SQL`, `Graph`, `Graph.validate_all()`, `CompiledGraph` (O(V+E) compilation, O(1) indexed stepping), `step()`, `plan_time_travel()`, `build_lineage()`, `build_revision_chain()` (direct index fast-path + lazy O(N) map fallback for chains >16, `Vec<bool>` visited set), `Store` service interface, zero-cap `start`/`resume`/`resume_typed`/`continue_run`/`revert`/`fork`, zero-alloc `[u8]` `RunStatus.parse`, `InMemoryStore` (O(1) run lookup, per-run checkpoint buckets, duplicate revision guard on `claim_pause_resume`, SIMD hex tokens, constant-time `std.crypto.ct_eq`), `FaultyStore`, `assert_trace()`, typed `GraphError` with `.code()` and `.hint()`, `pkg/verify` deterministic simulation tests, and `blood bench` micro-benchmarks.
- **`pkg/stategraph-sqlite` (`stategraph.sqlite`)**: `apply_migrations()`, `SqliteStore` (disk/WAL, seeds per-connection `bsqlite` RNG for Blood `0.0.27+`), `export_sqlite_bytes()`, and `SqliteStoreFromBytes` (in-memory SQLite snapshot store via `bsqlite.Database.open_memory_with_key`), implementing atomic single-transaction `commit_new_run` (`RunExists` on duplicate run ID), `commit_step` / `update_run_head` (`RunNotFound` on missing run), and `claim_pause_resume` (`BEGIN IMMEDIATE ... COMMIT`, rejecting empty tokens with constant-time `std.crypto.ct_eq`), zero-alloc cell status decoding, module-level SQL constants, wall-clock timestamps, and SIMD-hex 256-bit CSPRNG pause tokens.

## Installation

### 1. Pure Zero-Dep Core Only (Zero Deps, Zero Grants — e.g. `dag.blood`)

```blood
Dep {
    name: "stategraph"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.4", path: "pkg/stategraph" }
    caps: []
}
```

### 2. Standalone with SQLite WAL Persistence

```blood
Dep {
    name: "stategraph"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.4", path: "pkg/stategraph" }
    caps: []
}
Dep {
    name: "stategraph.sqlite"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.2.4", path: "pkg/stategraph-sqlite" }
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
    let r1 = stategraph.start<TurnState>(g, "run-1", init, |ctx, s| {
        if ctx.node_id == "gate" {
            return .Pause { state: s.clone(), reason: "review", prompt_json: "{}" }
        }
        .Next { state: s.clone() }
    })?
    // Typed HITL resume + defaulted revert/fork:
    let r2 = stategraph.resume_typed<TurnState, Approval>(g, "run-1", tok, Approval { ok: true }, |ctx, s| {
        let _ans = ctx.decode_answer<Approval>()?
        .Next { state: s.clone(), branch: "ship" }
    })?
    let _fk = stategraph.fork<TurnState>("run-1", 0, "run-2")?
    let _rv = stategraph.revert<TurnState>("run-1", 0)?
}
```

### `v0.2.3`–`v0.2.4` Ergonomics & Performance

- **Capturing closures & polymorphic errors**: `start`, `resume`, `resume_typed`, and `continue_run` accept `handler: |StepCtx, S| -> StepOutcome<S> fails E` and propagate `fails { GraphError, E }`, while remaining compatible with bare `fn` handlers.
- **Typed HITL resume**: `resume_typed<S, A>(...)` encodes typed `@derive(std.Json)` answers, and `StepCtx.decode_answer<A>()` decodes them directly from bytes. Empty raw `answer_json` in `resume()` normalizes to `"{}"` so `pause_before` nodes never re-pause.
- **Defaulted time-travel options**: `revert<S>(run_id, rev)` and `fork<S>(source_run_id, rev, new_run_id)` default `options` when strict defaults suffice.
- **Store parity & depth consistency**: `inspect_lineage` matches `trace_revision_chain` at `MAX_LINEAGE_DEPTH + 1` total runs; `InMemoryStore.claim_pause_resume` rejects duplicate `next_revision`; `SqliteStore` maps duplicate run IDs to `RunExists` on `insert_run`/`commit_new_run` and missing runs to `RunNotFound` on `update_run_head`/`commit_step`.
- **Hot-path caching & fast paths**: `drive_run` keeps the latest checkpoint and decoded state in memory across `.Advance`/`.Complete`/`.Pause` transitions; `build_revision_chain` probes `checkpoints[rev]` directly and only allocates a `std.Map` on a miss for `len > 16`, tracking cycles with `Vec<bool>`.
- **Blood `0.0.28` native primitives**: zero-alloc `[u8]` `RunStatus.parse` / `parse_or`, `std.json.decode_bytes`, `std.crypto.ct_eq` constant-time pause-token checks (rejecting empty tokens), and SIMD `std.enc.hex_32` / `std.enc.hex_str`.

## Error Contract & Accumulating Validation

- `Graph.compile()` fails fast on the first topology violation.
- `Graph.validate_all()` collects every topology error in one pass.
- `GraphError.code(e)` returns a stable machine-readable code and `GraphError.hint(e)` returns an actionable remediation hint.

## Versioned Migrations

`stategraph.migrations()` returns ordered, idempotent `Migration` entries (`SCHEMA_VERSION = 1`), and `stategraph.SCHEMA_SQL` remains the single DDL source of truth for both `stategraph.sqlite.apply_migrations()` and external single-DB embedders such as [`calionauta/dag.blood`](https://github.com/calionauta/dag.blood).

## Benchmarks

Measured with `blood bench --samples 30` (`-O3`, Blood `0.0.28`):

| Benchmark | `v0.2.2` median (p95) | `v0.2.3` median (p95) | `v0.2.4` median (p95) |
| --- | ---: | ---: | ---: |
| `bench_compile_graph` (3-node) | 1862.2 ns (1974.8 ns) | 1765.7 ns (1879.1 ns) | 1792.3 ns (1867.0 ns) |
| `bench_step_pure` (3-node) | 126.4 ns (158.8 ns) | 99.33 ns (103.7 ns) | 96.34 ns (99.15 ns) |
| `bench_plan_time_travel` | 395.7 ns (444.4 ns) | 391.0 ns (444.5 ns) | 404.3 ns (534.9 ns) |
| `bench_build_lineage` | 223.5 ns (226.8 ns) | 221.1 ns (274.4 ns) | 213.7 ns (239.7 ns) |
| `bench_compile_graph_50` (50-node) | — | 20869 ns (21859 ns) | 20369 ns (21303 ns) |
| `bench_step_graph_50` (50-node) | — | 102.2 ns (105.6 ns) | 98.59 ns (117.1 ns) |
| `bench_inmemory_run_50_steps` | — | 34514 ns (42811 ns) | 34182 ns (35573 ns) |
| `bench_revision_chain_200` | — | 45352 ns (49085 ns) | 11077 ns (11280 ns) |

## Verification

```sh
blood pkg fetch
blood --frozen check
blood test
blood bench
blood lint pkg/stategraph/src/*.blood pkg/stategraph-sqlite/src/*.blood bench/src/*.blood
bandage --fail-on warn && bandage complexity
```

## License

MIT
