# Project Dynamo — Master Specification Document

> **Purpose:** This document is the single source of truth for building Project Dynamo.
> It is structured as a **fractal work breakdown tree** — every section decomposes into sub-branches,
> and every sub-branch decomposes further. An orchestration system (Overlord) should be able to
> parse this document and generate a complete issue tree from it.
>
> **Dogfooding Target:** Overlord v2
> **Document Version:** 1.0.0
> **Status:** DESIGN COMPLETE — READY FOR DECOMPOSITION

---

## 0. Project Identity

- **Name:** Project Dynamo
- **Tagline:** An Internal Combustion Engine for Autonomous AI Logic
- **Core Thesis:** Most AI systems are gliders — they require constant human prompting to stay aloft. Dynamo is a reciprocating engine: it sustains its own momentum through feedback loops, treats errors as fuel, and is governed by an adaptive Electronic Control Unit (ECU).
- **Stack:** TypeScript (primary), with potential Rust modules for performance-critical paths
- **Architecture Style:** Modular, event-driven, FSM-governed control loop
- **Delivery Format:** Crate Engine — a standalone, framework-agnostic npm package that can be dropped into any host application (CLI, VS Code extension, web app, Electron shell)

---

## 1. Conceptual Model (The Engine Analogy)

> This section defines the **vocabulary** of the project. Every component in the codebase maps
> to a mechanical equivalent. This is not decoration — it is the project's ubiquitous language.

| Mechanical Term         | Software Equivalent                | Purpose                                                        |
| ----------------------- | ---------------------------------- | -------------------------------------------------------------- |
| Crankshaft              | Core Orchestration Loop            | Converts discrete AI strokes into continuous autonomous process |
| Piston                  | Logic Unit (Action or Critic)      | Compresses context and generates a power stroke (AI response)   |
| Cylinder                | Context Window                     | The bounded space in which a piston operates                    |
| Stroke Object           | Standardized Data Schema           | The electrical signal that travels between all components       |
| ECU                     | Orchestrator / Middleware           | Monitors sensors and adjusts engine tuning in real-time         |
| Flywheel                | State Store / Persistence Layer    | Stores the momentum (history, variables, progress) of a task    |
| Intake Manifold         | Context Compression Pipeline       | Mixes user goal + state + scavenged errors into a dense prompt  |
| Fuel Injector           | Dynamic Prompt Builder             | Precisely formulates the final LLM prompt ("charge")            |
| Exhaust                 | Errors, Hallucinations, Waste      | Failed outputs that are captured, not discarded                 |
| Scavenger               | Error Recovery & Learning System   | Scrubs exhaust into instructional adjustments for the next cycle|
| Governor                | Resource Limiter / Safety Cutoff   | Prevents runaway loops, budget overruns, infinite recursion     |
| Fuel Map                | Model Selection Logic              | Routes tasks to appropriate LLM (heavy vs. light)              |
| O2 Sensor               | Token Monitor                      | Tracks context window richness (lean vs. rich)                  |
| Knock Sensor            | Hallucination / Contradiction Detector | Fast validation of AI output quality                       |
| Thermal Sensor          | Cost & Latency Monitor             | Tracks real-world spend and execution time per stroke           |
| OBD-II Port             | Diagnostic / Telemetry Interface   | Developer-facing real-time engine health stream                 |
| Transmission            | Output Execution Layer             | Converts AI reasoning into real-world actions (file I/O, APIs)  |
| Clutch                  | Human-in-the-Loop Gate             | Pauses before irreversible actions for human approval           |
| Turbo                   | Parallel Multi-Agent Processing    | Fires multiple pistons simultaneously for throughput            |
| Intercooler             | Output Filtering / Cleanup         | Strips conversational fluff from final deliverables             |
| Radiator                | Context Summarization System       | Cools overheated memory by compressing old stroke history       |
| Firing Order            | FSM State Transition Table         | Defines the exact sequence of engine states                     |

---

## 2. Architecture Overview

### 2.1 The Stroke Object (Data Schema)

> **Priority: PHASE 0 — Must be defined before any component is built.**
> Every component accepts a StrokeObject as input and returns an updated StrokeObject as output.
> This is the wiring harness of the entire engine.

```
StrokeObject {
  // --- Identification ---
  stroke_id: number                    // Monotonic rotation counter
  timestamp: number                    // Unix epoch ms
  cycle_id: string                     // UUID grouping all strokes in one task

  // --- Intake (The Charge) ---
  user_goal: string                    // The original objective
  compressed_context: string           // Dense prompt after mixing
  scavenged_lessons: string[]          // Error-derived instructions from previous cycles
  raw_inputs: Record<string, unknown>  // Any supplementary data (files, API responses, etc.)

  // --- Power (The Combustion) ---
  model_used: string                   // Which LLM fired this stroke
  model_tier: "heavy" | "light"        // Fuel grade
  raw_output: string                   // Verbatim LLM response
  proposed_action: {                   // Structured action proposal
    type: string                       // e.g., "write_file", "search_web", "execute_code"
    payload: Record<string, unknown>   // Action-specific parameters
  } | null

  // --- Exhaust (The Waste) ---
  status: "success" | "error" | "partial" | "timeout"
  error_message: string | null
  error_category: "syntax" | "logic" | "hallucination" | "timeout" | "rate_limit" | "unknown" | null
  token_usage: {
    prompt_tokens: number
    completion_tokens: number
    total_tokens: number
  }
  latency_ms: number
  cost_usd: number

  // --- Kinetic (The Movement) ---
  action_result: unknown               // The real-world outcome of executing the action
  is_goal_met: boolean                 // Terminal condition
  goal_confidence: number              // 0.0–1.0 confidence that the goal is actually met

  // --- Telemetry (ECU Sensors) ---
  context_density: number              // Token ratio: useful tokens / total tokens
  consecutive_errors: number           // How many strokes in a row have failed
  cumulative_cost_usd: number          // Total spend for this cycle_id
  engine_state: EngineState            // Current FSM state
}
```

### 2.2 The Finite State Machine (Firing Order)

> **Priority: PHASE 0 — Must be defined alongside the StrokeObject.**
> This is the camshaft timing. It governs all state transitions.

```
EngineState = "IDLE" | "INTAKE" | "COMPRESSION" | "POWER" | "EXHAUST" | "SCAVENGE" | "KINETIC" | "COOLDOWN" | "SEIZED"

Transitions:
  IDLE          → INTAKE        : when user_goal is received (ignition spark)
  INTAKE        → COMPRESSION   : when raw inputs are gathered
  COMPRESSION   → POWER         : when compressed_context is built
  POWER         → EXHAUST       : when LLM response is received
  EXHAUST       → SCAVENGE      : when status == "error" or status == "partial"
  EXHAUST       → KINETIC       : when status == "success"
  SCAVENGE      → INTAKE        : after error is indexed as a scavenged_lesson (reciprocation)
  KINETIC       → IDLE          : when is_goal_met == true (shutdown)
  KINETIC       → INTAKE        : when is_goal_met == false (next revolution)
  ANY           → COOLDOWN      : when governor limits are hit (cost, cycles, rate)
  ANY           → SEIZED        : when unrecoverable error occurs (engine kill)
  COOLDOWN      → IDLE          : after cooldown period expires or human intervention
  SEIZED        → IDLE          : only via manual human reset
```

### 2.3 Module Map

The engine is composed of five major modules. Each module owns specific responsibilities and communicates exclusively through the StrokeObject.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ECU (Orchestrator)                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐              │
│  │ Fuel Map │ │ Governor │ │ Sensors  │ │ OBD-II   │              │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐            │
│  │  Module A    │───▶│  Module B    │───▶│  Module C    │           │
│  │  Intake &    │    │  Power       │    │  Exhaust &   │           │
│  │  Compression │◀───│  Stroke      │◀───│  Scavenging  │           │
│  └─────────────┘    └─────────────┘    └─────────────┘            │
│         │                                      │                    │
│         ▼                                      ▼                    │
│  ┌─────────────┐                      ┌─────────────┐             │
│  │  Flywheel   │                      │ Transmission │             │
│  │  (State     │                      │ (Output      │             │
│  │   Store)    │                      │  Execution)  │             │
│  └─────────────┘                      └─────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Work Breakdown Tree

> **This is the fractal decomposition.** Each numbered item is a potential GitHub issue.
> Sub-items are child issues. The tree goes as deep as necessary for implementation clarity.
> Phases are sequential gates — a phase cannot begin until its predecessor is complete.
> Items within a phase may be parallelized unless explicitly marked as sequential.

---

### PHASE 0 — The Wiring (Foundation Schema & Contracts)

> Goal: Every component speaks the same language before any component is built.
> Deliverable: Published TypeScript types, Zod schemas, and validation utilities.
> Exit Criteria: All schemas pass unit tests; all enum values are documented.

#### 0.1 StrokeObject Schema
- **0.1.1** Define `StrokeObject` TypeScript interface
  - 0.1.1.1 Identification fields (`stroke_id`, `timestamp`, `cycle_id`)
  - 0.1.1.2 Intake fields (`user_goal`, `compressed_context`, `scavenged_lessons`, `raw_inputs`)
  - 0.1.1.3 Power fields (`model_used`, `model_tier`, `raw_output`, `proposed_action`)
  - 0.1.1.4 Exhaust fields (`status`, `error_message`, `error_category`, `token_usage`, `latency_ms`, `cost_usd`)
  - 0.1.1.5 Kinetic fields (`action_result`, `is_goal_met`, `goal_confidence`)
  - 0.1.1.6 Telemetry fields (`context_density`, `consecutive_errors`, `cumulative_cost_usd`, `engine_state`)
- **0.1.2** Create Zod validation schema for `StrokeObject`
  - 0.1.2.1 Runtime validation for all fields
  - 0.1.2.2 Default factory function (`createStroke()`)
  - 0.1.2.3 Partial update utility (`updateStroke(existing, patch)`)
- **0.1.3** StrokeObject unit tests
  - 0.1.3.1 Valid object creation
  - 0.1.3.2 Validation rejects malformed objects
  - 0.1.3.3 Partial update merges correctly
  - 0.1.3.4 Default values are sane

#### 0.2 EngineState FSM Definition
- **0.2.1** Define `EngineState` enum type
- **0.2.2** Define `StateTransition` type (from, to, condition)
- **0.2.3** Build transition table as a static data structure
- **0.2.4** Create `canTransition(from, to): boolean` guard function
- **0.2.5** Create `getNextState(current, strokeObject): EngineState` resolver
- **0.2.6** FSM unit tests
  - 0.2.6.1 All valid transitions succeed
  - 0.2.6.2 Invalid transitions are rejected
  - 0.2.6.3 SEIZED state blocks all transitions except manual reset
  - 0.2.6.4 COOLDOWN state blocks forward progress until cleared

#### 0.3 Error Taxonomy
- **0.3.1** Define `ErrorCategory` enum (`syntax`, `logic`, `hallucination`, `timeout`, `rate_limit`, `unknown`)
- **0.3.2** Define `ErrorSeverity` enum (`recoverable`, `degraded`, `critical`, `fatal`)
- **0.3.3** Create error classification utility (`classifyError(raw): { category, severity }`)
- **0.3.4** Map severity to FSM behavior:
  - 0.3.4.1 `recoverable` → SCAVENGE
  - 0.3.4.2 `degraded` → SCAVENGE with model downshift
  - 0.3.4.3 `critical` → COOLDOWN
  - 0.3.4.4 `fatal` → SEIZED

#### 0.4 Event Bus (Wiring Harness)
- **0.4.1** Define event types enum (`STROKE_STARTED`, `STROKE_COMPLETED`, `STATE_CHANGED`, `ERROR_DETECTED`, `GOAL_MET`, `GOVERNOR_TRIGGERED`, `ENGINE_SEIZED`)
- **0.4.2** Implement typed EventEmitter
  - 0.4.2.1 Type-safe `emit(event, payload)` method
  - 0.4.2.2 Type-safe `on(event, handler)` subscription
  - 0.4.2.3 `once()` for one-shot listeners
  - 0.4.2.4 `off()` for cleanup
- **0.4.3** Event bus unit tests

#### 0.5 Result Pattern
- **0.5.1** Define `Result<T, E>` type (Ok / Err)
- **0.5.2** Utility functions: `ok()`, `err()`, `isOk()`, `isErr()`, `unwrap()`, `map()`, `flatMap()`
- **0.5.3** All module boundaries return `Result`, never throw

---

### PHASE 1 — The Short Block (Core Rotating Assembly)

> Goal: The engine can turn. A single crankshaft rotation completes: IDLE → INTAKE → POWER → EXHAUST → (SCAVENGE or KINETIC) → IDLE.
> Deliverable: A runnable loop that processes a hardcoded goal, calls a mock LLM, and demonstrates error scavenging.
> Exit Criteria: Engine completes a full cycle with both success and failure paths exercised in integration tests.

#### 1.1 Crankshaft (The Core Loop)
- **1.1.1** Main Journal — the master `rotate()` loop
  - 1.1.1.1 Accept initial `user_goal: string` as ignition input
  - 1.1.1.2 Instantiate a fresh `StrokeObject` per revolution
  - 1.1.1.3 Delegate to the appropriate module based on current `EngineState`
  - 1.1.1.4 Emit events at each state transition via EventBus
  - 1.1.1.5 Terminate when `is_goal_met === true` or governor kills engine
- **1.1.2** Counterweights — error resilience
  - 1.1.2.1 Wrap each module call in try/catch returning `Result`
  - 1.1.2.2 Unexpected exceptions → classify as `fatal` → transition to SEIZED
  - 1.1.2.3 Async timeout wrapper per module call (configurable per-module)
- **1.1.3** Timing Gear — stroke synchronization
  - 1.1.3.1 Enforce sequential execution: Action piston completes before Critic fires
  - 1.1.3.2 Prevent re-entrance: no new rotation starts until current one resolves
- **1.1.4** Crankshaft unit & integration tests
  - 1.1.4.1 Happy path: goal met in 1 rotation
  - 1.1.4.2 Scavenge path: error on stroke 1, success on stroke 2
  - 1.1.4.3 Governor kill: engine stops after max rotations
  - 1.1.4.4 Fatal error: engine transitions to SEIZED

#### 1.2 State Flywheel (Persistence Layer)
- **1.2.1** Define `StateStore` interface
  - 1.2.1.1 `get(key): Promise<Result<T, StoreError>>`
  - 1.2.1.2 `set(key, value): Promise<Result<void, StoreError>>`
  - 1.2.1.3 `getHistory(cycle_id): Promise<Result<StrokeObject[], StoreError>>`
  - 1.2.1.4 `appendLesson(lesson: string): Promise<Result<void, StoreError>>`
- **1.2.2** In-memory implementation (for Phase 1 MVP)
  - 1.2.2.1 Map-based key-value store
  - 1.2.2.2 Array-based stroke history per cycle
  - 1.2.2.3 Bounded history (configurable max entries, FIFO eviction)
- **1.2.3** Flywheel unit tests
  - 1.2.3.1 Store and retrieve values
  - 1.2.3.2 History is ordered and bounded
  - 1.2.3.3 Eviction works under pressure

#### 1.3 Main Bearings (LLM API Interface)
- **1.3.1** Define `LLMProvider` interface
  - 1.3.1.1 `complete(prompt, config): Promise<Result<LLMResponse, LLMError>>`
  - 1.3.1.2 `LLMResponse` type: `{ text, token_usage, model, latency_ms }`
  - 1.3.1.3 `LLMError` type: `{ category, message, retryable }`
- **1.3.2** Mock LLM provider (for testing without API spend)
  - 1.3.2.1 Deterministic responses based on input patterns
  - 1.3.2.2 Configurable failure injection (error rate, error types)
  - 1.3.2.3 Simulated latency and token counts
- **1.3.3** Real LLM provider — Anthropic Claude
  - 1.3.3.1 API key management (env var, config file, or injected)
  - 1.3.3.2 Request construction from StrokeObject
  - 1.3.3.3 Response parsing into LLMResponse
  - 1.3.3.4 Error mapping (API errors → ErrorCategory)
  - 1.3.3.5 Retry logic with exponential backoff for `retryable` errors
- **1.3.4** Real LLM provider — Google Gemini
  - 1.3.4.1 Same interface contract as 1.3.3
  - 1.3.4.2 Gemini-specific request/response mapping
  - 1.3.4.3 Gemini-specific error mapping
- **1.3.5** Provider registry
  - 1.3.5.1 Register providers by name
  - 1.3.5.2 Lookup provider by name
  - 1.3.5.3 Validate provider implements interface at registration time
- **1.3.6** LLM provider unit tests (against mock)
  - 1.3.6.1 Successful completion
  - 1.3.6.2 Retryable error triggers retry
  - 1.3.6.3 Non-retryable error returns Err immediately
  - 1.3.6.4 Timeout triggers timeout error

---

### PHASE 2 — The Rotating Assembly (Reciprocation & Feedback)

> Goal: The engine has "life" — it can fail, learn from failure, and retry with improved context.
> Deliverable: Action-Critic piston pair and Scavenger system integrated into the crankshaft.
> Exit Criteria: Engine autonomously recovers from a simulated error by scavenging the failure into the next intake.

#### 2.1 Pistons (Action-Critic Loop)
- **2.1.1** Action Piston
  - 2.1.1.1 Piston Head — prompt core construction
    - 2.1.1.1.1 Persona Crown: system prompt defining the AI's role for this stroke
    - 2.1.1.1.2 Objective Valve: inject `user_goal` and `compressed_context`
    - 2.1.1.1.3 Scavenged Context: inject `scavenged_lessons` as "avoid these mistakes"
  - 2.1.1.2 Piston Rings — output constraints
    - 2.1.1.2.1 Compression Ring: enforce structured output format (JSON schema, code block, etc.)
    - 2.1.1.2.2 Oil Control Ring: filter noise from previous cycles
  - 2.1.1.3 Connecting Rod — result packaging
    - 2.1.1.3.1 Parse raw LLM output into `proposed_action`
    - 2.1.1.3.2 If parsing fails, set `status: "error"` with `error_category: "syntax"`
- **2.1.2** Critic Piston
  - 2.1.2.1 Critic Prompt Template
    - 2.1.2.1.1 Receives the Action Piston's `proposed_action` and `raw_output`
    - 2.1.2.1.2 Evaluates: correctness, completeness, safety, hallucination risk
    - 2.1.2.1.3 Returns: `{ approved: boolean, issues: string[], confidence: number }`
  - 2.1.2.2 Critic Model Selection
    - 2.1.2.2.1 Default: use a lighter/cheaper model than the Action piston
    - 2.1.2.2.2 Configurable: same model, different model, or rule-based (no LLM)
  - 2.1.2.3 Critic Failure Handling
    - 2.1.2.3.1 If critic itself errors, treat Action output as `status: "partial"` (proceed with caution)
    - 2.1.2.3.2 If critic rejects Action output, set `status: "error"` with critic's `issues` as `error_message`
- **2.1.3** Piston Orchestration
  - 2.1.3.1 Action fires → Critic fires → Result merged into StrokeObject
  - 2.1.3.2 Configurable: critic can be disabled for "two-stroke" fast mode
  - 2.1.3.3 Configurable: critic threshold — how many issues trigger rejection

#### 2.2 Scavenger (Exhaust Recovery System)
- **2.2.1** Error Scrubbing
  - 2.2.1.1 Parse `error_message` into a human-readable "lesson learned"
  - 2.2.1.2 Deduplicate: if the same lesson already exists in `scavenged_lessons`, skip
  - 2.2.1.3 Prioritize: most recent lessons appear first in the next intake
- **2.2.2** Lesson Indexing
  - 2.2.2.1 Store lessons in the Flywheel keyed by `cycle_id`
  - 2.2.2.2 Tag lessons with `error_category` for future pattern detection
  - 2.2.2.3 Bounded lesson history (max N lessons per cycle, configurable)
- **2.2.3** Adaptive Feedback
  - 2.2.3.1 If `consecutive_errors >= 3` with same `error_category`, escalate:
    - Emit `GOVERNOR_TRIGGERED` event
    - Suggest model switch to ECU
    - Rewrite persona prompt (retard timing)
  - 2.2.3.2 If `consecutive_errors >= N` (configurable hard limit), transition to COOLDOWN
- **2.2.4** Scavenger unit tests
  - 2.2.4.1 Error is scrubbed into a lesson
  - 2.2.4.2 Duplicate lessons are deduplicated
  - 2.2.4.3 Lessons appear in next intake's `scavenged_lessons`
  - 2.2.4.4 Escalation triggers at threshold

---

### PHASE 3 — The Induction System (Context Management)

> Goal: The engine breathes efficiently — never floods, never starves.
> Deliverable: Context compression pipeline that dynamically manages prompt size.
> Exit Criteria: Engine maintains stable context density across 10+ rotations without token overflow.

#### 3.1 Intake Manifold (Context Windowing)
- **3.1.1** Token Counter
  - 3.1.1.1 Accurate token estimation for the target model's tokenizer
  - 3.1.1.2 Expose `countTokens(text): number`
  - 3.1.1.3 Track cumulative token usage across the full StrokeObject
- **3.1.2** Context Trimmer
  - 3.1.2.1 Define max context budget (configurable, model-aware)
  - 3.1.2.2 Priority-based trimming order:
    - Always keep: `user_goal`, latest `scavenged_lessons` (up to 3)
    - Trim first: old stroke history, verbose raw outputs
    - Summarize: middle history compressed into a single paragraph
  - 3.1.2.3 Emit `O2_LEAN` event if context drops below minimum useful threshold
  - 3.1.2.4 Emit `O2_RICH` event if context exceeds 80% of budget before trimming
- **3.1.3** Context Windowing unit tests
  - 3.1.3.1 Trimmer keeps context within budget
  - 3.1.3.2 Priority items are never trimmed
  - 3.1.3.3 Events fire at correct thresholds

#### 3.2 Fuel Injector (Dynamic Prompt Builder)
- **3.2.1** Prompt Template System
  - 3.2.1.1 Template registry (named templates, versioned)
  - 3.2.1.2 Variable interpolation: `{{user_goal}}`, `{{scavenged_lessons}}`, `{{state_summary}}`
  - 3.2.1.3 Conditional sections: include/exclude blocks based on engine state
- **3.2.2** Charge Assembly
  - 3.2.2.1 Combine: system prompt + user goal + state summary + scavenged lessons + constraints
  - 3.2.2.2 Validate: total tokens within budget before firing
  - 3.2.2.3 Output: `compressed_context` field on the StrokeObject
- **3.2.3** Prompt Builder unit tests
  - 3.2.3.1 Template interpolation produces expected output
  - 3.2.3.2 Conditional sections toggle correctly
  - 3.2.3.3 Charge respects token budget

#### 3.3 Radiator (Context Summarization — Long-Running Cycles)
- **3.3.1** History Summarizer
  - 3.3.1.1 Detect when stroke history exceeds N entries
  - 3.3.1.2 Summarize oldest entries into a "compressed memory block"
  - 3.3.1.3 Use light model (economy tier) for summarization
  - 3.3.1.4 Replace verbose history with summary in Flywheel
- **3.3.2** Radiator triggers
  - 3.3.2.1 Automatic: fires when history size exceeds threshold
  - 3.3.2.2 ECU-directed: ECU can force a radiator cycle based on thermal readings
- **3.3.3** Radiator unit tests
  - 3.3.3.1 History is compressed without losing critical information
  - 3.3.3.2 User goal and recent lessons survive summarization
  - 3.3.3.3 Token count decreases after radiator cycle

---

### PHASE 4 — The ECU & Electronics (Intelligence Layer)

> Goal: The engine is smart — it self-tunes, routes models, and prevents catastrophic failure.
> Deliverable: Fully functional ECU that governs the crankshaft based on real-time telemetry.
> Exit Criteria: ECU correctly routes models, enforces limits, and adapts behavior based on error patterns.

#### 4.1 ECU Core (Orchestrator)
- **4.1.1** Fuel Map (Model Routing)
  - 4.1.1.1 Define model tiers: `heavy` (high-cost, high-reasoning), `light` (low-cost, fast)
  - 4.1.1.2 Routing rules:
    - Default: light model for all strokes
    - Upshift to heavy: when `consecutive_errors >= 2` or task complexity is flagged
    - Downshift to light: after successful heavy stroke (economy mode)
    - Critic piston: always light unless explicitly configured otherwise
  - 4.1.1.3 Configurable routing table (user can override defaults)
  - 4.1.1.4 Emit `MODEL_SWITCH` event on every tier change
- **4.1.2** Ignition Timer (Execution Gating)
  - 4.1.2.1 Ensure compression is complete before firing power stroke
  - 4.1.2.2 Rate limiting: minimum interval between API calls (configurable)
  - 4.1.2.3 Backpressure: if API is rate-limited, queue strokes instead of failing
- **4.1.3** Adaptive Learning
  - 4.1.3.1 Pattern detection: if same `error_category` repeats N times, alter approach
  - 4.1.3.2 Approach alteration strategies:
    - Strategy A: switch model tier
    - Strategy B: rewrite system prompt (retard timing)
    - Strategy C: simplify the goal (break into sub-goals)
    - Strategy D: escalate to human (COOLDOWN)
  - 4.1.3.3 Strategy selection logic (priority order, configurable)

#### 4.2 Governor (Resource Limiter)
- **4.2.1** Cycle Limiter
  - 4.2.1.1 Max rotations per cycle (default: 10, configurable)
  - 4.2.1.2 On limit hit: transition to COOLDOWN, emit `GOVERNOR_TRIGGERED`
- **4.2.2** Budget Limiter
  - 4.2.2.1 Max cost per cycle in USD (configurable)
  - 4.2.2.2 Track `cumulative_cost_usd` on every stroke
  - 4.2.2.3 On limit hit: same as 4.2.1.2
- **4.2.3** Token Limiter
  - 4.2.3.1 Max total tokens per cycle (configurable)
  - 4.2.3.2 Track cumulative prompt + completion tokens
- **4.2.4** Time Limiter
  - 4.2.4.1 Max wall-clock time per cycle (configurable)
  - 4.2.4.2 On limit hit: same as 4.2.1.2
- **4.2.5** Governor unit tests
  - 4.2.5.1 Each limiter type triggers COOLDOWN correctly
  - 4.2.5.2 Multiple limiters can coexist
  - 4.2.5.3 Limits are configurable and respected

#### 4.3 Sensor Suite (Telemetry)
- **4.3.1** O2 Sensor (Token Monitor)
  - 4.3.1.1 Calculate `context_density` after every intake
  - 4.3.1.2 Emit warnings at configurable lean/rich thresholds
- **4.3.2** Knock Sensor (Validation)
  - 4.3.2.1 Fast heuristic checks on LLM output:
    - Contains valid structure (parseable JSON, valid code syntax, etc.)
    - Does not contradict the user goal
    - Does not repeat previous failed output verbatim
  - 4.3.2.2 Configurable: rule-based only, or LLM-assisted validation
- **4.3.3** Thermal Sensor (Cost/Latency)
  - 4.3.3.1 Track per-stroke cost and latency
  - 4.3.3.2 Calculate rolling averages (last N strokes)
  - 4.3.3.3 Emit `THERMAL_WARNING` if cost/latency exceeds thresholds

#### 4.4 OBD-II Port (Diagnostics)
- **4.4.1** Diagnostic Stream
  - 4.4.1.1 Real-time event stream (subscribe pattern) for external consumers
  - 4.4.1.2 Every state transition, sensor reading, and ECU decision is emitted
  - 4.4.1.3 Structured event format: `{ timestamp, event_type, data }`
- **4.4.2** Error Code Registry
  - 4.4.2.1 Standardized codes: `E001` through `E099`
  - 4.4.2.2 Lookup: code → description, severity, suggested fix
  - 4.4.2.3 Codes emitted with every error event
- **4.4.3** Stroke History Log
  - 4.4.3.1 Full StrokeObject history for post-run analysis
  - 4.4.3.2 Exportable as JSON or structured log format
- **4.4.4** OBD-II unit tests
  - 4.4.4.1 All events are emitted in correct order
  - 4.4.4.2 Error codes resolve correctly
  - 4.4.4.3 History log captures all strokes

---

### PHASE 5 — The Valvetrain (Tool Use & Real-World Actions)

> Goal: The engine can act on the world — read/write files, call APIs, execute code.
> Deliverable: Tool registry and execution gate integrated into the KINETIC state.
> Exit Criteria: Engine executes a real tool action (e.g., writes a file) with human-in-the-loop gating.

#### 5.1 Tool Registry (Camshaft)
- **5.1.1** Define `Tool` interface
  - 5.1.1.1 `name: string`
  - 5.1.1.2 `description: string` (for LLM tool-use prompting)
  - 5.1.1.3 `parameters: ZodSchema` (validated input)
  - 5.1.1.4 `execute(params): Promise<Result<ToolOutput, ToolError>>`
  - 5.1.1.5 `risk_level: "safe" | "cautious" | "dangerous"` (governs clutch behavior)
- **5.1.2** Built-in Tools
  - 5.1.2.1 `read_file` — read a file from disk (safe)
  - 5.1.2.2 `write_file` — write/overwrite a file (cautious)
  - 5.1.2.3 `execute_code` — run code in a sandboxed environment (dangerous)
  - 5.1.2.4 `web_search` — search the web for information (safe)
  - 5.1.2.5 `shell_command` — execute a shell command (dangerous)
- **5.1.3** Tool Registration
  - 5.1.3.1 Register tools by name
  - 5.1.3.2 Validate tool implements interface at registration
  - 5.1.3.3 Generate tool manifest for LLM prompting (list of available tools + schemas)
- **5.1.4** Tool unit tests

#### 5.2 Execution Gate (Clutch / Human-in-the-Loop)
- **5.2.1** Gate Logic
  - 5.2.1.1 `safe` tools: execute immediately, no gate
  - 5.2.1.2 `cautious` tools: execute with logging and reversibility check
  - 5.2.1.3 `dangerous` tools: pause engine, emit `CLUTCH_ENGAGED` event, await human approval
- **5.2.2** Approval Interface
  - 5.2.2.1 Emit proposed action details for human review
  - 5.2.2.2 Accept `approve`, `reject`, or `modify` response
  - 5.2.2.3 On reject: treat as `error` → SCAVENGE with "Human rejected action" as lesson
  - 5.2.2.4 On modify: update proposed_action and re-execute
- **5.2.3** Timeout Handling
  - 5.2.3.1 If human doesn't respond within configurable timeout, transition to COOLDOWN
- **5.2.4** Execution Gate unit tests

#### 5.3 Wrist Pin (Action Parsing)
- **5.3.1** Parse LLM output into structured tool calls
  - 5.3.1.1 Support: function calling format, JSON action blocks, natural language extraction
  - 5.3.1.2 Validate parsed action against tool registry (tool exists, params match schema)
  - 5.3.1.3 If parsing fails: `status: "error"`, `error_category: "syntax"`
- **5.3.2** Action Parser unit tests

---

### PHASE 6 — The Transmission (Output & Delivery)

> Goal: The engine's work reaches the user in a clean, actionable format.
> Deliverable: Output formatting, delivery, and result verification.
> Exit Criteria: Engine produces clean deliverables and accurately determines goal completion.

#### 6.1 Gearing (Goal Evaluation)
- **6.1.1** Goal Completion Detector
  - 6.1.1.1 Rule-based: pattern matching on `action_result` (e.g., file exists, test passes)
  - 6.1.1.2 LLM-assisted: ask a light model "Has the original goal been achieved?"
  - 6.1.1.3 Confidence scoring: set `goal_confidence` on StrokeObject
  - 6.1.1.4 Threshold: `is_goal_met = goal_confidence >= configurable_threshold`
- **6.1.2** Sub-goal Decomposition
  - 6.1.2.1 If goal is too complex for a single rotation, decompose into sub-goals
  - 6.1.2.2 Each sub-goal gets its own cycle_id and StrokeObject chain
  - 6.1.2.3 Parent goal tracks child goal completion
  - 6.1.2.4 Parent goal met when all child goals met

#### 6.2 Intercooler (Output Filtering)
- **6.2.1** Strip conversational fluff from final output
- **6.2.2** Format output according to user-specified preferences (code only, markdown, JSON)
- **6.2.3** Final validation: output matches the requested format

#### 6.3 Differential (Multi-Format Delivery)
- **6.3.1** CLI output: structured terminal display
- **6.3.2** File output: write result to specified path
- **6.3.3** API output: return structured JSON
- **6.3.4** Event output: emit `GOAL_MET` with final StrokeObject

---

### PHASE 7 — The Telemetry Suite (Crew Chief's Dashboard)

> Goal: The developer can see everything happening inside the engine.
> Deliverable: Real-time monitoring UI and post-run analytics.
> Exit Criteria: Dashboard displays live RPM, cost, error rate, and full stroke history.

#### 7.1 Live Gauges
- **7.1.1** RPM Gauge: rotations per minute (strokes/time)
- **7.1.2** Fuel Gauge: tokens remaining vs. budget
- **7.1.3** Thermal Gauge: cumulative cost and per-stroke latency
- **7.1.4** Exhaust Gauge: error rate (errors / total strokes)
- **7.1.5** State Indicator: current FSM state with transition history

#### 7.2 Data Logger
- **7.2.1** Full stroke history with all StrokeObject fields
- **7.2.2** Filterable by: cycle_id, state, error_category, model_used
- **7.2.3** Exportable as JSON, CSV, or NDJSON

#### 7.3 Post-Run Analysis
- **7.3.1** Cycle summary: total rotations, total cost, total time, final outcome
- **7.3.2** Bottleneck detection: which stroke took the longest, which state was visited most
- **7.3.3** Error pattern report: most common error categories, scavenger effectiveness

---

### PHASE 8 — Forced Induction (Multi-Cylinder / Parallel Processing)

> Goal: The engine scales — multiple pistons fire simultaneously for throughput.
> Deliverable: Multi-agent orchestration with shared crankshaft.
> Exit Criteria: Engine parallelizes a decomposed goal across multiple cylinders and merges results.

#### 8.1 Multi-Cylinder Architecture
- **8.1.1** Cylinder definition: each cylinder is an independent Action-Critic piston pair
- **8.1.2** Shared Crankshaft: all cylinders share the same State Flywheel and ECU
- **8.1.3** Bank Configuration:
  - 8.1.3.1 Bank A (Doers): cylinders working on sub-goals in parallel
  - 8.1.3.2 Bank B (Critics): cylinders validating Bank A output in real-time

#### 8.2 Firing Order (Parallel Orchestration)
- **8.2.1** Define firing order: which cylinders fire simultaneously vs. sequentially
- **8.2.2** Conflict resolution: when two cylinders produce contradictory results
- **8.2.3** Merge logic: combine outputs from multiple cylinders into a unified result

#### 8.3 Bank Angle (Model Diversity)
- **8.3.1** Different cylinders use different LLM providers to prevent correlated failures
- **8.3.2** Configurable per-cylinder model assignment
- **8.3.3** Consensus voting: if multiple cylinders disagree, use majority or confidence-weighted result

---

## 4. Cross-Cutting Concerns

> These are not phases — they are constraints that apply to ALL phases.

### 4.1 Configuration System
- **4.1.1** All magic numbers are configurable (max rotations, cost limits, model assignments, thresholds)
- **4.1.2** Configuration hierarchy: defaults → config file → environment variables → runtime overrides
- **4.1.3** Configuration schema validated with Zod at startup
- **4.1.4** Hot-reloadable where possible (no engine restart required)

### 4.2 Testing Strategy
- **4.2.1** Every module has unit tests (≥80% coverage target)
- **4.2.2** Integration tests per phase (end-to-end for that phase's deliverable)
- **4.2.3** Mock LLM provider used for all automated tests (no real API calls in CI)
- **4.2.4** Real LLM integration tests in a separate test suite (manual trigger, budget-gated)

### 4.3 Logging & Observability
- **4.3.1** Structured JSON logging throughout
- **4.3.2** Log levels: `debug`, `info`, `warn`, `error`, `fatal`
- **4.3.3** Every StrokeObject transition logged at `info` level
- **4.3.4** Every sensor reading logged at `debug` level

### 4.4 Security
- **4.4.1** API keys never in code, always from env/config
- **4.4.2** Prompt injection defense: sanitize user input before injection into prompts
- **4.4.3** Tool execution sandboxing: dangerous tools run in isolated environments
- **4.4.4** Output sanitization: strip any leaked credentials or sensitive data from LLM output

### 4.5 TypeScript Standards
- **4.5.1** Strict mode enabled
- **4.5.2** No `any` types — all boundaries typed or use `unknown` with guards
- **4.5.3** Zod schemas at all external boundaries (API responses, config, user input)
- **4.5.4** Result pattern at all module boundaries (no thrown exceptions for expected errors)
- **4.5.5** ESLint + Prettier enforced in CI

---

## 5. Dependency Graph (Build Order Visualization)

```
PHASE 0: Wiring
  ├── 0.1 StrokeObject ─────────────────────────┐
  ├── 0.2 FSM ───────────────────────────────────┤
  ├── 0.3 Error Taxonomy ────────────────────────┤
  ├── 0.4 Event Bus ─────────────────────────────┤
  └── 0.5 Result Pattern ───────────────────────┤
                                                  │
PHASE 1: Short Block                              ▼
  ├── 1.1 Crankshaft ◄── (0.1, 0.2, 0.4, 0.5)
  ├── 1.2 Flywheel ◄── (0.1, 0.5)
  └── 1.3 LLM Interface ◄── (0.1, 0.3, 0.5)
                  │
PHASE 2: Rotating Assembly                        ▼
  ├── 2.1 Pistons ◄── (1.1, 1.3)
  └── 2.2 Scavenger ◄── (1.1, 1.2, 0.3)
                  │
PHASE 3: Induction                                ▼
  ├── 3.1 Context Windowing ◄── (0.1, 1.2)
  ├── 3.2 Prompt Builder ◄── (0.1, 3.1)
  └── 3.3 Radiator ◄── (1.2, 1.3, 3.1)
                  │
PHASE 4: ECU & Electronics                        ▼
  ├── 4.1 ECU Core ◄── (1.1, 1.3, 0.4)
  ├── 4.2 Governor ◄── (0.4, 1.1)
  ├── 4.3 Sensors ◄── (0.1, 0.4, 3.1)
  └── 4.4 OBD-II ◄── (0.4, 4.3)
                  │
PHASE 5: Valvetrain                               ▼
  ├── 5.1 Tool Registry ◄── (0.5)
  ├── 5.2 Execution Gate ◄── (5.1, 0.4)
  └── 5.3 Action Parser ◄── (5.1, 2.1)
                  │
PHASE 6: Transmission                             ▼
  ├── 6.1 Goal Evaluation ◄── (0.1, 1.3)
  ├── 6.2 Intercooler ◄── (0.1)
  └── 6.3 Delivery ◄── (6.1, 6.2)
                  │
PHASE 7: Telemetry Suite                          ▼
  ├── 7.1 Live Gauges ◄── (4.4)
  ├── 7.2 Data Logger ◄── (4.4)
  └── 7.3 Post-Run Analysis ◄── (7.2)
                  │
PHASE 8: Forced Induction                         ▼
  ├── 8.1 Multi-Cylinder ◄── (1.1, 2.1, 1.2)
  ├── 8.2 Firing Order ◄── (8.1, 4.1)
  └── 8.3 Model Diversity ◄── (8.1, 1.3)
```

---

## 6. Glossary of Engine-to-Software Mappings

> Quick reference for anyone reading the codebase or issue tracker.

| Code/Issue Term         | Engine Term        | Plain English                                   |
| ----------------------- | ------------------ | ----------------------------------------------- |
| `StrokeObject`          | Wiring Harness     | The data packet that flows through everything    |
| `Crankshaft.rotate()`   | Crankshaft         | The main loop that drives the engine             |
| `ActionPiston.fire()`   | Action Piston      | The AI proposes a solution                       |
| `CriticPiston.fire()`   | Critic Piston      | A second AI validates the proposal               |
| `Scavenger.scrub()`     | Exhaust Scavenger  | Turns errors into lessons for the next attempt   |
| `StateStore`            | Flywheel           | Persistent memory across rotations               |
| `ECU.route()`           | ECU Fuel Map       | Picks which AI model to use                      |
| `Governor.check()`      | Governor           | Kills the engine if limits are exceeded          |
| `TokenMonitor`          | O2 Sensor          | Watches prompt size (too lean or too rich)        |
| `KnockSensor`           | Knock Sensor       | Detects hallucinations and contradictions         |
| `ThermalSensor`         | Thermal Sensor     | Tracks cost and speed                            |
| `OBDPort`               | OBD-II             | Developer diagnostics and telemetry stream        |
| `ToolRegistry`          | Camshaft           | Manages available tools (file I/O, web, code)    |
| `ExecutionGate`         | Clutch             | Pauses for human approval on risky actions        |
| `GoalEvaluator`         | Gearing            | Determines if the task is done                   |
| `Radiator.cool()`       | Radiator           | Compresses old memory to prevent overflow         |
| `Intercooler.filter()`  | Intercooler        | Strips fluff from final output                   |

---

## 7. Open Questions & Decision Log

> Items that need resolution before or during implementation. Overlord should track these as discussion issues.

| ID   | Question                                                                                      | Status   | Decision |
| ---- | --------------------------------------------------------------------------------------------- | -------- | -------- |
| OQ-1 | Should the Critic piston use the same provider as the Action piston or always a different one? | OPEN     |          |
| OQ-2 | What is the default max rotation count before Governor kills the engine?                       | PROPOSED | 10       |
| OQ-3 | Should the Radiator (context summarizer) use LLM or rule-based compression?                   | OPEN     |          |
| OQ-4 | How should multi-cylinder conflict resolution work — majority vote, confidence-weighted, or LLM arbiter? | OPEN |          |
| OQ-5 | What sandboxing strategy for `execute_code` tool — Docker, WASM, or OS-level?                 | OPEN     |          |
| OQ-6 | Should the engine support "warm start" — resuming a COOLDOWN cycle from where it left off?    | OPEN     |          |
| OQ-7 | What LLM providers ship in Phase 1? Anthropic Claude + Google Gemini, or start with one?      | PROPOSED | Both     |
| OQ-8 | File format for stroke history export — JSON, NDJSON, SQLite, or all three?                   | OPEN     |          |
| OQ-9 | Should the dashboard (Phase 7) be a TUI, web UI, or both?                                     | OPEN     |          |
| OQ-10| Licensing model — MIT, Apache 2.0, or proprietary with open-core?                             | OPEN     |          |

---

## 8. Success Criteria Per Phase

| Phase | The engine can...                                                                  | Measured by                                    |
| ----- | ---------------------------------------------------------------------------------- | ---------------------------------------------- |
| 0     | Define and validate all data contracts                                             | All Zod schemas pass unit tests                |
| 1     | Complete a full rotation with mock LLM                                             | Integration test: IDLE → cycle → IDLE          |
| 2     | Recover from a simulated error autonomously                                        | Integration test: error → scavenge → retry → success |
| 3     | Maintain stable context across 10+ rotations                                       | No token overflow, context density stays in range |
| 4     | Self-tune model selection based on error patterns                                  | ECU switches model after N consecutive errors  |
| 5     | Execute a real-world tool action with human gating                                 | File write succeeds after human approval       |
| 6     | Determine goal completion and deliver clean output                                 | Goal evaluator returns correct boolean         |
| 7     | Display real-time telemetry to a developer                                         | Dashboard renders live data during a run       |
| 8     | Parallelize sub-goals across multiple cylinders                                    | 2+ cylinders produce merged result             |

---

*End of Master Specification — Project Dynamo v1.0.0*
