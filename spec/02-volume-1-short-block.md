# Project Dynamo: The Agentic Engine Framework
# Volume 1 — The Short Block

---

> **Document Class:** Component Specification
> **Version:** 0.1.0-draft
> **Status:** Under Construction
> **Prerequisite:** Volume 0 (The Blueprint) — fully absorbed
> **Builds:** Phase 1 — The structural foundation of the engine
> **Audience:** Overlord v2 (Primary), Human Engineers (Secondary)

---

## Volume 1 Overview

The Short Block is the **structural foundation** of the engine. In automotive terms, the short block is the engine block with the crankshaft, main bearings, and connecting rods installed — no heads, no intake, no accessories. It is the minimum assembly required to turn.

In Dynamo terms, Volume 1 builds the components that allow the Crankshaft to rotate, the Flywheel to store state, and the engine to talk to at least one Fuel Source. When Volume 1 is complete, the engine can:

- Accept a Spark (user goal)
- Rotate through the FSM states
- Send a Cylinder Charge to a Fuel Source and receive a Combustion Result
- Record every stroke to the Flywheel
- Emit telemetry through the Oil Galley
- Handle timeouts and retries through the Counterweights
- Enforce stroke sequencing through the Timing Gear

It **cannot** yet:
- Evaluate output quality (no Critic Piston — Vol. 2)
- Recover from errors intelligently (no EGR — Vol. 2)
- Manage context size (no Intake Manifold — Vol. 3)
- Execute tool actions (no Camshaft — Vol. 4)
- Enforce safety limits (no Governor — Vol. 4)

Volume 1 is the engine on the stand, turning under its own power for the first time. It misfires, it has no safety systems, and it can't do real work yet. But it turns. That is the milestone.

---

## Build Order Within Volume 1

Per the Dependency Master Graph (Vol.0 §25.2), components must be built in this order:

```
1. Flywheel              → depends on: StrokeObject (Vol.0 §9)
2. Oil Galley            → depends on: StrokeObject, Signal Taxonomy (Vol.0 §8), Exhaust Code Registry (Vol.0 §7)
3. Counterweights        → depends on: Fuel Specification (Vol.0 §13), Oil Galley
4. Timing Gear           → depends on: StrokeObject, Signal Taxonomy
5. First Fuel Adapter    → depends on: Fuel Specification (Vol.0 §13), Tune File Schema (Vol.0 §12)
6. Main Journal          → depends on: StrokeObject, Flywheel, Timing Gear, Oil Galley
7. Crankshaft (Assembly) → depends on: Main Journal, Counterweights, Timing Gear, Oil Galley
```

Components 2, 3, and 4 have no dependencies on each other and can be built in parallel. Components 1 through 5 must all be complete before 6 can begin. Component 7 is the final assembly that wires everything together.

---

## Section 1: The Flywheel

### 1.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Flywheel (State Flywheel) |
| **Software Equivalent** | Persistent state store / session memory |
| **Module** | `flywheel` |
| **Phase** | 1 |
| **Dependencies** | StrokeObject (Vol.0 §9) |
| **Dependents** | Main Journal, Fuel Injector (Vol.3), EGR System (Vol.2), Radiator (Vol.4), Governor (Vol.4) |

### 1.2 Mechanical Analogy

In a physical engine, the flywheel is a heavy disc bolted to the end of the crankshaft. Its purpose is to **store rotational energy** so the crankshaft doesn't stall between power strokes. When the piston fires, the flywheel absorbs the burst of energy. Between power strokes — during intake, compression, and exhaust — the flywheel releases that stored energy to keep the crankshaft turning smoothly through the dead spots.

Without a flywheel, a single-cylinder engine would fire once, coast, and stop before the next stroke could begin. The flywheel carries the momentum.

### 1.3 Software Definition

The Flywheel is the **persistent state store** for the Dynamo engine. It stores:

1. **Completed StrokeObjects** — the history of every stroke the engine has executed in the current run. This is the engine's memory of what it has done, what worked, and what failed.
2. **Scavenged Lessons** — the structured error recovery instructions produced by the EGR system (Vol.2). Until EGR is built, this store will be empty, but the Flywheel must support it from day one.
3. **Checkpoints** — serialized snapshots of the engine's state at specific strokes, enabling resume-after-interruption (Principle 19, Vol.0 §3).
4. **Run Metadata** — the current run ID, cycle count, cumulative thermal data, and any Coolant summaries produced by the Radiator (Vol.4).

The Flywheel is the component that gives the engine **momentum between strokes**. Without it, every cycle would start from zero context — the engine would be stateless, unable to build on previous work, unable to learn from errors, and unable to recover from interruptions.

### 1.4 Interface Contract

```
interface Flywheel {
    // === Configuration ===
    storage_backend:    StorageBackend      // The underlying persistence mechanism
    run_id:             string              // Current run identifier

    // === StrokeObject History ===
    append_stroke(stroke: StrokeObject) -> bool
        // Appends a completed StrokeObject to the history.
        // Returns true on success, false on write failure (EST01).
        // The StrokeObject must have timestamp_completed set (non-null).
        // Once appended, the StrokeObject is immutable (Constraint C9, Vol.0 §4).

    get_stroke(stroke_id: string) -> StrokeObject | null
        // Retrieves a specific StrokeObject by its stroke_id.
        // Returns null if the stroke_id does not exist.

    get_history(last_n: int | null) -> list[StrokeObject]
        // Returns the last N completed StrokeObjects, ordered oldest to newest.
        // If last_n is null, returns the entire history.
        // Used by the Intake Manifold (Vol.3) to build Cylinder Charges.

    get_history_since(stroke_id: string) -> list[StrokeObject]
        // Returns all StrokeObjects after the specified stroke_id.
        // Used for incremental context building.

    stroke_count() -> int
        // Returns the total number of completed StrokeObjects in the current run.

    // === Lesson Store ===
    append_lesson(lesson: Lesson) -> bool
        // Appends a Scavenged Lesson (Vol.0 §9.3) to the lesson store.
        // Returns true on success.

    get_lessons(last_n: int | null, exhaust_code: string | null) -> list[Lesson]
        // Returns lessons, optionally filtered by exhaust_code.
        // If last_n is null, returns all matching lessons.
        // Used by the Fuel Injector (Vol.3) to inject lessons into Cylinder Charges.

    get_active_lessons(max_age_cycles: int) -> list[Lesson]
        // Returns lessons that are younger than max_age_cycles.
        // Lessons older than this are considered retired (not injected, but not deleted).

    mark_lesson_resolved(exhaust_code: string) -> int
        // Marks all lessons with the given exhaust_code as resolved.
        // Resolved lessons are retained for debugging but not injected into future Charges.
        // Returns the number of lessons marked.

    // === Checkpoints ===
    save_checkpoint(checkpoint: Checkpoint) -> bool
        // Saves a checkpoint at the current stroke.
        // The checkpoint contains enough data to resume the engine from this point.

    load_latest_checkpoint() -> Checkpoint | null
        // Loads the most recent checkpoint.
        // Returns null if no checkpoints exist (cold start).

    clear_checkpoints() -> bool
        // Removes all checkpoints. Used after a clean engine stop (goal met or Governor shutdown).

    // === Run Metadata ===
    get_run_metadata() -> RunMetadata
        // Returns cumulative run data: run_id, total cycles, total cost, total latency.

    update_run_metadata(metadata: RunMetadata) -> bool
        // Updates cumulative run data after each stroke.

    // === Maintenance ===
    get_total_tokens() -> int
        // Returns the approximate total token weight of all stored data.
        // Used by the Radiator (Vol.4) to decide when to compress.

    replace_history_with_coolant(coolant: string, replaced_stroke_ids: list[string]) -> bool
        // Replaces a range of StrokeObjects with a Coolant summary.
        // The original StrokeObjects are archived (not deleted) but no longer returned by get_history().
        // The Coolant string is stored as a special entry in the history.
        // Used by the Radiator (Vol.4).

    // === Lifecycle ===
    initialize(run_id: string, storage_backend: StorageBackend) -> bool
        // Initializes the Flywheel for a new run or loads an existing run's state.

    flush() -> bool
        // Forces all buffered writes to persistent storage.
        // Called at engine shutdown to ensure nothing is lost.

    reset() -> bool
        // Clears all data for the current run. Factory reset.
        // Used for testing and manual recovery.
}
```

### 1.5 Sub-Object Definitions

#### StorageBackend

The Flywheel delegates persistence to a **StorageBackend** — an abstraction that allows different storage technologies without changing the Flywheel's interface.

```
interface StorageBackend {
    write(key: string, value: string) -> bool
    read(key: string) -> string | null
    delete(key: string) -> bool
    list_keys(prefix: string) -> list[string]
    exists(key: string) -> bool
    flush() -> bool
}
```

**Implementations the builder may choose from:**

| Backend | Use Case | Tradeoffs |
|---------|----------|-----------|
| `LocalFileBackend` | Development, single-machine deployment | Simple. No dependencies. Slow on large histories. |
| `SQLiteBackend` | Production single-machine | Fast queries. ACID transactions. Single-file database. |
| `RedisBackend` | High-performance, multi-process | Very fast. Requires Redis server. Data loss risk if not persisted. |
| `MemoryBackend` | Testing only | Fastest. No persistence. All data lost on process exit. |

The builder selects the backend based on deployment needs. The Flywheel's interface is identical regardless of backend. The Tune File may specify a preferred backend, or the engine defaults to `LocalFileBackend`.

#### Checkpoint

A serialized snapshot of engine state at a specific stroke.

```
Checkpoint {
    stroke_id:          string          // The stroke this checkpoint was saved after
    cycle_number:       int             // Current cycle at checkpoint time
    run_id:             string          // Run identifier
    fsm_state:          enum            // The FSM state when checkpointed
    cumulative_cost:    float           // Total cost up to this point
    cumulative_latency: int             // Total latency up to this point (ms)
    active_lessons:     list[Lesson]    // Lessons that were active at checkpoint time
    flywheel_token_count: int           // Approximate token weight of stored history
    timestamp:          float           // When the checkpoint was saved
    engine_version:     string          // Dynamo version (for compatibility on resume)
}
```

#### RunMetadata

Cumulative data about the current engine run.

```
RunMetadata {
    run_id:             string
    started_at:         float           // Ignition timestamp
    cycle_count:        int             // Total cycles completed
    stroke_count:       int             // Total strokes completed
    total_cost:         float           // Cumulative cost (USD)
    total_latency:      int             // Cumulative latency (ms)
    total_tokens:       int             // Cumulative tokens consumed
    clean_burns:        int             // Strokes that passed without error
    exhaust_events:     int             // Strokes that produced errors
    egr_recoveries:     int             // Strokes that succeeded after EGR
    active_lesson_count: int            // Currently active (non-resolved) lessons
}
```

### 1.6 Data Layout

The Flywheel organizes data using a key-prefix scheme that works with any StorageBackend:

```
Key Pattern                         → Value
─────────────────────────────────────────────────────────
strokes/{run_id}/{stroke_id}        → Serialized StrokeObject (JSON)
lessons/{run_id}/{lesson_id}        → Serialized Lesson (JSON)
checkpoints/{run_id}/{stroke_id}    → Serialized Checkpoint (JSON)
metadata/{run_id}                   → Serialized RunMetadata (JSON)
coolant/{run_id}/{coolant_id}       → Coolant summary string
index/{run_id}/stroke_order         → Ordered list of stroke_ids
index/{run_id}/lesson_order         → Ordered list of lesson_ids
```

This layout ensures:
- All data for a run is grouped by `run_id` prefix — easy to isolate, export, or delete.
- Stroke order is maintained via an explicit index (not dependent on filesystem ordering or insertion order).
- Any backend that supports key-value read/write/list can implement this layout.

### 1.7 State Interactions

| FSM State | Flywheel Activity |
|-----------|-------------------|
| **IDLE** | Read-only. Checkpoint may be loaded for resume. |
| **INTAKE** | Read. `get_history()` and `get_active_lessons()` called by the Intake Manifold / Fuel Injector to build the Cylinder Charge. |
| **POWER** | No Flywheel activity. The Piston is firing. |
| **EXHAUST** | No Flywheel activity. Evaluation in progress. |
| **SCAVENGE** | Write. `append_lesson()` called by the EGR system. |
| **KINETIC** | Write. `append_stroke()` called to commit the completed StrokeObject. `save_checkpoint()` called if checkpoint interval is met. `update_run_metadata()` called. |

### 1.8 Concurrency and Thread Safety

In the MVP (single-cylinder, single-threaded), the Flywheel is accessed sequentially — only one component reads or writes at a time, governed by the Firing Order (Vol.0 §15). No concurrency control is needed.

In multi-cylinder configurations (Vol.6), multiple Pistons may write to the Flywheel concurrently. The Flywheel must then implement:
- **Write locking** on `append_stroke()` and `append_lesson()` to prevent interleaved writes.
- **Read isolation** on `get_history()` to ensure a consistent snapshot while writes are in progress.

The MVP implementation should be designed so that locking can be added later without changing the interface. A simple approach: all write methods acquire a mutex before writing and release it after. In the single-threaded MVP, the mutex is never contended, so it adds negligible overhead.

### 1.9 Flywheel Size Management

The Flywheel grows with every stroke. Left unchecked, it will eventually consume excessive memory or storage. Size management is handled by two systems:

1. **The Radiator (Vol.4)** — compresses old StrokeObject history into Coolant summaries via `replace_history_with_coolant()`. This is the primary mechanism for keeping the Flywheel's token weight manageable.

2. **Checkpoint Pruning** — old checkpoints are pruned when a newer checkpoint is successfully saved. Only the last N checkpoints are retained (N defined in Tune File, default 3).

Until the Radiator is built (Vol.4), the Flywheel will grow unbounded for long runs. This is acceptable for Phase 1 testing (short runs with low cycle counts). The Governor (Vol.4) limits cycle counts, which indirectly limits Flywheel growth.

`get_total_tokens()` provides the Radiator with the signal it needs to decide when to compress. The method estimates token count using a simple heuristic: sum of `thermal.prompt_tokens + thermal.completion_tokens` for all stored StrokeObjects, plus the character count of all stored Lessons divided by 4 (rough token approximation).

### 1.10 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| Cannot write to storage (disk full, permissions, backend down) | `EST01` | CRITICAL | Engine enters degraded mode. Strokes continue but are not persisted. Checkpointing disabled. Governor warned. |
| Cannot read from storage on resume | `EST02` | CRITICAL | Cold start from beginning. Previous run's progress is lost. |
| Checkpoint data corrupted or version mismatch | `EST04` | CRITICAL | Discard checkpoint. Cold start. |
| StrokeObject serialization failure | `EST01` | CRITICAL | Log the raw data to Oil Galley. Attempt with a simplified StrokeObject (strip large `kinetic.output_data` payload). If still fails, degrade. |

### 1.11 Implementation Notes

#### Storage Key Generation

Stroke IDs follow the `C{cycle}-S{stroke}` format (e.g., `C03-S02`). These are used directly as the key suffix. The full key for a stroke is:

```
strokes/{run_id}/C03-S02
```

Lesson IDs are generated as `L{sequence_number}` (e.g., `L001`, `L002`). The full key:

```
lessons/{run_id}/L001
```

Run IDs are generated at ignition. They should be unique and sortable — a UUID or a timestamp-based ID (e.g., `run-20240115-142301-a3f2`).

#### Serialization

All Flywheel data is serialized to **JSON** (Vol.0 §9.6). The Flywheel calls `serialize()` on the StrokeObject/Lesson/Checkpoint before passing it to the StorageBackend's `write()`, and calls `deserialize()` on the string returned by `read()`.

The Flywheel does not know or care about the serialization format — it delegates to the StrokeObject's/Lesson's/Checkpoint's own serialization methods. If a future optimization requires binary serialization (MessagePack, CBOR), only the data object's serialization methods change, not the Flywheel.

#### Flush Behavior

`flush()` is called:
- At every checkpoint save (to ensure the checkpoint and all preceding data are persisted).
- At engine shutdown (to ensure the final state is persisted).
- On `EST01` detection (attempt to flush whatever is in the buffer before degrading).

For backends with no buffering (direct file writes, synchronous database writes), `flush()` is a no-op. For backends with buffering (Redis pipelines, batched file I/O), `flush()` forces the buffer to disk.

### 1.12 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Append and retrieve stroke** | A valid, completed StrokeObject | `append_stroke()` returns true. `get_stroke()` returns the same object. Fields match exactly. |
| **History ordering** | Append 5 StrokeObjects in order | `get_history()` returns them in chronological order (oldest first). |
| **History filtering** | Append 10 strokes, request `last_n=3` | `get_history(3)` returns exactly the last 3 strokes. |
| **Lesson append and filter** | Append 3 lessons with different exhaust codes | `get_lessons(exhaust_code="ECB02")` returns only matching lessons. |
| **Lesson resolution** | Append 2 lessons with code ECB02, mark resolved | `mark_lesson_resolved("ECB02")` returns 2. `get_active_lessons()` does not include them. |
| **Checkpoint save and load** | Save a checkpoint after stroke C03-S01 | `load_latest_checkpoint()` returns the checkpoint. `stroke_id` matches. |
| **Checkpoint cold start** | No checkpoints exist | `load_latest_checkpoint()` returns null. |
| **Run metadata update** | Update metadata after each of 5 strokes | `get_run_metadata()` reflects cumulative values. `cycle_count` and `stroke_count` are accurate. |
| **Total token count** | Append 3 strokes with known token counts | `get_total_tokens()` returns the sum of all prompt + completion tokens. |
| **Immutability** | Append a stroke, then attempt to modify it | The original stroke data is unchanged after any subsequent operation. No mutation path exists. |
| **Reset** | Populate the Flywheel, then call `reset()` | `stroke_count()` returns 0. `get_history()` returns empty. `load_latest_checkpoint()` returns null. |
| **Write failure handling** | Configure backend to reject writes | `append_stroke()` returns false. `EST01` signal is emitted. |

#### Integration Tests (with StorageBackends)

| Test | Backend | Validates |
|------|---------|-----------|
| **LocalFile round-trip** | `LocalFileBackend` | Data survives process restart. Files are valid JSON. |
| **SQLite round-trip** | `SQLiteBackend` | Data survives process restart. Queries return correct results. |
| **Memory backend loss** | `MemoryBackend` | Data is present during process. Absent after process exit. Confirms no accidental persistence. |
| **Flush durability** | Any persistent backend | After `flush()`, killing the process immediately does not lose the flushed data. |

#### Acceptance Criteria (Per Vol.0 §29)

**Contract Conformance (§29.1):**
Given a valid completed StrokeObject, when `append_stroke()` is called, then `get_stroke()` returns an object whose fields match the original, and the Flywheel's `stroke_count()` increments by 1.

**Exhaust Handling (§29.2):**
Given the StorageBackend is configured to fail on write, when `append_stroke()` is called, then `EST01` exhaust code is set, `is_error` is true, severity is CRITICAL, and the Oil Galley records the failure.

**Idempotent Checkpoint (§29.6):**
Given the engine has completed 5 strokes and a checkpoint exists at stroke 5, when the engine process is killed and restarted, then `load_latest_checkpoint()` returns stroke 5's checkpoint, and the engine can resume from stroke 6 without re-executing strokes 1–5.

---

**The Flywheel is the first component built because everything else in the engine depends on persistent state.** Without the Flywheel, the Crankshaft cannot record what it has done, the EGR cannot store lessons, and the engine cannot survive an interruption. The Flywheel is the engine's memory — and memory is what separates a Dynamo engine from a stateless glider.

---

## Section 2: The Oil Galley

### 2.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Oil Galley |
| **Software Equivalent** | Telemetry and logging system |
| **Module** | `crankshaft` (lives inside the block — it's drilled into every component) |
| **Phase** | 1 |
| **Dependencies** | StrokeObject (Vol.0 §9), Signal Taxonomy (Vol.0 §8), Exhaust Code Registry (Vol.0 §7) |
| **Dependents** | Every component in the engine. Every component emits telemetry through the Oil Galley. |

### 2.2 Mechanical Analogy

In a physical engine, oil galleys are **passages drilled through the engine block** that carry lubricating oil to every moving part — crankshaft bearings, piston wrist pins, camshaft journals, valve stems. Oil does not flow through external hoses bolted on after assembly. It flows through channels that are machined into the block itself, present from the moment the block is cast.

Without oil, metal grinds against metal and the engine seizes in seconds. Without the Oil Galley, the mechanic has no way to know what is happening inside the block while it runs — is the bearing overheating? Is the piston scoring the cylinder wall? The oil carries that information as heat, pressure, and contamination that can be measured at the oil pressure gauge and by analyzing the oil itself.

### 2.3 Software Definition

The Oil Galley is the **internal telemetry and logging system** of the Dynamo engine. It is not a bolt-on — it is drilled into the block. Every component in the engine emits Signals (Vol.0 §8) through the Oil Galley, and the Oil Galley routes those Signals to their consumers (ECU, Governor, OBD-II Port, and its own persistent log).

The Oil Galley has three responsibilities:

1. **Signal Bus** — Accept Signals from any component, route them to subscribed consumers, and ensure no Signal is lost.
2. **Telemetry Log** — Record every Signal to a persistent log for post-run analysis and debugging.
3. **Formatted Output** — Produce the human-readable (and machine-readable) telemetry stream that feeds the OBD-II Port (Vol.5) and, in the MVP, writes directly to stdout or a log file.

The Oil Galley is the **first thing you check** when the engine misbehaves. If you can't see what's happening inside the block, you can't diagnose anything. Observability is not optional — it is a structural requirement of every component (Principle 11, Vol.0 §3).

### 2.4 Interface Contract

```
interface OilGalley {
    // === Configuration ===
    verbosity:          enum            // MINIMAL | STANDARD | VERBOSE | DEBUG
    output_mode:        enum            // STDOUT | FILE | BOTH | NONE
    log_file_path:      string | null   // File path for persistent log (if FILE or BOTH)
    include_charges:    bool            // Log full Cylinder Charges (verbose, expensive)
    include_combustions: bool           // Log full Combustion Results (verbose, expensive)

    // === Signal Bus ===
    emit(signal: Signal) -> void
        // Accepts a Signal from any component.
        // Routes it to all registered subscribers.
        // Records it to the telemetry log.
        // This is the core method — called by every component in the engine.

    subscribe(consumer_id: string, signal_types: list[string] | "ALL") -> bool
        // Registers a consumer to receive specific signal types.
        // "ALL" subscribes to every signal.
        // Returns true on successful registration.

    unsubscribe(consumer_id: string) -> bool
        // Removes a consumer's subscriptions.

    get_subscribers(signal_type: string) -> list[string]
        // Returns the consumer_ids subscribed to a given signal type.
        // Used for diagnostics — "who is listening for KNOCK_DETECTED?"

    // === Telemetry Log ===
    get_log(last_n: int | null) -> list[LogEntry]
        // Returns the last N log entries, or the entire log if null.

    get_log_filtered(signal_types: list[string], 
                     min_severity: enum | null,
                     cycle: int | null,
                     stroke: int | null) -> list[LogEntry]
        // Returns log entries matching the filter criteria.
        // Used for targeted debugging — "show me all CRITICAL signals from Cycle 5."

    get_signal_counts() -> map[string, int]
        // Returns a count of each signal type emitted during this run.
        // Quick health check: "how many KNOCK_DETECTED signals have there been?"

    // === Formatted Output ===
    format_entry(signal: Signal) -> string
        // Formats a Signal into the telemetry log format defined in Vol.0 §6.7.
        // Returns the formatted string.

    flush() -> bool
        // Forces all buffered log entries to persistent storage.

    // === Lifecycle ===
    initialize(config: TelemetryConfig) -> bool
        // Sets up the Oil Galley with verbosity, output mode, and file paths from the Tune File.

    shutdown() -> bool
        // Flushes all remaining entries, closes file handles, and shuts down cleanly.
}
```

### 2.5 Sub-Object Definitions

#### Signal

Defined in Vol.0 §8.1. Reproduced here for local reference:

```
Signal {
    signal_type:    string      // From the Signal Taxonomy (Vol.0 §8)
    source:         string      // Component that emitted it (e.g., "KNOCK_SENSOR", "GOVERNOR")
    timestamp:      float       // When the signal was emitted
    cycle:          int         // Current cycle number
    stroke:         int         // Current stroke number within the cycle
    severity:       enum        // INFO | WARNING | CRITICAL | EMERGENCY
    payload:        object      // Signal-specific data
}
```

#### LogEntry

A Signal wrapped with formatting metadata for the telemetry log.

```
LogEntry {
    sequence_number:    int         // Monotonically increasing log entry number
    signal:             Signal      // The original Signal
    formatted:          string      // The human-readable formatted string
    routed_to:          list[string] // Which consumers received this Signal
}
```

#### TelemetryConfig

Extracted from the Tune File's `telemetry` section:

```
TelemetryConfig {
    verbosity:          enum        // MINIMAL | STANDARD | VERBOSE | DEBUG
    output_mode:        enum        // STDOUT | FILE | BOTH | NONE
    log_file_path:      string | null
    include_charges:    bool
    include_combustions: bool
}
```

### 2.6 Signal Routing

The Oil Galley maintains a **subscription table** that maps signal types to consumer IDs. When `emit()` is called, the Oil Galley:

1. Records the Signal to the persistent log (always — regardless of subscriptions).
2. Looks up the signal type in the subscription table.
3. Delivers the Signal to each subscribed consumer.

The routing rules from Vol.0 §8.4 define the default subscriptions that are registered at engine startup:

| Consumer | Subscribes To |
|----------|--------------|
| ECU | All `SENSOR_*`, all `COMBUSTION_*`, all `FUEL_*`, `EGR_REPEATED_FAILURE`, `GOVERNOR_WARNING` |
| Governor | `SENSOR_THERMAL_WARNING`, `SENSOR_THERMAL_CRITICAL`, `COMBUSTION_BACKFIRE`, `STATE_INVALID_TRANSITION`, all `GOVERNOR_*` |
| EGR | `COMBUSTION_CRITIC_FAIL`, `COMBUSTION_MISFIRE`, `COMBUSTION_DETONATION`, all `TOOL_*` failures |
| Fuel Map | `SENSOR_THERMAL_WARNING`, `FUEL_ADAPTER_ERROR`, `EGR_REPEATED_FAILURE` |
| Intake Manifold | `SENSOR_O2_LEAN`, `SENSOR_O2_RICH`, `COOLING_RADIATOR_ACTIVATED` |
| Camshaft | `COMBUSTION_BACKFIRE`, `TOOL_LOCKOUT` |
| OBD-II Port | All signals (filtered by verbosity) |

In Phase 1, most of these consumers don't exist yet. The Oil Galley registers them as they are built in later phases. In Phase 1, the primary consumer is the **telemetry log itself** and **stdout** — the Crew Chief watches the raw output to see the engine turn.

### 2.7 Verbosity Levels

The verbosity level controls which Signals are included in the formatted output stream (stdout/file). All Signals are always recorded to the internal log regardless of verbosity — verbosity only affects what is surfaced to the Crew Chief in real-time.

| Level | Includes | Use Case |
|-------|----------|----------|
| `MINIMAL` | `EMERGENCY`, `SHUTDOWN`, `LIFECYCLE_IGNITION`, `LIFECYCLE_IDLE` | Production. Only critical events and start/stop. |
| `STANDARD` | MINIMAL + all `WARNING`, all `CRITICAL`, `STATE_TRANSITION`, `FUEL_ROUTED`, `GOVERNOR_BUDGET_CHECK` | Normal operation. Key decisions and problems visible. |
| `VERBOSE` | STANDARD + all `INFO` signals. If `include_charges` or `include_combustions` is true, full payloads are included. | Development and tuning. See everything the engine does. |
| `DEBUG` | Every Signal, every field, every payload, including raw Cylinder Charges and raw Combustion Results. | Deep debugging. Extremely noisy. Large log files. |

### 2.8 Formatted Output

Every Signal is formatted using the pattern defined in Vol.0 §6.7:

```
[TIMESTAMP] [CYCLE:STROKE] [COMPONENT] [EVENT_TYPE] [DETAILS]
```

Examples at different verbosity levels:

**MINIMAL:**
```
[2024-01-15T14:23:00.001Z] [C00:S00] [CRANKSHAFT]     [LIFECYCLE_IGNITION] goal="Build a Fibonacci calculator"
[2024-01-15T14:24:12.445Z] [C07:S01] [CRANKSHAFT]     [LIFECYCLE_IDLE] cycles=7 cost=$0.87 result=SUCCESS
```

**STANDARD:**
```
[2024-01-15T14:23:00.001Z] [C00:S00] [CRANKSHAFT]     [LIFECYCLE_IGNITION] goal="Build a Fibonacci calculator"
[2024-01-15T14:23:01.445Z] [C01:S01] [CRANKSHAFT]     [STATE_TRANSITION] from=IDLE to=INTAKE
[2024-01-15T14:23:02.112Z] [C01:S01] [FUEL_MAP]       [FUEL_ROUTED] source=flash octane=ECONOMY score=0.23
[2024-01-15T14:23:05.891Z] [C01:S01] [KNOCK_SENSOR]   [KNOCK_DETECTED] severity=WARNING code=ECB02
[2024-01-15T14:23:06.002Z] [C01:S01] [CRANKSHAFT]     [STATE_TRANSITION] from=EXHAUST to=SCAVENGE
[2024-01-15T14:23:06.115Z] [C01:S01] [GOVERNOR]       [GOVERNOR_BUDGET_CHECK] remaining_cycles=9 remaining_cost=$4.98
```

**VERBOSE** adds INFO-level events like `COMBUSTION_FIRED`, `COMBUSTION_COMPLETE`, `SENSOR_O2_NOMINAL`, `EGR_LESSON_CREATED`, `LIFECYCLE_CHECKPOINT`, etc.

**DEBUG** adds raw payloads — the full Cylinder Charge text, the full Combustion Result text, the full Signal payload objects.

### 2.9 Persistence

The telemetry log is persisted based on the `output_mode` setting:

| Mode | Behavior |
|------|----------|
| `STDOUT` | Formatted entries written to standard output only. No file persistence. Log is lost when the process exits. `get_log()` returns from an in-memory buffer (bounded size). |
| `FILE` | Formatted entries written to `log_file_path`. Not written to stdout. Full log persisted. |
| `BOTH` | Written to both stdout and file. |
| `NONE` | No formatted output. Signals are still routed to subscribers and recorded in the in-memory buffer. Used when the chassis has its own telemetry system connected via the OBD-II Port. |

The log file is opened at `initialize()` and closed at `shutdown()`. It is written in append mode — restarting the engine does not overwrite the previous log. Each run's entries are prefixed with a `LIFECYCLE_IGNITION` entry that includes the `run_id`, making it easy to separate runs in a shared log file.

### 2.10 Performance Considerations

The Oil Galley is on the **hot path** of every operation. `emit()` is called dozens of times per cycle. It must be fast.

Design rules:
1. **`emit()` must be non-blocking.** If the file write is slow, the Oil Galley buffers entries and flushes asynchronously (or on explicit `flush()` calls). The engine must never stall waiting for a log write.
2. **Subscriber delivery is synchronous in the MVP.** In the single-threaded engine, `emit()` iterates through subscribers and delivers the Signal inline. This is fast because the number of subscribers per signal type is small (typically 1–3).
3. **Payload serialization is lazy.** The Signal's `payload` field is stored as the original object reference. It is only serialized to JSON when formatting for output or when writing to the persistent log. If the verbosity level filters out a Signal, its payload is never serialized.
4. **In-memory buffer is bounded.** The in-memory log buffer (used for `get_log()`) is a ring buffer with a maximum size defined at initialization (default: 10,000 entries). Older entries are evicted when the buffer is full. The persistent file log is unbounded.

### 2.11 State Interactions

| FSM State | Oil Galley Activity |
|-----------|-------------------|
| **All states** | Active. Every state transition, every sensor reading, every Piston fire, every Governor check emits a Signal through the Oil Galley. |
| **IDLE (at ignition)** | `initialize()` is called. Log file opened. Default subscriptions registered. `LIFECYCLE_IGNITION` emitted. |
| **IDLE (at shutdown)** | `shutdown()` called. Buffer flushed. Log file closed. `LIFECYCLE_IDLE` emitted. |

The Oil Galley does not have "quiet" states. It is always listening, always recording. This is by design — an engine with blind spots is a dangerous engine.

### 2.12 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| Log file cannot be opened at initialization | — | WARNING (non-fatal) | Fall back to STDOUT mode. Emit warning to stderr. Engine continues — logging failure should not prevent the engine from running. |
| Log file write failure mid-run (disk full, permissions changed) | — | WARNING (non-fatal) | Buffer entries in memory. Attempt to reopen/write periodically. If persistent, switch to STDOUT mode. Emit warning. |
| Subscriber delivery failure (subscriber throws an exception) | — | WARNING (non-fatal) | Catch the exception. Log it. Continue delivering to remaining subscribers. A broken consumer must not break the Oil Galley. |

**Critical design rule:** The Oil Galley **never emits an Exhaust Code for its own failures**. It never causes a SCAVENGE cycle. It never stops the engine. Telemetry failures are logged (to stdout as a last resort) and the engine continues. The Oil Galley is infrastructure — it lubricates, it does not combust.

If the Oil Galley itself is broken, the engine runs "dry" — it still functions, but the Crew Chief loses visibility. This is a serious maintenance condition but not a seizure condition.

### 2.13 Implementation Notes

#### Subscription Table

The subscription table is a simple map:

```
subscriptions: map[string, list[ConsumerCallback]]
```

Where `string` is the signal type (e.g., `"SENSOR_KNOCK_DETECTED"`) and `ConsumerCallback` is a function reference or interface that accepts a Signal.

Special key `"*"` represents "all signals" — subscribers to `"*"` receive every Signal.

When `emit()` is called:
1. Look up the signal type in the map. Deliver to all callbacks in the list.
2. Look up `"*"` in the map. Deliver to all callbacks in that list.
3. Create a `LogEntry`, format it, and write to the output.

#### Log File Format

The log file is **line-delimited text**. Each line is one formatted telemetry entry (per Vol.0 §6.7). This makes it trivially parseable with `grep`, `awk`, or any line-oriented text tool.

For machine consumption, the Oil Galley also supports a **JSON Lines** (`.jsonl`) format option where each line is a serialized `LogEntry` object. The format is selected at initialization based on the Tune File or a configuration flag.

#### Startup Sequence

At engine initialization, before any other component is activated:

1. The Oil Galley is initialized from the Tune File's `telemetry` section.
2. The log file is opened (if FILE or BOTH mode).
3. Default subscriptions are registered for any consumers that already exist.
4. `LIFECYCLE_IGNITION` is emitted — this is the first Signal in every run.

The Oil Galley must be the **first component initialized** and the **last component shut down**. It must be alive before any other component can emit, and it must outlive every other component to capture shutdown signals.

### 2.14 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Emit and retrieve** | Emit a `SENSOR_O2_NOMINAL` signal | `get_log(1)` returns one entry. `signal.signal_type` matches. |
| **Subscriber delivery** | Register a subscriber for `SENSOR_KNOCK_DETECTED`. Emit that signal. | Subscriber's callback is invoked with the correct Signal. |
| **Subscriber filtering** | Register subscriber for `SENSOR_*` signals only. Emit `COMBUSTION_FIRED`. | Subscriber's callback is NOT invoked. |
| **Wildcard subscriber** | Register subscriber with `"*"`. Emit any signal. | Subscriber receives it. |
| **Unsubscribe** | Subscribe, then unsubscribe, then emit. | Callback is not invoked after unsubscribe. |
| **Verbosity MINIMAL** | Set verbosity to MINIMAL. Emit an INFO signal. | The signal is in the internal log (`get_log()`) but NOT in the formatted output. |
| **Verbosity DEBUG** | Set verbosity to DEBUG. Emit an INFO signal. | The signal appears in both the internal log and the formatted output. |
| **Log ordering** | Emit 100 signals rapidly. | `get_log()` returns them in emission order. No gaps, no reordering. |
| **Signal counts** | Emit 3 `SENSOR_KNOCK_DETECTED` and 2 `STATE_TRANSITION` signals. | `get_signal_counts()` returns `{"SENSOR_KNOCK_DETECTED": 3, "STATE_TRANSITION": 2}`. |
| **Ring buffer eviction** | Set buffer to size 5. Emit 8 signals. | `get_log()` returns the last 5 signals. First 3 are evicted. |
| **Subscriber exception isolation** | Register a subscriber that throws an error. Emit a signal. Register a second subscriber. | First subscriber throws. Second subscriber still receives the signal. Oil Galley does not crash. |
| **Format correctness** | Emit a signal with known values. | `format_entry()` produces a string matching the format in Vol.0 §6.7. |

#### Integration Tests

| Test | Validates |
|------|-----------|
| **File output persistence** | Set mode to FILE. Emit 10 signals. Kill process. Read file. All 10 entries present after flush. |
| **BOTH mode** | Set mode to BOTH. Emit signal. Verify it appears in both stdout capture and file. |
| **Multi-component emission** | Initialize Oil Galley. Have 3 mock components emit signals. Verify all signals are logged with correct source fields. |
| **Startup/shutdown lifecycle** | Initialize → emit signals → shutdown. Verify `LIFECYCLE_IGNITION` is first entry and log file is properly closed. |

#### Acceptance Criteria

**Contract Conformance (Vol.0 §29.1):**
Given a valid Signal, when `emit()` is called, then `get_log(1)` returns a LogEntry containing that Signal with all fields intact, and all subscribed consumers received the Signal.

**Signal Emission (Vol.0 §29.5):**
Given a subscriber registered for `SENSOR_THERMAL_WARNING`, when a `SENSOR_THERMAL_WARNING` signal is emitted, then the subscriber's callback is invoked with the correct Signal, and the Oil Galley's log contains the entry.

**Observability Guarantee (Principle 11, Vol.0 §3):**
Given the engine is running, at no point during any FSM state is the Oil Galley inactive or unable to accept Signals. `emit()` never blocks, never throws, and never loses a Signal under normal operation.

---

**The Oil Galley is built second because it is needed by every component that follows.** The Counterweights need it to log retries. The Timing Gear needs it to emit state transitions. The Main Journal needs it to record every rotation. The Crankshaft cannot be assembled without telemetry passages already drilled into the block. You cast the Oil Galley into the block before you install anything else.

---

## Section 3: The Counterweights

### 3.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Counterweights |
| **Software Equivalent** | Rate limiter, retry logic, backoff controller |
| **Module** | `crankshaft` |
| **Phase** | 1 |
| **Dependencies** | Fuel Specification (Vol.0 §13), Oil Galley (Vol.1 §2) |
| **Dependents** | Main Journal, Crankshaft Assembly, Water Pump (Vol.3) |

### 3.2 Mechanical Analogy

In a physical engine, counterweights are **masses bolted to the crankshaft opposite each crank pin**. Their purpose is to balance the reciprocating forces of the pistons. Without counterweights, the crankshaft vibrates violently at speed — the unbalanced forces shake the engine apart. At low RPM, the vibration is tolerable. At high RPM, it is catastrophic.

Counterweights don't add power. They prevent self-destruction. They are the reason you can rev an engine to 8,000 RPM without the crankshaft snapping.

### 3.3 Software Definition

The Counterweights are the **balancing and retry logic** that prevent the engine from destroying itself through excessive speed or repeated impact.

They handle two categories of violence:

1. **Rate Balancing** — Preventing the Crankshaft from sending requests to the Fuel Source faster than the provider allows. Without rate balancing, the engine fires requests at maximum speed, hits rate limits, receives 429 errors, generates exhaust on every stroke, and wastes cycles processing failures instead of making progress. The Counterweights smooth the rotation speed to match the provider's capacity.

2. **Retry Absorption** — When a Fuel Source returns a transient error (timeout, rate limit, temporary server error), the Counterweights absorb the shock by implementing controlled retry logic with exponential backoff. Without this, a single timeout would propagate as an exhaust event through the full SCAVENGE cycle — expensive and slow when the failure was just a momentary hiccup.

The Counterweights sit between the Main Journal and the Fuel Adapter. When the Main Journal says "fire the Piston," the Counterweights check whether it's safe to fire — is the rate limit budget available? Has the previous request finished? If not, they hold the stroke until conditions are right. If the fire fails transiently, they retry before the failure ever reaches the Exhaust evaluation.

### 3.4 Interface Contract

```
interface Counterweights {
    // === Configuration ===
    config:             CounterweightConfig

    // === Rate Balancing ===
    acquire_clearance(fuel_adapter_id: string) -> Clearance
        // Checks whether the engine is allowed to fire a request to the specified Fuel Adapter.
        // If the rate budget is available, returns Clearance with cleared=true immediately.
        // If the rate budget is exhausted, blocks (or returns cleared=false with a wait_ms value)
        //   until the budget replenishes.
        // Emits SIGNAL if waiting is required.

    report_completion(fuel_adapter_id: string, latency_ms: int) -> void
        // Called after a Fuel Source request completes (success or failure).
        // Updates the rate tracking window with the actual timing.
        // Used to calibrate future clearance decisions.

    // === Retry Logic ===
    execute_with_retry(operation: function, context: RetryContext) -> RetryResult
        // Wraps a Fuel Source call with retry logic.
        // If the operation succeeds, returns the result immediately.
        // If the operation fails with a retryable error:
        //   1. Classifies the error (retryable or permanent).
        //   2. If retryable and retry budget remains: waits (backoff), then retries.
        //   3. If retryable but retry budget exhausted: returns the failure for Exhaust processing.
        //   4. If permanent (auth failure, content filter, model deprecated): returns immediately.
        // Emits Signals for each retry attempt and each wait period.

    // === Telemetry ===
    get_rate_status(fuel_adapter_id: string) -> RateStatus
        // Returns the current rate limit status for a Fuel Adapter.
        // Used by the ECU and Crew Chief Dashboard.

    get_retry_stats() -> RetryStats
        // Returns cumulative retry statistics for the current run.

    // === Lifecycle ===
    initialize(config: CounterweightConfig, oil_galley: OilGalley) -> bool
    reset_rate_windows() -> void
        // Resets all rate tracking. Used at pit road stops or when switching Fuel Sources.
}
```

### 3.5 Sub-Object Definitions

#### CounterweightConfig

Derived from the Tune File's Fuel Source entries and a Counterweights-specific section:

```
CounterweightConfig {
    per_adapter: map[string, AdapterRateConfig]     // adapter_id → rate config
    default_retry_limit:    int                      // Max retries per stroke (default: 3)
    default_timeout_ms:     int                      // Per-request timeout (default: 60000)
    backoff_base_ms:        int                      // Starting backoff duration (default: 1000)
    backoff_multiplier:     float                    // Multiplier per retry (default: 2.0)
    backoff_max_ms:         int                      // Maximum backoff duration (default: 30000)
    backoff_jitter:         bool                     // Add randomized jitter to backoff (default: true)
}

AdapterRateConfig {
    requests_per_minute:    int | null               // Provider's rate limit (null = no limit known)
    tokens_per_minute:      int | null               // Provider's token rate limit (null = no limit known)
    concurrent_requests:    int                      // Max concurrent requests (default: 1 for MVP)
}
```

#### Clearance

The result of a rate budget check.

```
Clearance {
    cleared:        bool            // True if the request may proceed immediately
    wait_ms:        int             // If not cleared, how long to wait before retrying the check
    reason:         string | null   // If not cleared, why ("rate_limit", "concurrent_max", etc.)
}
```

#### RetryContext

Context passed to the retry wrapper.

```
RetryContext {
    fuel_adapter_id:    string          // Which adapter is being called
    stroke_id:          string          // Current stroke (for logging)
    retry_limit:        int             // Max retries for this specific call (overrides default if set)
    timeout_ms:         int             // Timeout for each individual attempt
}
```

#### RetryResult

The outcome of a retried operation.

```
RetryResult {
    success:            bool            // Did the operation eventually succeed?
    result:             object | null   // The successful result (FuelResponse) if success
    attempts:           int             // How many attempts were made (1 = succeeded first try)
    total_wait_ms:      int             // Total time spent in backoff waits
    final_error:        object | null   // The last error if all retries failed
    exhaust_code:       string | null   // Exhaust code for the final error (if failed)
}
```

#### RateStatus

Current rate limit state for a Fuel Adapter.

```
RateStatus {
    adapter_id:             string
    requests_remaining:     int | null      // Estimated requests left in the current window
    tokens_remaining:       int | null      // Estimated tokens left in the current window
    window_resets_in_ms:    int | null      // Time until the rate window resets
    current_rpm:            float           // Actual requests per minute over the last 60 seconds
}
```

#### RetryStats

Cumulative retry telemetry for the run.

```
RetryStats {
    total_attempts:         int             // Total call attempts (including first tries)
    total_retries:          int             // Total retry attempts (attempts - first tries)
    total_backoff_ms:       int             // Total time spent in backoff waits
    retries_by_code:        map[string, int] // Exhaust code → retry count
    retry_success_rate:     float           // Percentage of retried operations that eventually succeeded
}
```

### 3.6 Rate Balancing Logic

The Counterweights track request rates using a **sliding window** approach:

1. Maintain a list of timestamps for requests sent to each Fuel Adapter in the last 60 seconds.
2. When `acquire_clearance()` is called, count the requests in the window.
3. If the count is below `requests_per_minute`, grant clearance.
4. If the count equals or exceeds `requests_per_minute`, calculate how long until the oldest request exits the window, and return that as `wait_ms`.

For token-based rate limits (`tokens_per_minute`), the Counterweights also track the cumulative tokens consumed in the window using the `prompt_tokens + completion_tokens` from each completed request (reported via `report_completion()`).

If both request and token limits exist, the more restrictive one governs.

If rate limit information is unknown (`null`), the Counterweights operate in **reactive mode**: they don't pre-throttle, but if a `EFS02` (Rate Limited) error comes back from the provider, they extract the `retry-after` duration (if available) and enforce it.

### 3.7 Retry Logic

The retry wrapper `execute_with_retry()` follows this flow:

```
attempt = 1
while attempt <= retry_limit:
    1. acquire_clearance() — wait if necessary
    2. Execute the operation (Fuel Source call) with timeout
    3. If success → return RetryResult(success=true, attempts=attempt)
    4. If failure:
       a. Classify the error:
          - RETRYABLE: EFS01 (timeout), EFS02 (rate limited), EFS07 (malformed response)
          - PERMANENT: EFS03 (unreachable after all retries), EFS04 (auth), EFS05 (content filter), EFS06 (deprecated)
       b. If PERMANENT → return RetryResult(success=false, final_error=error) immediately
       c. If RETRYABLE and attempt < retry_limit:
          - Calculate backoff: base_ms * (multiplier ^ (attempt - 1))
          - Cap at backoff_max_ms
          - If jitter enabled: add random(0, backoff * 0.3)
          - Emit Oil Galley signal: retry attempt, wait duration, error type
          - Wait for backoff duration
          - attempt += 1
       d. If RETRYABLE but attempt == retry_limit:
          - Return RetryResult(success=false, final_error=error, exhaust_code=classified_code)
```

### 3.8 Backoff Strategy

The default backoff is **exponential with jitter**:

| Attempt | Base Wait | With 2.0x Multiplier | With Jitter (±30%) |
|---------|-----------|---------------------|-------------------|
| 1 (first retry) | 1000ms | 1000ms | 700–1300ms |
| 2 | 1000ms | 2000ms | 1400–2600ms |
| 3 | 1000ms | 4000ms | 2800–5200ms |
| 4 | 1000ms | 8000ms | 5600–10400ms |
| 5 | 1000ms | 16000ms | 11200–20800ms |

Capped at `backoff_max_ms` (default 30,000ms). Jitter prevents **thundering herd** — multiple engines or processes hitting the same provider simultaneously after a rate limit recovery.

### 3.9 Interaction with the Exhaust System

The Counterweights are a **pre-exhaust filter**. They absorb transient failures before they reach the EXHAUST state. This is important because a full EXHAUST → SCAVENGE cycle is expensive — it involves the Critic Piston, the EGR system, Flywheel writes, and a full new Intake. If a simple timeout can be resolved with a 2-second wait and retry, the Counterweights handle it silently and the rest of the engine never knows.

However, the Counterweights have limits. When all retries are exhausted, the failure passes through as a normal Combustion Result with error data, and the EXHAUST system processes it. The Counterweights emit telemetry for every retry attempt so the Crew Chief can see how much transient failure the engine is absorbing.

### 3.10 State Interactions

| FSM State | Counterweight Activity |
|-----------|----------------------|
| **INTAKE** | `acquire_clearance()` may be called by the ECU's pre-fire check to verify the Fuel Source is available before building the Cylinder Charge. Optional optimization — the Main Journal can also call it just before POWER. |
| **POWER** | Primary activity. `execute_with_retry()` wraps the Piston's `fire()` call. All rate balancing and retry logic happens here. |
| **All other states** | Inactive. No Fuel Source calls in these states. |

### 3.11 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| All retries exhausted on timeout | `EFS01` | WARNING | Failure passed to EXHAUST for normal processing. EGR may adjust the prompt or the ECU may switch Fuel Sources. |
| All retries exhausted on rate limit | `EFS02` | WARNING | Failure passed to EXHAUST. The Counterweights will enforce a longer wait before the next clearance. |
| Permanent auth failure | `EFS04` | CRITICAL | Passed immediately to EXHAUST (no retry). Engine stalls on this Fuel Source. |
| Permanent content filter | `EFS05` | WARNING | Passed immediately to EXHAUST (no retry). EGR rewrites the Cylinder Charge. |
| Counterweight config missing for adapter | — | WARNING | Use default config values. Log warning to Oil Galley. |

### 3.12 Implementation Notes

#### Sliding Window Data Structure

The sliding window for rate tracking is a **deque** (double-ended queue) of timestamps. On each `acquire_clearance()` call:
1. Pop all entries older than 60 seconds from the front.
2. Count remaining entries.
3. Compare to the limit.

This is O(k) where k is the number of expired entries — amortized O(1) per call.

For token tracking, maintain a parallel deque of `(timestamp, token_count)` tuples. Same eviction logic.

#### Thread Safety

In the MVP (single-threaded), no concurrency control is needed. In multi-cylinder configs (Vol.6), `acquire_clearance()` must be mutex-protected to prevent two Cylinders from simultaneously claiming the last available request slot.

Design the MVP with a mutex that is never contended (same pattern as the Flywheel, §1.8).

#### Integration with Fuel Adapters

The Counterweights do not call Fuel Adapters directly. They wrap the call provided by the Main Journal. The call sequence is:

```
Main Journal → Counterweights.execute_with_retry(
    operation = lambda: fuel_adapter.send(fuel_request),
    context = RetryContext(adapter_id, stroke_id, ...)
)
```

The Counterweights are transparent to the Fuel Adapter — the adapter doesn't know it's being retried.

### 3.13 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Clearance granted** | Rate limit = 10/min. 0 requests in window. | `acquire_clearance()` returns `cleared=true`. |
| **Clearance denied** | Rate limit = 10/min. 10 requests in window. | `acquire_clearance()` returns `cleared=false` with `wait_ms > 0`. |
| **Window expiry** | Rate limit = 10/min. 10 requests made 55 seconds ago. | `acquire_clearance()` returns `cleared=true` (old requests have nearly expired). Wait up to 5 seconds. |
| **Retry success on second attempt** | Operation fails once (timeout), succeeds on second. | `RetryResult.success=true`, `attempts=2`, `total_wait_ms > 0`. |
| **Retry exhaustion** | Operation fails 3 times (timeout). Retry limit = 3. | `RetryResult.success=false`, `attempts=3`, `exhaust_code=EFS01`. |
| **Permanent error no retry** | Operation fails with EFS04 (auth). | `RetryResult.success=false`, `attempts=1`. No backoff wait. |
| **Exponential backoff timing** | Retry limit = 3, base = 1000ms, multiplier = 2.0. | Wait times approximately: 1000ms, 2000ms (within jitter range). |
| **Backoff cap** | Retry limit = 10, base = 1000ms, multiplier = 2.0, max = 5000ms. | No wait exceeds 5000ms (+jitter). |
| **Telemetry emission on retry** | Operation fails and is retried. | Oil Galley receives Signals for each retry attempt with correct stroke_id and wait duration. |
| **Rate status reporting** | Send 5 requests. | `get_rate_status()` reports `current_rpm` approximately matching the actual rate. |
| **Retry stats accumulation** | Execute 3 operations: 1 succeeds first try, 1 succeeds on retry, 1 fails all retries. | `RetryStats.total_retries` reflects accurate counts. `retry_success_rate` = 50%. |
| **Token rate limiting** | Token limit = 100K/min. Send a request consuming 90K tokens. | Next `acquire_clearance()` for a 20K-token request returns `cleared=false`. |

#### Acceptance Criteria

**Contract Conformance (Vol.0 §29.1):**
Given a Fuel Adapter with a known rate limit, when `acquire_clearance()` is called after the limit is reached, then `cleared` is false and `wait_ms` corresponds to the time until the rate window opens.

**Exhaust Handling (Vol.0 §29.2):**
Given a Fuel Source that returns timeout errors, when `execute_with_retry()` exhausts all retries, then the final `RetryResult` contains `exhaust_code=EFS01`, `success=false`, and `attempts` equals the retry limit.

**Signal Emission (Vol.0 §29.5):**
Given a retry in progress, when the Counterweights wait for backoff, then a Signal is emitted to the Oil Galley with the retry attempt number, wait duration, and triggering error.

---

**The Counterweights are built third because they sit between the Main Journal and the Fuel Source.** The Main Journal cannot safely fire a Piston without the Counterweights managing the rate and absorbing transient shocks. An unbalanced crankshaft at speed is a crankshaft that shakes itself apart.

---

## Section 4: The Timing Gear

### 4.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Timing Gear |
| **Software Equivalent** | State machine enforcer, sequence controller |
| **Module** | `crankshaft` |
| **Phase** | 1 |
| **Dependencies** | StrokeObject (Vol.0 §9), Signal Taxonomy (Vol.0 §8) |
| **Dependents** | Main Journal, Crankshaft Assembly, Camshaft (Vol.4) |

### 4.2 Mechanical Analogy

In a physical engine, the timing gear (or timing chain/belt) connects the crankshaft to the camshaft and ensures that the **valves open and close at exactly the right moment** relative to the piston's position. If the timing is off by even a few degrees, the engine misfires. If the timing is severely off, the piston collides with an open valve and the engine is destroyed — a catastrophic failure called "valve-to-piston interference."

The timing gear doesn't produce power. It ensures that the parts that do produce power fire in the correct sequence. It is the metronome of the engine.

### 4.3 Software Definition

The Timing Gear is the **sequence controller and FSM enforcer** for the Dynamo engine. It has two responsibilities:

1. **State Transition Enforcement** — It validates that every FSM transition is legal per the transition table (Vol.0 §14). If the Main Journal attempts an illegal transition (e.g., jumping from INTAKE directly to KINETIC), the Timing Gear blocks it and emits `EST03` (FSM Invalid Transition). The Timing Gear is the guardian of the FSM — no transition happens without its approval.

2. **Sequence Validation** — Within each state, components must activate in the correct order per the Firing Order (Vol.0 §15). The Timing Gear tracks which steps have been completed in the current stroke and ensures that step N+1 does not execute before step N is done. This prevents pre-ignition (a tool executing before the Critic has approved), skipped evaluations, and out-of-order processing.

### 4.4 Interface Contract

```
interface TimingGear {
    // === State Management ===
    current_state:      enum            // The current FSM state
    previous_state:     enum | null     // The state before the current one
    stroke_phase:       int             // Which step in the Firing Order we're at within the current state

    request_transition(from: enum, to: enum, trigger: string) -> TransitionResult
        // Requests an FSM state transition.
        // Validates the transition against the legal transition table (Vol.0 §14).
        // If legal: updates current_state, emits STATE_TRANSITION signal, returns approved=true.
        // If illegal: does NOT update state, emits STATE_INVALID_TRANSITION signal, returns approved=false.
        // The trigger string is recorded in the StrokeObject and telemetry for traceability.

    get_current_state() -> enum
        // Returns the current FSM state.

    get_transition_history() -> list[TransitionRecord]
        // Returns the ordered list of all state transitions in the current run.

    // === Sequence Validation ===
    begin_state_sequence(state: enum) -> void
        // Called when entering a new state. Resets the stroke_phase counter to 0.
        // Loads the expected step sequence for this state from the Firing Order.

    advance_phase(step_name: string) -> PhaseResult
        // Called by the Main Journal before activating each component in the Firing Order.
        // Validates that step_name matches the expected next step.
        // If correct: advances stroke_phase, returns approved=true.
        // If out of order: returns approved=false with the expected step name.

    is_phase_complete(state: enum) -> bool
        // Returns true if all expected steps for the given state have been completed.

    // === Timing Constraints ===
    register_constraint(constraint: TimingConstraint) -> void
        // Registers a timing constraint (e.g., "Critic must complete before Camshaft opens").
        // Constraints are checked during advance_phase().

    check_constraints(step_name: string) -> list[ConstraintViolation]
        // Returns any constraint violations that would occur if step_name were executed now.
        // Empty list = safe to proceed.

    // === Lifecycle ===
    initialize(oil_galley: OilGalley) -> bool
    reset() -> void
        // Resets to IDLE state with no transition history.
}
```

### 4.5 Sub-Object Definitions

#### TransitionResult

```
TransitionResult {
    approved:       bool            // Was the transition legal?
    from_state:     enum            // The state we were in
    to_state:       enum            // The state we requested
    trigger:        string          // The trigger string
    error:          string | null   // If not approved, why
}
```

#### TransitionRecord

```
TransitionRecord {
    from_state:     enum
    to_state:       enum
    trigger:        string
    timestamp:      float
    cycle:          int
    stroke:         int
}
```

#### PhaseResult

```
PhaseResult {
    approved:       bool
    step_name:      string          // The step that was requested
    expected_step:  string | null   // If not approved, what step was expected instead
    violations:     list[ConstraintViolation]  // Any constraint violations detected
}
```

#### TimingConstraint

```
TimingConstraint {
    name:           string          // Human-readable label (e.g., "critic_before_camshaft")
    required_step:  string          // This step must have completed...
    before_step:    string          // ...before this step can execute
    severity:       enum            // WARNING (log but allow) | CRITICAL (block execution)
}
```

#### ConstraintViolation

```
ConstraintViolation {
    constraint_name:    string
    required_step:      string      // Step that should have happened first
    blocked_step:       string      // Step that was attempted too early
    severity:           enum
}
```

### 4.6 Legal Transition Table

The Timing Gear encodes the complete transition table from Vol.0 §14.2 as its core truth. Reproduced here in machine-readable form:

```
LEGAL_TRANSITIONS = {
    IDLE:       { INTAKE:   [condition: "spark_received"] },
    INTAKE:     { POWER:    [condition: "charge_ready"],
                  INTAKE:   [condition: "o2_rich_retry"] },
    POWER:      { EXHAUST:  [condition: "combustion_complete"],
                  EXHAUST:  [condition: "combustion_timeout"],
                  EXHAUST:  [condition: "combustion_failed"] },
    EXHAUST:    { KINETIC:  [condition: "clean_burn"],
                  SCAVENGE: [condition: "exhaust_warning"],
                  SCAVENGE: [condition: "exhaust_critical"],
                  SCAVENGE: [condition: "exhaust_emergency"] },
    SCAVENGE:   { INTAKE:   [condition: "lesson_indexed"] },
    KINETIC:    { IDLE:     [condition: "goal_achieved"],
                  KINETIC:  [condition: "tool_executed"],
                  INTAKE:   [condition: "next_rotation"] },
}

// Governor override: ANY → IDLE (always legal, regardless of current state)
GOVERNOR_OVERRIDE = { from: ANY, to: IDLE, condition: "governor_shutdown" }
```

Any transition not in this table (and not a Governor override) is **illegal**. The Timing Gear rejects it, emits `STATE_INVALID_TRANSITION`, and the engine is flagged for inspection.

### 4.7 Firing Order Sequences

The Timing Gear holds the expected step sequence for each state (from Vol.0 §15.1):

```
STATE_SEQUENCES = {
    INTAKE: [
        "flywheel_read",
        "radiator_check",
        "intake_manifold_build",
        "fuel_injector_inject",
        "o2_sensor_read",
        "ecu_pre_fire_check",
        "governor_budget_check"
    ],
    POWER: [
        "fuel_map_route",
        "action_piston_fire",
        "thermal_sensor_read"
    ],
    EXHAUST: [
        "knock_sensor_read",
        "critic_piston_fire",
        "exhaust_classify"
    ],
    SCAVENGE: [
        "egr_scavenge",
        "flywheel_write_lesson",
        "ecu_check_adaptation"
    ],
    KINETIC: [
        "gearing_evaluate",
        "camshaft_execute",
        "flywheel_write_stroke",
        "governor_post_stroke_check"
    ]
}
```

In Phase 1, many of these steps map to **no-op stubs** (the EGR, Critic, Camshaft, Radiator, etc. don't exist yet). The Timing Gear still enforces the sequence — the stubs simply return immediately. This ensures that when real components are installed in later volumes, the timing is already correct.

### 4.8 Default Timing Constraints

These constraints are registered at initialization:

| Constraint Name | Required Step | Before Step | Severity |
|----------------|--------------|-------------|----------|
| `sensor_before_fire` | `o2_sensor_read` | `action_piston_fire` | CRITICAL |
| `action_before_critic` | `action_piston_fire` | `critic_piston_fire` | CRITICAL |
| `critic_before_camshaft` | `critic_piston_fire` | `camshaft_execute` | CRITICAL |
| `governor_at_boundaries` | `governor_budget_check` | `action_piston_fire` | CRITICAL |
| `flywheel_write_last_scavenge` | `egr_scavenge` | `flywheel_write_lesson` | CRITICAL |
| `flywheel_write_last_kinetic` | `gearing_evaluate` | `flywheel_write_stroke` | CRITICAL |

All default constraints are CRITICAL severity — violating them blocks execution. Future extensions may add WARNING-level constraints for optional optimizations.

### 4.9 State Interactions

| FSM State | Timing Gear Activity |
|-----------|---------------------|
| **All transitions** | `request_transition()` validates and approves/rejects every state change. |
| **Entry to any state** | `begin_state_sequence()` loads the Firing Order for that state and resets the phase counter. |
| **Within any state** | `advance_phase()` validates each component activation against the expected sequence. |

### 4.10 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| Illegal FSM transition attempted | `EST03` | CRITICAL | Transition blocked. Governor halts for Crew Chief inspection. This is a code defect, not a runtime error. |
| Out-of-order phase execution (CRITICAL constraint) | `EST03` | CRITICAL | Phase blocked. Governor halts. Code defect. |
| Out-of-order phase execution (WARNING constraint) | — | WARNING | Phase allowed but logged. Oil Galley records the violation for post-run analysis. |

### 4.11 Implementation Notes

#### Transition Validation

`request_transition()` is a simple lookup:

```
def request_transition(from, to, trigger):
    if (from, to) in LEGAL_TRANSITIONS or (from == ANY and to == IDLE and trigger starts with "governor"):
        self.previous_state = self.current_state
        self.current_state = to
        self.oil_galley.emit(STATE_TRANSITION signal)
        return TransitionResult(approved=true, ...)
    else:
        self.oil_galley.emit(STATE_INVALID_TRANSITION signal)
        return TransitionResult(approved=false, error="Illegal transition from {from} to {to}")
```

#### Phase Tracking

`stroke_phase` is an integer index into the current state's sequence array. `advance_phase(step_name)` checks:

```
expected = STATE_SEQUENCES[current_state][stroke_phase]
if step_name == expected:
    stroke_phase += 1
    return PhaseResult(approved=true)
else:
    return PhaseResult(approved=false, expected_step=expected)
```

#### Stub Handling in Phase 1

Steps that correspond to unbuilt components (e.g., `radiator_check`, `critic_piston_fire`, `camshaft_execute`) are registered as **stubs** — functions that immediately return success with no side effects. The Timing Gear tracks them as completed steps. When the real components are installed in later volumes, the stubs are replaced with real implementations. The Timing Gear's logic does not change.

### 4.12 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Legal transition** | Request IDLE → INTAKE with trigger "ignition" | `approved=true`. `current_state` is INTAKE. `STATE_TRANSITION` signal emitted. |
| **Illegal transition** | Request IDLE → POWER | `approved=false`. `current_state` remains IDLE. `STATE_INVALID_TRANSITION` signal emitted. |
| **Governor override** | Request POWER → IDLE with trigger "governor_shutdown" | `approved=true`. Override is always legal from any state. |
| **All legal transitions** | Test every row in the transition table | All return `approved=true`. |
| **All illegal transitions** | Test every combination NOT in the transition table | All return `approved=false`. |
| **Phase sequence correct** | Enter POWER. Advance through fuel_map_route → action_piston_fire → thermal_sensor_read. | All three `advance_phase()` calls return `approved=true`. `is_phase_complete(POWER)` returns true. |
| **Phase sequence violation** | Enter POWER. Attempt action_piston_fire before fuel_map_route. | `advance_phase("action_piston_fire")` returns `approved=false`, `expected_step="fuel_map_route"`. |
| **Constraint enforcement** | Register `sensor_before_fire`. Attempt `action_piston_fire` without completing `o2_sensor_read`. | `check_constraints("action_piston_fire")` returns a violation. |
| **Transition history** | Perform 5 transitions. | `get_transition_history()` returns 5 records in chronological order with correct states and triggers. |
| **State reset** | Perform transitions, then reset. | `current_state` is IDLE. `get_transition_history()` is empty. |

#### Acceptance Criteria

**State Transition (Vol.0 §29.3):**
Given the FSM is in state EXHAUST and `is_error` is false, when `request_transition(EXHAUST, KINETIC, "clean_burn")` is called, then the FSM moves to KINETIC and a `STATE_TRANSITION` signal is emitted with `from=EXHAUST`, `to=KINETIC`.

**Exhaust Handling (Vol.0 §29.2):**
Given the FSM is in state INTAKE, when `request_transition(INTAKE, KINETIC, "shortcut")` is called, then `approved` is false, `EST03` is the exhaust code, and the state remains INTAKE.

---

**The Timing Gear is built fourth because it governs the sequence that the Main Journal will follow.** Without the Timing Gear, the Main Journal is just a loop with no rules — it could fire the Piston before checking the sensors, or skip the Exhaust phase entirely. The Timing Gear is the law of the engine. It ensures that every revolution follows the same precise sequence, every time, without exception.

---

## Section 5: The First Fuel Adapter

### 5.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | First Fuel Adapter |
| **Software Equivalent** | LLM provider client / API wrapper |
| **Module** | `fuel` |
| **Phase** | 1 |
| **Dependencies** | Fuel Specification (Vol.0 §13), Tune File Schema (Vol.0 §12) |
| **Dependents** | Action Piston (Vol.2), Critic Piston (Vol.2), Radiator (Vol.4), EGR (Vol.2) |

### 5.2 Mechanical Analogy

A fuel adapter in a physical engine is the **interface between the fuel supply and the engine's fuel system** — the fitting, the regulator, the injector rail that takes fuel from a tank and delivers it in the exact pressure, volume, and timing the engine requires. Different fuel types (gasoline, ethanol, diesel) require different adapters, but the engine's combustion chamber doesn't change — it just receives a properly conditioned charge.

### 5.3 Software Definition

The First Fuel Adapter is the **first concrete implementation** of the Fuel Specification interface (Vol.0 §13). It connects the engine to one real LLM provider so that the Crankshaft can actually fire a Power stroke.

This is not a generic component — it is a **specific adapter for a specific provider**, built to prove that the Fuel Specification works in practice. Once this adapter passes all interface tests, the engine has a confirmed fuel supply and can start turning.

The builder selects which provider to implement first based on what they have access to. The specification does not mandate a provider. The adapter must:

1. Implement every method in the `FuelAdapter` interface (Vol.0 §13.1).
2. Translate between `FuelRequest`/`FuelResponse` and the provider's native API.
3. Handle authentication using credentials provided at startup.
4. Normalize all provider errors to Dynamo Exhaust Codes.
5. Provide accurate token estimation.
6. Pass the health check at registration.

### 5.4 Interface Contract

The contract is the Fuel Specification from Vol.0 §13.1, reproduced here:

```
interface FuelAdapter {
    adapter_id:         string
    provider:           string
    model:              string
    bore:               int             // Context window size
    octane:             enum            // ECONOMY | REGULAR | PREMIUM | HIGH_PERFORMANCE

    send(prompt: FuelRequest) -> FuelResponse
    estimate_tokens(text: string) -> int
    health_check() -> bool
    get_rate_limits() -> RateLimitInfo
}
```

### 5.5 The `send()` Implementation Pattern

Regardless of provider, every Fuel Adapter's `send()` follows the same internal flow:

```
def send(request: FuelRequest) -> FuelResponse:
    start_time = now()
    
    try:
        // 1. Translate FuelRequest → provider-native request
        native_request = self.translate_request(request)
        
        // 2. Send to provider API (HTTP POST or equivalent)
        native_response = self.http_client.post(
            url = self.api_endpoint,
            headers = self.auth_headers,
            body = native_request,
            timeout = request timeout from Counterweight context
        )
        
        // 3. Check HTTP status
        if native_response.status != 200:
            return self.translate_error(native_response)
        
        // 4. Translate provider response → FuelResponse
        content = self.extract_content(native_response.body)
        token_usage = self.extract_token_usage(native_response.body)
        
        // 5. Calculate cost
        cost = self.calculate_cost(token_usage)
        
        // 6. Return standardized response
        return FuelResponse(
            success = true,
            content = content,
            prompt_tokens = token_usage.prompt,
            completion_tokens = token_usage.completion,
            latency_ms = now() - start_time,
            cost_usd = cost,
            error_code = null,
            error_message = null,
            provider_metadata = self.extract_metadata(native_response)
        )
        
    except TimeoutError:
        return FuelResponse(success=false, error_code="EFS01", 
                           error_message="Request timed out", latency_ms=now()-start_time, ...)
    except ConnectionError:
        return FuelResponse(success=false, error_code="EFS03",
                           error_message="Cannot reach provider", latency_ms=now()-start_time, ...)
    except Exception as e:
        return FuelResponse(success=false, error_code="EFS07",
                           error_message=str(e), latency_ms=now()-start_time, ...)
```

### 5.6 Error Normalization

Every provider returns errors differently. The Fuel Adapter normalizes them:

| Provider Condition | HTTP Status | Dynamo Exhaust Code |
|-------------------|-------------|---------------------|
| Request timed out | (none — connection timeout) | `EFS01` |
| Rate limit exceeded | 429 | `EFS02` |
| Server unreachable / DNS failure | (connection error) | `EFS03` |
| Invalid API key / expired token | 401, 403 | `EFS04` |
| Content policy violation | 400 (with policy flag) | `EFS05` |
| Model not found / deprecated | 404 | `EFS06` |
| Malformed response body | 200 (but body unparseable) | `EFS07` |
| Server error | 500, 502, 503 | `EFS07` (retryable via Counterweights) |

For `EFS02` (rate limited), the adapter extracts the `retry-after` header or equivalent and includes it in `provider_metadata` so the Counterweights can use it.

### 5.7 Token Estimation

The `estimate_tokens()` method provides a token count estimate for a given text string. This is used by the Intake Manifold (Vol.3) and O2 Sensor to calculate compression ratios before firing.

Options for implementation:

| Approach | Accuracy | Speed | Dependencies |
|----------|----------|-------|-------------|
| Provider's tokenizer library (e.g., `tiktoken` for OpenAI) | Exact | Fast | Requires provider-specific library |
| Approximate: `len(text) / 4` | Rough (±20%) | Instant | None |
| Approximate: word count × 1.3 | Moderate (±10%) | Fast | None |

For the MVP, **the approximate approach is acceptable**. The O2 Sensor uses it as a sanity check, not a precise measurement. The exact token count comes back in the `FuelResponse` after the call completes. The Thermal Sensor uses the exact count for cost calculation.

If the builder has access to the provider's tokenizer, they should use it. If not, `len(text) / 4` is a reasonable starting point for English text.

### 5.8 Health Check

`health_check()` sends a minimal prompt and verifies that a response is returned:

```
def health_check() -> bool:
    test_request = FuelRequest(
        system_prompt = null,
        user_prompt = "Respond with exactly: OK",
        max_completion_tokens = 10,
        temperature = 0
    )
    response = self.send(test_request)
    return response.success
```

The health check is called:
- At engine startup during Fuel Adapter registration.
- Optionally by the ECU when switching Fuel Sources mid-run (to verify the new source is live before routing to it).

It should be fast (small prompt, short response) and cheap (minimal tokens).

### 5.9 Cost Calculation

Cost is calculated using the pricing data from the Tune File:

```
cost_usd = (prompt_tokens / 1000 * cost_per_1k_prompt) 
         + (completion_tokens / 1000 * cost_per_1k_completion)
```

The Tune File stores per-adapter pricing (Vol.0 §12.1, `fuel.sources[].cost_per_1k_prompt` and `cost_per_1k_completion`). If pricing changes, the Crew Chief updates the Tune File — the adapter calculates based on whatever values are configured.

For local models with no monetary cost, both pricing fields are set to 0. The Thermal Sensor still tracks tokens and latency even when cost is zero.

### 5.10 Rate Limit Reporting

```
RateLimitInfo {
    requests_per_minute:    int | null
    tokens_per_minute:      int | null
    concurrent_max:         int | null
    source:                 enum        // CONFIG (from Tune File) | HEADER (from provider response headers) | UNKNOWN
}
```

Rate limits can come from:
1. The Tune File's `AdapterRateConfig` (static, configured by the Crew Chief).
2. The provider's response headers (dynamic, updated after each call — e.g., `x-ratelimit-remaining`).
3. Unknown (the adapter has no rate limit information — Counterweights operate in reactive mode).

The adapter returns the most accurate available information. If the provider includes rate limit headers, those override the Tune File values.

### 5.11 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| Health check fails at startup | — | CRITICAL | Adapter is not registered. If it's the only adapter, the engine cannot start. |
| Credentials missing at initialization | `EFS04` | CRITICAL | Adapter reports auth failure. Engine stalls on this source. |
| Provider API changes format without notice | `EFS07` | WARNING | Adapter can't parse response. Counterweights retry. If persistent, Fuel Map switches source. |

### 5.12 Implementation Notes

#### HTTP Client

The Fuel Adapter needs an HTTP client to call the provider's API. The builder selects the HTTP client appropriate to their language:

- Python: `httpx`, `aiohttp`, `requests`
- Rust: `reqwest`
- TypeScript/Node: `fetch`, `axios`
- Go: `net/http`

The HTTP client must support:
- Timeouts (per-request, configurable)
- Custom headers (for authentication)
- JSON request/response bodies
- TLS (all LLM APIs use HTTPS)

#### Credential Isolation

The Fuel Adapter stores credentials in a private field. It never exposes them through any public method, never includes them in `FuelResponse`, and never writes them to the StrokeObject. The `send()` method attaches credentials to the HTTP request headers internally — they never leave the adapter's boundary.

Per Vol.0 §23, if a Combustion Result somehow contains a credential (e.g., the LLM echoed back the API key from a poorly formatted prompt), the Shielding System (Vol.4) catches and redacts it. But the adapter's first line of defense is to never let credentials into the prompt.

#### Adapter Registration

At engine startup:
1. Read `fuel.sources` from the Tune File.
2. For each source, instantiate a Fuel Adapter with the provider, model, credentials, and config.
3. Call `health_check()`.
4. If healthy, register with the `FuelRegistry`.
5. If not healthy, log the failure and skip this adapter.

If no adapters register successfully, the engine cannot start. There is no fuel.

### 5.13 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Successful send** | Valid FuelRequest to a live/mock provider | `FuelResponse.success=true`, `content` is non-empty, `prompt_tokens > 0`, `completion_tokens > 0`, `cost_usd > 0` (or 0 for local models). |
| **Timeout handling** | FuelRequest to a provider that doesn't respond within timeout | `FuelResponse.success=false`, `error_code=EFS01`. |
| **Rate limit handling** | Trigger a 429 response from the provider (or mock it) | `FuelResponse.success=false`, `error_code=EFS02`, `provider_metadata` contains `retry_after` if available. |
| **Auth failure** | Send with invalid credentials | `FuelResponse.success=false`, `error_code=EFS04`. |
| **Content filter** | Send a prompt that triggers the provider's content filter | `FuelResponse.success=false`, `error_code=EFS05`. |
| **Token estimation** | Estimate tokens for a known string | Result is within ±30% of the actual token count (verified after a real call). |
| **Health check pass** | Provider is reachable and responding | `health_check()` returns true. |
| **Health check fail** | Provider is unreachable | `health_check()` returns false. |
| **Cost calculation** | Known token counts and pricing | `cost_usd` matches manual calculation to 4 decimal places. |
| **Credential isolation** | Send a request, inspect the FuelResponse | No credential data appears in any FuelResponse field. |

#### Integration Tests

| Test | Validates |
|------|-----------|
| **Real provider round-trip** | Send a real prompt to the real provider API. Verify response is parseable and FuelResponse fields are populated correctly. (Costs real tokens — use minimal prompt.) |
| **Registration with FuelRegistry** | Create adapter, register, verify `FuelRegistry.get(adapter_id)` returns it. |
| **Registration with failed health check** | Create adapter with bad credentials, attempt registration. Verify registration is rejected. |

#### Acceptance Criteria

**Contract Conformance (Vol.0 §29.1):**
Given a valid FuelRequest, when `send()` is called, then the FuelResponse conforms to the FuelResponse schema (Vol.0 §13.3) with all required fields populated.

**Exhaust Handling (Vol.0 §29.2):**
Given a provider that returns HTTP 429, when `send()` is called, then FuelResponse has `error_code=EFS02` and `success=false`.

---

**The First Fuel Adapter is built fifth because the Crankshaft needs fuel to turn.** The Flywheel stores state, the Oil Galley logs events, the Counterweights manage the firing rate, the Timing Gear enforces sequence — but without a Fuel Adapter, there is nothing to fire. The First Fuel Adapter is the engine's first sip of fuel. Once it's mounted and passes its health check, the engine can attempt its first power stroke.

---

## Section 6: The Main Journal

### 6.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Main Journal |
| **Software Equivalent** | Core orchestration loop, state machine executor |
| **Module** | `crankshaft` |
| **Phase** | 1 |
| **Dependencies** | StrokeObject (Vol.0 §9), Flywheel (Vol.1 §1), Timing Gear (Vol.1 §4), Oil Galley (Vol.1 §2) |
| **Dependents** | Crankshaft Assembly (Vol.1 §7) |

### 6.2 Mechanical Analogy

In a physical engine, the main journal is the **central bearing surface of the crankshaft** — the polished, precision-ground surface that the crankshaft rotates on. It sits in the main bearings of the engine block. Every revolution of the crankshaft passes through the main journal. If the main journal is damaged, misaligned, or poorly lubricated, the engine seizes.

The main journal doesn't produce power. It is the **axis around which all power is transmitted**. Everything rotates on it.

### 6.3 Software Definition

The Main Journal is the **core orchestration loop** — the `while` loop that drives the engine through its FSM states. It is the innermost code of the Crankshaft. Every revolution passes through the Main Journal. It:

1. Reads the current FSM state from the Timing Gear.
2. Dispatches to the appropriate handler for that state.
3. Each handler activates components in the Firing Order sequence (validated by the Timing Gear).
4. After each handler completes, the Main Journal requests the next state transition.
5. Between states, it triggers Flywheel writes, telemetry emissions, and Governor checks.
6. It continues rotating until the FSM reaches IDLE (goal met or Governor shutdown).

The Main Journal is the only component that drives the loop. No other component calls the Main Journal — the Main Journal calls every other component.

### 6.4 Interface Contract

```
interface MainJournal {
    // === Configuration ===
    flywheel:           Flywheel
    timing_gear:        TimingGear
    oil_galley:         OilGalley
    counterweights:     Counterweights
    fuel_registry:      FuelRegistry
    tune_file:          TuneFile
    
    // Components (installed via register methods — stubs in Phase 1)
    intake_handler:     IntakeHandler | StubHandler
    power_handler:      PowerHandler | StubHandler
    exhaust_handler:    ExhaustHandler | StubHandler
    scavenge_handler:   ScavengeHandler | StubHandler
    kinetic_handler:    KineticHandler | StubHandler
    governor:           Governor | StubGovernor

    // === Core Loop ===
    rotate(spark: string) -> RunResult
        // The master loop. Accepts the user's goal (Spark) and rotates the Crankshaft
        // until the FSM reaches IDLE.
        // Returns a RunResult containing the final Kinetic Output and telemetry summary.

    // === State Handlers ===
    handle_intake(stroke: StrokeObject) -> StrokeObject
        // Executes the INTAKE state's Firing Order steps.
        // Builds the Cylinder Charge.

    handle_power(stroke: StrokeObject) -> StrokeObject
        // Executes the POWER state's Firing Order steps.
        // Fires the Piston via the Counterweights.

    handle_exhaust(stroke: StrokeObject) -> StrokeObject
        // Executes the EXHAUST state's Firing Order steps.
        // Evaluates the Combustion Result.

    handle_scavenge(stroke: StrokeObject) -> StrokeObject
        // Executes the SCAVENGE state's Firing Order steps.
        // Processes exhaust into a lesson.

    handle_kinetic(stroke: StrokeObject) -> StrokeObject
        // Executes the KINETIC state's Firing Order steps.
        // Evaluates goal completion. Executes tool actions if approved.

    // === Component Registration ===
    register_intake(handler: IntakeHandler) -> void
    register_power(handler: PowerHandler) -> void
    register_exhaust(handler: ExhaustHandler) -> void
    register_scavenge(handler: ScavengeHandler) -> void
    register_kinetic(handler: KineticHandler) -> void
    register_governor(governor: Governor) -> void
        // Allows later volumes to replace stub handlers with real components.

    // === Control ===
    pause() -> bool
        // Pauses the loop after the current stroke completes. Pit road.
    resume() -> bool
        // Resumes from pit road.
    kill() -> bool
        // Immediate stop. Attempts to complete current stroke, then exits.
}
```

### 6.5 Sub-Object Definitions

#### RunResult

The final output of a complete engine run.

```
RunResult {
    success:            bool            // Did the engine achieve the goal?
    goal:               string          // The original Spark
    kinetic_output:     object | null   // The final deliverable (if goal met)
    cycles_completed:   int             // Total rotations
    total_cost:         float           // Cumulative cost (USD)
    total_latency:      int             // Cumulative latency (ms)
    total_tokens:       int             // Cumulative tokens
    clean_burns:        int             // Strokes without errors
    exhaust_events:     int             // Strokes with errors
    egr_recoveries:     int             // Successful recoveries after EGR
    shutdown_reason:    string | null   // If not success: "governor_cycle_limit", "governor_cost_redline", etc.
    final_stroke_id:    string          // The last stroke executed
    run_id:             string          // Unique run identifier
}
```

#### StubHandler

A placeholder handler for components not yet built. Returns immediately with minimal default behavior.

```
StubHandler {
    handle(stroke: StrokeObject) -> StrokeObject
        // Returns the stroke unchanged (or with minimal required fields set).
        // Logs a STUB_INVOKED signal to the Oil Galley.
}
```

#### StubGovernor

A placeholder Governor that never shuts down the engine. Checks nothing. Returns "all clear" on every budget check. In Phase 1, the Governor limits come from the `rotate()` method's own cycle counter as a safety net.

```
StubGovernor {
    check() -> GovernorStatus
        // Returns: no warnings, no shutdown, infinite budget remaining.
}
```

### 6.6 The `rotate()` Method — Core Loop

This is the heart of the engine. Pseudocode for the complete rotation loop:

```
def rotate(spark: string) -> RunResult:
    // === IGNITION ===
    run_id = generate_run_id()
    self.flywheel.initialize(run_id, storage_backend)
    self.oil_galley.emit(LIFECYCLE_IGNITION, goal=spark)
    self.timing_gear.request_transition(IDLE, INTAKE, "ignition: " + truncate(spark))
    
    cycle = 0
    is_running = true
    latest_kinetic_output = null
    
    // === MAIN LOOP ===
    while is_running:
        cycle += 1
        stroke_number = 0
        
        // --- Safety net (Phase 1 only, replaced by real Governor in Vol.4) ---
        if cycle > self.tune_file.governor.max_cycles:
            self.oil_galley.emit(GOVERNOR_SHUTDOWN, reason="cycle_limit")
            self.timing_gear.request_transition(current_state, IDLE, "governor_shutdown: cycle_limit")
            is_running = false
            break
        
        // --- Create StrokeObject for this cycle ---
        stroke = StrokeObject.new(
            stroke_id = format("C{:02d}-S{:02d}", cycle, 1),
            cycle_number = cycle,
            user_goal = spark,
            current_state = self.timing_gear.get_current_state(),
            metadata = { run_id, engine_version, ... }
        )
        
        // --- INTAKE ---
        self.timing_gear.begin_state_sequence(INTAKE)
        stroke = self.handle_intake(stroke)
        self.timing_gear.request_transition(INTAKE, POWER, "charge_ready")
        
        // --- POWER ---
        self.timing_gear.begin_state_sequence(POWER)
        stroke = self.handle_power(stroke)
        self.timing_gear.request_transition(POWER, EXHAUST, "combustion_complete")
        
        // --- EXHAUST ---
        self.timing_gear.begin_state_sequence(EXHAUST)
        stroke = self.handle_exhaust(stroke)
        
        if stroke.exhaust.is_error:
            // --- SCAVENGE ---
            self.timing_gear.request_transition(EXHAUST, SCAVENGE, 
                "exhaust_detected: " + stroke.exhaust.exhaust_code)
            self.timing_gear.begin_state_sequence(SCAVENGE)
            stroke = self.handle_scavenge(stroke)
            self.timing_gear.request_transition(SCAVENGE, INTAKE, "scavenged: next rotation")
            
            // Commit the stroke to Flywheel
            stroke.timestamp_completed = now()
            self.flywheel.append_stroke(stroke)
            self.flywheel.update_run_metadata(...)
            
            // Continue to next rotation (loop back to while)
            continue
        
        // --- KINETIC ---
        self.timing_gear.request_transition(EXHAUST, KINETIC, "clean_burn")
        self.timing_gear.begin_state_sequence(KINETIC)
        stroke = self.handle_kinetic(stroke)
        
        // Commit the stroke
        stroke.timestamp_completed = now()
        self.flywheel.append_stroke(stroke)
        self.flywheel.update_run_metadata(...)
        
        // Checkpoint if interval reached
        if cycle % self.tune_file.engine.checkpoint_interval == 0:
            self.flywheel.save_checkpoint(build_checkpoint(stroke))
            self.oil_galley.emit(LIFECYCLE_CHECKPOINT, cycle=cycle)
        
        // Check goal completion
        if stroke.is_goal_met:
            latest_kinetic_output = stroke.kinetic.output_data
            self.timing_gear.request_transition(KINETIC, IDLE, "goal_achieved")
            is_running = false
        else:
            self.timing_gear.request_transition(KINETIC, INTAKE, "next_rotation")
    
    // === SHUTDOWN ===
    self.flywheel.flush()
    run_metadata = self.flywheel.get_run_metadata()
    self.oil_galley.emit(LIFECYCLE_IDLE, 
        cycles=run_metadata.cycle_count, cost=run_metadata.total_cost)
    self.oil_galley.shutdown()
    
    return RunResult(
        success = latest_kinetic_output is not null,
        goal = spark,
        kinetic_output = latest_kinetic_output,
        cycles_completed = run_metadata.cycle_count,
        total_cost = run_metadata.total_cost,
        ...
    )
```

### 6.7 State Handler Details (Phase 1)

In Phase 1, most state handlers use stubs. Here's what each handler does with real components vs. stubs:

#### handle_intake (Phase 1: Simplified)

```
def handle_intake(stroke):
    // Phase 1: No Intake Manifold, no Fuel Injector, no O2 Sensor, no Radiator.
    // Build a minimal Cylinder Charge directly from the goal and Flywheel history.
    
    self.timing_gear.advance_phase("flywheel_read")
    history = self.flywheel.get_history(last_n=5)
    
    self.timing_gear.advance_phase("radiator_check")        // stub — no-op
    self.timing_gear.advance_phase("intake_manifold_build")  // stub — no-op
    
    self.timing_gear.advance_phase("fuel_injector_inject")
    // Phase 1 simplified mixing: concatenate goal + history summaries + lessons
    lessons = self.flywheel.get_active_lessons(max_age_cycles=5)
    charge_text = build_simple_charge(stroke.user_goal, history, lessons)
    stroke.cylinder_charge.compressed_context = charge_text
    stroke.cylinder_charge.token_count = estimate_tokens(charge_text)
    
    self.timing_gear.advance_phase("o2_sensor_read")         // stub — assume nominal
    self.timing_gear.advance_phase("ecu_pre_fire_check")     // stub — use default fuel source
    self.timing_gear.advance_phase("governor_budget_check")  // stub governor — always OK
    
    return stroke
```

#### handle_power (Phase 1: Real — uses Counterweights and Fuel Adapter)

```
def handle_power(stroke):
    self.timing_gear.advance_phase("fuel_map_route")
    // Phase 1: no Fuel Map — use default fuel source from Tune File
    adapter = self.fuel_registry.get(self.tune_file.fuel.default_source)
    stroke.combustion.fuel_source = adapter.model
    stroke.combustion.fuel_adapter = adapter.adapter_id
    
    self.timing_gear.advance_phase("action_piston_fire")
    // Phase 1: no Piston assembly — call the Fuel Adapter directly via Counterweights
    fuel_request = FuelRequest(
        system_prompt = stroke.combustion.persona_crown or "You are a helpful assistant.",
        user_prompt = stroke.cylinder_charge.compressed_context,
        max_completion_tokens = null,
        temperature = null
    )
    
    retry_result = self.counterweights.execute_with_retry(
        operation = lambda: adapter.send(fuel_request),
        context = RetryContext(adapter.adapter_id, stroke.stroke_id, ...)
    )
    
    if retry_result.success:
        response = retry_result.result
        stroke.combustion.raw_output = response.content
        stroke.thermal.prompt_tokens = response.prompt_tokens
        stroke.thermal.completion_tokens = response.completion_tokens
        stroke.thermal.total_tokens = response.prompt_tokens + response.completion_tokens
        stroke.thermal.latency_ms = response.latency_ms
        stroke.thermal.cost_usd = response.cost_usd
    else:
        stroke.exhaust.is_error = true
        stroke.exhaust.exhaust_code = retry_result.exhaust_code
        stroke.exhaust.exhaust_severity = "CRITICAL"
    
    self.timing_gear.advance_phase("thermal_sensor_read")
    // Phase 1: thermal tracking done inline above. Real Thermal Sensor in Vol.4.
    stroke.thermal.cumulative_cost = self.flywheel.get_run_metadata().total_cost + stroke.thermal.cost_usd
    stroke.thermal.cumulative_latency = self.flywheel.get_run_metadata().total_latency + stroke.thermal.latency_ms
    
    return stroke
```

#### handle_exhaust (Phase 1: Simplified)

```
def handle_exhaust(stroke):
    self.timing_gear.advance_phase("knock_sensor_read")
    // Phase 1: no Knock Sensor — skip hallucination detection
    
    self.timing_gear.advance_phase("critic_piston_fire")
    // Phase 1: no Critic Piston — accept all non-error output as clean
    if not stroke.exhaust.is_error:
        stroke.exhaust.critic_evaluation.passed = true
        stroke.exhaust.critic_evaluation.confidence = 1.0
    
    self.timing_gear.advance_phase("exhaust_classify")
    // Already classified in handle_power if there was a Fuel Source error.
    // In Phase 1, if the Fuel Source returned content, we assume it's valid.
    
    return stroke
```

#### handle_scavenge (Phase 1: Simplified)

```
def handle_scavenge(stroke):
    self.timing_gear.advance_phase("egr_scavenge")
    // Phase 1: no EGR — create a basic lesson from the error
    lesson = Lesson(
        source_stroke_id = stroke.stroke_id,
        exhaust_code = stroke.exhaust.exhaust_code,
        summary = "Fuel Source error: " + (stroke.exhaust.exhaust_code or "unknown"),
        instruction = "Previous attempt failed with: " + (stroke.combustion.raw_output or stroke.exhaust.exhaust_code or "unknown error"),
        created_at = now(),
        times_applied = 0
    )
    
    self.timing_gear.advance_phase("flywheel_write_lesson")
    self.flywheel.append_lesson(lesson)
    
    self.timing_gear.advance_phase("ecu_check_adaptation")
    // Phase 1: no ECU — skip adaptation
    
    return stroke
```

#### handle_kinetic (Phase 1: Simplified)

```
def handle_kinetic(stroke):
    self.timing_gear.advance_phase("gearing_evaluate")
    // Phase 1: simple goal evaluation — check if the output contains something useful
    // Real Gearing logic will use LLM-based evaluation. Phase 1 uses a simple heuristic:
    // If the Combustion Result is non-empty and non-error, mark as potentially met.
    // For Phase 1 testing, the goal is met if the output is non-empty.
    if stroke.combustion.raw_output and len(stroke.combustion.raw_output) > 0:
        stroke.is_goal_met = true
        stroke.kinetic.output_produced = true
        stroke.kinetic.output_type = "text"
        stroke.kinetic.output_summary = truncate(stroke.combustion.raw_output, 200)
        stroke.kinetic.output_data = stroke.combustion.raw_output
    
    self.timing_gear.advance_phase("camshaft_execute")
    // Phase 1: no Camshaft — skip tool execution
    
    self.timing_gear.advance_phase("flywheel_write_stroke")
    // Handled by the main loop after handle_kinetic returns
    
    self.timing_gear.advance_phase("governor_post_stroke_check")
    // Phase 1 stub governor — always OK
    
    return stroke
```

### 6.8 Phase 1 Simplified Charge Builder

The `build_simple_charge()` function is a temporary implementation used until the Intake Manifold and Fuel Injector are built in Vol.3:

```
def build_simple_charge(goal: string, history: list[StrokeObject], lessons: list[Lesson]) -> string:
    parts = []
    
    // Goal
    parts.append("GOAL: " + goal)
    
    // Previous results (if any)
    if history:
        parts.append("\nPREVIOUS ATTEMPTS:")
        for stroke in history[-3:]:  // Last 3 only
            if stroke.combustion.raw_output:
                parts.append("- Cycle " + str(stroke.cycle_number) + ": " + 
                           truncate(stroke.combustion.raw_output, 500))
    
    // Lessons (if any)
    if lessons:
        parts.append("\nLESSONS FROM PREVIOUS FAILURES:")
        for lesson in lessons[-3:]:  // Last 3 only
            parts.append("- " + lesson.instruction)
    
    return "\n".join(parts)
```

This is intentionally crude. It gets the engine turning. The real context management system (Vol.3) will be far more sophisticated.

### 6.9 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| Timing Gear rejects a transition | `EST03` | CRITICAL | Engine cannot continue. Log full diagnostic. Return RunResult with success=false. |
| Flywheel write fails during rotation | `EST01` | CRITICAL | Engine enters degraded mode per §1.10. Continues without persistence. |
| All Fuel Adapters are down | `EFS03` | CRITICAL | Every power stroke fails. Counterweights exhaust retries. EGR cannot help (it's a network problem, not a logic problem). After max_consecutive_failures, the safety-net cycle limit stops the engine. |
| Unhandled exception in a handler | — | CRITICAL | Catch at the rotate() level. Log the full exception to Oil Galley. Attempt one more rotation. If it fails again, stop the engine and return RunResult with the error. |

### 6.10 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Single rotation — success** | Spark = "Say hello". Mock Fuel Adapter returns "Hello!". | `rotate()` completes in 1 cycle. `RunResult.success=true`. `kinetic_output` = "Hello!". |
| **Multiple rotations — success after failure** | Mock adapter fails on first call (timeout), succeeds on second. | Cycle 1 SCEVENGEs. Cycle 2 succeeds. `RunResult.success=true`, `cycles_completed=2`. |
| **Governor cycle limit** | max_cycles=3. Mock adapter always times out. | Engine stops after 3 cycles. `RunResult.success=false`, `shutdown_reason` contains "cycle_limit". |
| **State transitions are correct** | Run a single successful rotation. | Timing Gear history shows: IDLE→INTAKE→POWER→EXHAUST→KINETIC→IDLE. |
| **State transitions with scavenge** | First cycle fails, second succeeds. | Cycle 1: IDLE→INTAKE→POWER→EXHAUST→SCAVENGE→INTAKE. Cycle 2: INTAKE→POWER→EXHAUST→KINETIC→IDLE. |
| **Flywheel records every stroke** | 3 cycles complete. | `flywheel.stroke_count()` == 3. All StrokeObjects are retrievable by ID. |
| **Telemetry emission** | Single rotation. | Oil Galley received `LIFECYCLE_IGNITION`, at least one `STATE_TRANSITION`, and `LIFECYCLE_IDLE`. |
| **Pause and resume** | Start rotation, pause after cycle 1, resume. | Engine pauses. On resume, continues from cycle 2. Final result reflects all cycles. |
| **Kill** | Start rotation, kill after cycle 1. | Engine stops immediately. RunResult contains partial data. |
| **Cumulative thermal tracking** | 3 cycles with known costs. | `RunResult.total_cost` == sum of all 3 stroke costs. |

#### Acceptance Criteria

**State Transition (Vol.0 §29.3):**
Given the engine is running, every FSM transition recorded in the Timing Gear's history corresponds to a legal entry in the transition table (Vol.0 §14.2).

**Idempotent Checkpoint (Vol.0 §29.6):**
Given the engine completed 3 cycles and a checkpoint exists at cycle 3, when the process is killed and `rotate()` is called again, then the engine loads the checkpoint and resumes without re-executing cycles 1–3. (Note: full checkpoint resume requires Phase 1 to be complete — the rotate() method must check for existing checkpoints at startup.)

---

**The Main Journal is built sixth because it wires together everything built in sections 1–5.** It is the first piece of code that makes the engine turn. When the Main Journal's `rotate()` method runs for the first time with a real Fuel Adapter, the engine comes to life.

---

## Section 7: The Crankshaft Assembly

### 7.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Crankshaft (Assembly) |
| **Software Equivalent** | Engine runtime / application entry point |
| **Module** | `crankshaft` |
| **Phase** | 1 (final component) |
| **Dependencies** | Main Journal (§6), Counterweights (§3), Timing Gear (§4), Oil Galley (§2), Flywheel (§1), First Fuel Adapter (§5), Tune File Schema (Vol.0 §12), StrokeObject (Vol.0 §9) |
| **Dependents** | Everything in Volumes 2–6. The Crankshaft is the foundation that all subsequent components bolt onto. |

### 7.2 Mechanical Analogy

The Crankshaft assembly is not a new part — it is the **completed installation** of the main journal into the block with all bearings seated, counterweights bolted on, timing gear meshed, and oil galleys pressurized. It is the moment the mechanic torques the last main cap, spins the crankshaft by hand, and confirms it rotates freely.

### 7.3 Software Definition

The Crankshaft is the **assembled, ready-to-run engine core**. It is the public-facing class that external code (the chassis, the Ignition Switch) interacts with. It encapsulates the Main Journal, Flywheel, Oil Galley, Timing Gear, Counterweights, and Fuel Registry behind a clean API.

The Crankshaft handles:
1. **Initialization** — Loading the Tune File, setting up the Flywheel backend, initializing the Oil Galley, registering Fuel Adapters, and wiring all components together.
2. **Ignition** — Accepting a Spark (goal) and delegating to the Main Journal's `rotate()`.
3. **Control** — Exposing `pause()`, `resume()`, and `kill()` for the chassis.
4. **Diagnostics** — Exposing the OBD-II Port (in Phase 1: the Oil Galley's output).

### 7.4 Interface Contract

```
interface Crankshaft {
    // === Ignition ===
    ignite(goal: string, tune_file_path: string | null) -> RunResult
        // The public entry point. The Ignition Switch.
        // 1. Loads and validates the Tune File (or uses defaults).
        // 2. Initializes all internal components.
        // 3. Registers Fuel Adapters from the Tune File.
        // 4. Calls MainJournal.rotate(goal).
        // 5. Returns the RunResult.

    ignite_from_checkpoint(tune_file_path: string | null) -> RunResult
        // Resumes a previous run from the last Flywheel checkpoint.
        // 1. Loads the Flywheel for the previous run_id.
        // 2. Loads the latest checkpoint.
        // 3. Resumes the Main Journal from the checkpoint's stroke.
        // 4. Returns the RunResult.

    // === Control ===
    pause() -> bool
        // Delegates to MainJournal.pause().

    resume() -> bool
        // Delegates to MainJournal.resume().

    kill() -> bool
        // Delegates to MainJournal.kill().

    // === Diagnostics ===
    get_telemetry(last_n: int | null) -> list[LogEntry]
        // Returns recent telemetry from the Oil Galley.

    get_run_status() -> RunStatus
        // Returns the current state of the engine (running, paused, idle, etc.).

    // === Configuration ===
    register_component(component_type: string, component: object) -> bool
        // Allows later volumes to register real components (Pistons, EGR, etc.)
        // replacing the stubs installed during Phase 1 assembly.
}
```

### 7.5 Sub-Object Definitions

#### RunStatus

```
RunStatus {
    state:              enum            // IDLE | RUNNING | PAUSED | SHUTTING_DOWN
    current_fsm_state:  enum | null     // Current FSM state (null if IDLE)
    cycle:              int             // Current cycle number (0 if IDLE)
    run_id:             string | null   // Current run ID (null if IDLE)
    thermal_summary: {
        cost:           float
        latency_ms:     int
        tokens:         int
    }
}
```

### 7.6 Initialization Sequence

When `ignite()` is called:

```
1. LOAD TUNE FILE
   - If tune_file_path provided, load and validate it.
   - If not provided or validation fails, use fail-safe defaults (Vol.0 §12.2).
   - Log the Tune File version and settings to Oil Galley.

2. INITIALIZE OIL GALLEY
   - First component up. Must be alive before anything else can emit.
   - Configure verbosity, output mode, file path from Tune File.

3. INITIALIZE FLYWHEEL
   - Generate run_id.
   - Set up StorageBackend (default: LocalFileBackend).
   - Initialize for the new run.

4. INITIALIZE TIMING GEAR
   - Load FSM transition table and Firing Order sequences.
   - Register default timing constraints.
   - Set initial state to IDLE.

5. REGISTER FUEL ADAPTERS
   - For each source in tune_file.fuel.sources:
     a. Instantiate the Fuel Adapter with credentials from environment.
     b. Call health_check().
     c. If healthy, register with FuelRegistry.
     d. If not healthy, log warning and skip.
   - If no adapters registered → ERROR. Cannot start. Return failure.

6. INITIALIZE COUNTERWEIGHTS
   - Load rate configs from Tune File per adapter.
   - Wire to Oil Galley for telemetry.

7. ASSEMBLE MAIN JOURNAL
   - Wire: Flywheel, Timing Gear, Oil Galley, Counterweights, FuelRegistry, TuneFile.
   - Install stub handlers for INTAKE, EXHAUST, SCAVENGE, KINETIC.
   - Install Phase 1 simplified POWER handler (real Fuel Adapter call).
   - Install stub Governor.

8. IGNITE
   - Call main_journal.rotate(goal).

9. RETURN
   - Return the RunResult from rotate().
```

### 7.7 Component Wiring Diagram

```
                         ┌─────────────┐
                         │ Crankshaft  │ (public API)
                         │  .ignite()  │
                         └──────┬──────┘
                                │
                         ┌──────▼──────┐
                         │Main Journal │ (core loop)
                         │  .rotate()  │
                         └──────┬──────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
       ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐
       │ Timing Gear │  │Counterweights│  │  Oil Galley │
       │ (sequence)  │  │ (rate/retry) │  │ (telemetry) │
       └─────────────┘  └──────┬──────┘  └─────────────┘
                               │
                        ┌──────▼──────┐
                        │Fuel Adapter │
                        │(LLM calls)  │
                        └─────────────┘
                               │
                        ┌──────▼──────┐
                        │  Flywheel   │
                        │  (state)    │
                        └─────────────┘
```

All data flows through StrokeObjects. All telemetry flows through the Oil Galley. All timing flows through the Timing Gear. All retries flow through the Counterweights.

### 7.8 Failure Modes

| Failure | Severity | Engine Response |
|---------|----------|-----------------|
| Tune File fails validation | CRITICAL | Engine does not start. Returns error describing the invalid field. |
| No Fuel Adapters register | CRITICAL | Engine does not start. Returns error: "No fuel sources available." |
| Oil Galley fails to initialize | WARNING | Engine starts with STDOUT-only logging. Degraded observability. |
| Flywheel backend fails to initialize | CRITICAL | Engine does not start. Cannot persist state. |
| Main Journal's rotate() throws unhandled exception | CRITICAL | Crankshaft catches it, logs to Oil Galley, flushes Flywheel, returns RunResult with error. |

### 7.9 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Initialization with valid Tune File** | Valid Tune File, working Fuel Adapter mock | All components initialized. No errors. Engine ready to ignite. |
| **Initialization with no Tune File** | No path provided | Engine initializes with fail-safe defaults. Logs a notice. |
| **Initialization with bad Tune File** | Invalid JSON / missing required fields | Engine does not start. Error message identifies the problem. |
| **No Fuel Sources** | Tune File lists sources, but all health checks fail | Engine does not start. Error: "No fuel sources available." |
| **Full ignition cycle** | Valid Tune File, working mock adapter | `ignite()` returns RunResult with success=true after 1+ cycles. |
| **Pause/Resume** | Ignite, pause after cycle 1, resume | Engine pauses. On resume, completes the goal. |
| **Kill** | Ignite, kill mid-rotation | Engine stops. RunResult contains partial data. |
| **Get telemetry** | After a completed run | `get_telemetry()` returns log entries including LIFECYCLE_IGNITION and LIFECYCLE_IDLE. |
| **Get run status while running** | During an active run | `get_run_status()` returns state=RUNNING with accurate cycle count and thermal summary. |

#### Acceptance Criteria

**Crate Engine Quickstart (Vol.0 §33.2):**
Given a valid Tune File and working Fuel Source credentials, when `Crankshaft.ignite("Say hello")` is called, then a RunResult is returned within the Tune File's time_redline_ms, with `success=true` and a non-empty `kinetic_output`.

**Cold Start (Constraint C8, Vol.0 §4):**
Given no prior run history (empty Flywheel), when `ignite()` is called, then the engine starts and completes at least one rotation without error.

---

## Section 8: Volume 1 Integration Test — First Start

### 8.1 Purpose

This is the **first engine start**. The moment we bolt all Phase 1 components together and turn the key. The goal is not to solve complex problems — it is to confirm that the Crankshaft rotates, the Flywheel stores state, the Oil Galley records telemetry, the Counterweights manage retries, the Timing Gear enforces sequence, and the Fuel Adapter successfully sends and receives from a real LLM provider.

### 8.2 Test Environment

| Item | Requirement |
|------|-------------|
| **Fuel Source** | At least one working LLM API (any provider). Economy tier is sufficient. |
| **Storage** | Local filesystem (LocalFileBackend). |
| **Tune File** | Minimal configuration: 1 fuel source, max_cycles=10, cost_redline=$1.00, verbosity=VERBOSE. |
| **Valves** | None (no tool use in Phase 1). |

### 8.3 Integration Test Suite

#### Test 1: Cold Start — Single Rotation

| Field | Value |
|-------|-------|
| **Goal** | "Respond with exactly: ENGINE_START_CONFIRMED" |
| **Expected Cycles** | 1 |
| **Validates** | Ignition → INTAKE → POWER → EXHAUST → KINETIC → IDLE sequence completes. Flywheel contains 1 StrokeObject. Oil Galley contains LIFECYCLE_IGNITION and LIFECYCLE_IDLE. RunResult.success == true. |

#### Test 2: Multi-Rotation with Scavenge

| Field | Value |
|-------|-------|
| **Setup** | Configure mock Fuel Adapter to fail (timeout) on first call, succeed on second. |
| **Goal** | "Respond with exactly: ENGINE_RECOVERY_CONFIRMED" |
| **Expected Cycles** | 2 (first fails and scavenges, second succeeds) |
| **Validates** | SCAVENGE state is reached on Cycle 1. Lesson is written to Flywheel. Cycle 2's Cylinder Charge includes the lesson. Cycle 2 succeeds. FSM history shows the full path including SCAVENGE → INTAKE loop-back. |

#### Test 3: Governor Cycle Limit

| Field | Value |
|-------|-------|
| **Setup** | Configure mock Fuel Adapter to always timeout. max_cycles=3. |
| **Goal** | "This goal will never be reached" |
| **Expected Cycles** | 3 |
| **Validates** | Engine stops after 3 cycles. RunResult.success == false. shutdown_reason contains "cycle_limit". Flywheel contains 3 StrokeObjects. All have is_error == true. |

#### Test 4: Telemetry Completeness

| Field | Value |
|-------|-------|
| **Setup** | Normal operation. Verbosity = DEBUG. |
| **Goal** | "Say hello" |
| **Validates** | Oil Galley log contains: LIFECYCLE_IGNITION (exactly 1), STATE_TRANSITION (at least 4: IDLE→INTAKE→POWER→EXHAUST→KINETIC or IDLE), LIFECYCLE_IDLE (exactly 1). Every STATE_TRANSITION has valid from/to states per the FSM transition table. |

#### Test 5: Flywheel Persistence

| Field | Value |
|-------|-------|
| **Setup** | Complete a successful run. Kill the process. Start a new process. |
| **Goal** | (Same as the completed run) |
| **Validates** | The new process can read the Flywheel data from the previous run. `get_stroke()` returns valid StrokeObjects. RunMetadata reflects the completed run's stats. Checkpoint (if saved) can be loaded. |

#### Test 6: Real Provider Round-Trip

| Field | Value |
|-------|-------|
| **Setup** | Real Fuel Adapter (not mock) connected to a live LLM API. Economy model. |
| **Goal** | "Write a Python function that adds two numbers. Return only the code." |
| **Validates** | RunResult.success == true. kinetic_output contains Python code. thermal.cost_usd > 0. thermal.latency_ms > 0. Counterweights report 0 retries (assuming clean network). |

### 8.4 First Start Acceptance Criteria

The engine is considered **Phase 1 complete** when:

1. All 6 integration tests pass.
2. The FSM never enters an illegal state (no `EST03` events in the Oil Galley).
3. The Flywheel correctly persists and retrieves all data.
4. The Oil Galley records a complete telemetry trail from ignition to idle.
5. The Counterweights successfully handle at least one retry scenario.
6. The Timing Gear correctly enforces the Firing Order — no out-of-sequence phase advances.
7. A real LLM call succeeds end-to-end (Test 6).

When all criteria are met, the engine has **started for the first time**. It misfires (no Critic to catch hallucinations), it has no safety systems (stub Governor), and it can't manage context (no Intake Manifold). But the Crankshaft rotates. The Flywheel stores momentum. The Oil Galley shows what's happening inside the block.

The engine is alive.

---

**This concludes Volume 1: The Short Block.**

Volume 1 delivers the bare minimum rotating assembly: a Flywheel that stores state, an Oil Galley that records everything, Counterweights that absorb transient shocks, a Timing Gear that enforces sequencing, a Fuel Adapter that talks to a real LLM, a Main Journal that orchestrates the loop, and a Crankshaft that wraps it all in a clean public API.

The engine is on the stand. It turns. It logs. It persists. It retries.

Volume 2 adds the parts that make it smart — the Pistons that reason, the Critic that evaluates, and the EGR system that learns from failure.
