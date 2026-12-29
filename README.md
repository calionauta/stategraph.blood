# stategraph.blood

**Standalone pure-Blood cyclic StateGraph engine — a zero-I/O state-machine & time-travel core paired with an optional SQLite WAL runner and single-use 256-bit HITL pause/resume.**

`Blood 0.0.26` · `deps: [bsqlite]` · `Sans-I/O Core` · `2 SQLite Tables (WAL)` · `Zero HTTP / Broker Deps`

## Architecture (Two Strict Layers)

1. **Pure Sans-I/O core** (`src/core.blood`, `src/timetravel.blood`) — zero `needs { ... }`, zero `bsqlite`, zero `Store`:
   - `SCHEMA_SQL`: single DDL source of truth for `sg_runs` and `sg_checkpoints`.
   - Typed `RunStatus` (`Running`, `Paused`, `Completed`, `Failed`) and `GraphErrorKind` (including `.AlreadyPaused` and `.InvalidBoundary`).
   - Fluent `Graph` builder (`.node(...)`, `.edge(...)`, `.branch(...)`, `.dynamic_jumps()`, `.compile()`).
   - Pure single-step transition engine: `step(compiled, cursor, event, max_steps) -> StepDecision`.
   - Unified time-travel & lineage planning: `validate_boundary_records`, `plan_time_travel` (`.RevertInPlace` or `.Fork`), `build_lineage`, `build_revision_chain`.
2. **Optional standalone shell** (`src/store.blood`, `src/runner.blood`):
   - `pub shareable service Store` + `SqliteStore(path)` backed by `bsqlite` (WAL mode, busy timeout, single-use 256-bit CAS `pause_token`).
   - High-level runner reading `std.sys.Clock` by default (with optional deterministic `now_ms: Option<i64>` override): `start`, `resume`, `continue_run`, `history`, `snapshot_at`, `revert`, `fork`, `revert_raw`, `fork_raw`, `validate_boundary`, `is_valid_boundary`, `inspect_lineage`, `trace_revision_chain`.

## Install via `.Git`

Add both the dependency **and** the transitive `bsqlite` grant to your `package.blood` (or root `workspace.blood`):

```blood
Dep {
    name: "stategraph"
    source: .Git { url: "https://github.com/calionauta/stategraph.blood.git", tag: "v0.1.0" }
    caps: [.Clock, .Fs, .Random, .Stdio]
}
grants: [
    Grant { via: ["stategraph", "bsqlite"], caps: [.Clock, .Fs, .Stdio] }
]
```

## Quickstart (Standalone SQLite WAL Runner)

```blood
let g = stategraph.Graph.new("review_turn")
    .node("draft", "Draft")
    .node("gate", "Review Gate", ["refine", "ship"])
    .node("publish", "Publish", [], true) // pause_before = true
    .edge(stategraph.START, "draft")
    .edge("draft", "gate")
    .branch("gate", "refine", "draft")
    .branch("gate", "ship", "publish")
    .edge("publish", stategraph.END)
    .compile()?

provide { stategraph.SqliteStore("./state.db") } {
    let outcome = stategraph.start<MyState>(
        g,
        "run-1",
        initial_state,
        handler,
        stategraph.RunOptions { max_steps: 20 },
    )?
    // Supports handler .Pause + pause_before, resume (256-bit CAS token),
    // continue_run, history, snapshot_at, revert, fork, inspect_lineage, trace_revision_chain
}
```

## Embedding the Sans-I/O Core (Single Database, Zero Second Connection)

Host orchestrators that already own a database transaction (such as [`calionauta/dag.blood`](https://github.com/calionauta/dag.blood)) never need to instantiate `SqliteStore`:

1. Execute `stategraph.SCHEMA_SQL` inside your existing SQLite schema migration.
2. Compile graphs via `stategraph.Graph.new(...).compile()?` (pass `.dynamic_jumps(true)` if workers may emit validated `next_node` overrides).
3. Drive transitions via pure `stategraph.step(compiled, cursor, event, max_steps)?`.
4. Plan reverts and forks via `stategraph.plan_time_travel(...)` and compute lineage via `stategraph.build_lineage(...)` / `stategraph.build_revision_chain(...)`, persisting records inside your own transaction.

## Upgrading Blood Toolchains & Lockfiles

```sh
# 1. Update `toolchain` in workspace.blood to the target version
# 2. Refresh package.lock (without --frozen)
export BLOOD_TOOLCHAIN=local
blood pkg update

# 3. Verify
blood --frozen check
blood test
blood lint src/*.blood
bandage --fail-on warn
```

## License

MIT — see [LICENSE](LICENSE).
