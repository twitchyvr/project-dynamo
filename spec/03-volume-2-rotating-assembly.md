# Project Dynamo: The Agentic Engine Framework
# Volume 2 — The Rotating Assembly

---

> **Document Class:** Component Specification
> **Version:** 0.1.0-draft
> **Status:** Under Construction
> **Prerequisite:** Volume 0 (The Blueprint) — fully absorbed; Volume 1 (The Short Block) — complete and verified
> **Builds:** Phase 2 — The reasoning components that give the engine intelligence
> **Audience:** Overlord v2 (Primary), Human Engineers (Secondary)

---

## Volume 2 Overview

The Rotating Assembly is what gives the engine its **intelligence**. In automotive terms, the rotating assembly is the set of pistons, connecting rods, and wrist pins that convert the crankshaft's rotation into useful work. Without the rotating assembly, the crankshaft spins freely — it has motion but produces no power.

In Dynamo terms, Volume 1 built a Crankshaft that can rotate through FSM states, a Flywheel that stores state, and a Fuel Adapter that talks to an LLM. But the engine currently fires **mock Pistons** — it sends a prompt and accepts whatever comes back without evaluation, without structured output parsing, and without error recovery. It is an engine spinning on the stand with no load, producing no torque.

Volume 2 installs the components that transform raw LLM output into controlled, evaluated, recoverable intelligence:

- **Piston sub-components** (Piston Head, Compression Ring, Oil Control Ring, Wrist Pin, Connecting Rod) — the internal parts that shape how a reasoning unit thinks, constrains its output, filters noise, interfaces with tools, and returns results to the Crankshaft.
- **Action Piston** — the fully assembled primary reasoning unit that proposes solutions.
- **Critic Piston** — the fully assembled evaluation unit that audits the Action Piston's proposals.
- **Knock Sensor** — the fast validation system that detects hallucinations, contradictions, and structural failures in LLM output before the Critic even fires.
- **EGR System** — the error recovery pipeline that captures failures, classifies them, scrubs them into structured lessons, and injects those lessons back into the intake for the next rotation.

When Volume 2 is complete, the engine can:

- Shape LLM reasoning with structured personas and objectives (Piston Head)
- Enforce output format constraints to prevent blow-by (Compression Ring)
- Filter stale or irrelevant context from previous rotations (Oil Control Ring)
- Parse LLM output into structured tool-use proposals (Wrist Pin)
- Return combustion results to the Crankshaft with proper state updates (Connecting Rod)
- Fire an Action Piston that proposes real solutions (Action Piston)
- Fire a Critic Piston that catches errors before they reach the drivetrain (Critic Piston)
- Detect hallucinations and contradictions at wire speed (Knock Sensor)
- Recover from errors by scrubbing them into lessons that improve the next rotation (EGR)

It **cannot** yet:

- Manage context window size intelligently (no Intake Manifold — Vol. 3)
- Build optimized prompts from multiple sources (no Fuel Injector — Vol. 3)
- Execute real-world tool actions (no Camshaft — Vol. 4)
- Enforce cost and time safety limits (no Governor — Vol. 4)
- Route to different models based on task complexity (no Fuel Map — Vol. 4)

Volume 2 is the moment the engine goes from spinning freely to producing **controlled detonation**. The Crankshaft now has pistons bolted to it. When it rotates, things happen — reasoning, evaluation, error recovery. The engine is no longer just alive. It is thinking.

---

## Build Order Within Volume 2

Per the Dependency Master Graph (Vol.0 §25.3), components must be built in this order:

```
PISTON SUB-COMPONENTS (can be built in parallel — no cross-dependencies):
  1. Piston Head             → depends on: StrokeObject (Vol.0 §9), Fuel Specification (Vol.0 §13)
  2. Compression Ring        → depends on: StrokeObject (Vol.0 §9)
  3. Oil Control Ring        → depends on: StrokeObject (Vol.0 §9), Flywheel (Vol.1 §1)
  4. Wrist Pin               → depends on: StrokeObject (Vol.0 §9)
  5. Connecting Rod          → depends on: StrokeObject (Vol.0 §9), Crankshaft (Vol.1 §7)

ASSEMBLED PISTONS (depend on sub-components):
  6. Action Piston           → depends on: Piston Head, Compression Ring, Oil Control Ring,
                                           Wrist Pin, Connecting Rod, Fuel Adapter (Vol.1 §5)
  7. Critic Piston           → depends on: Piston Head, Compression Ring,
                                           Connecting Rod, Fuel Adapter (Vol.1 §5)

SENSORS & RECOVERY (depend on Pistons and Vol.0/Vol.1 foundations):
  8. Knock Sensor            → depends on: StrokeObject, Signal Taxonomy (Vol.0 §8),
                                           Exhaust Code Registry (Vol.0 §7)
  9. EGR System              → depends on: StrokeObject, Flywheel (Vol.1 §1),
                                           Exhaust Code Registry (Vol.0 §7),
                                           Signal Taxonomy (Vol.0 §8), Oil Galley (Vol.1 §2)

INTEGRATION:
  10. Volume 2 Integration   → depends on: All above components
```

Components 1 through 5 have no dependencies on each other and can be built in parallel. Components 6 and 7 require the sub-components to be complete. Components 8 and 9 can be built once the Pistons are assembled. Component 10 is the final integration test that validates the complete Rotating Assembly.

---

## Section 1: The Piston Head

### 1.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Piston Head |
| **Software Equivalent** | Prompt core / system prompt + task objective assembly |
| **Module** | `pistons` |
| **Phase** | 2 |
| **Dependencies** | StrokeObject (Vol.0 §9), Fuel Specification (Vol.0 §13) |
| **Dependents** | Action Piston (§6), Critic Piston (§7) |

### 1.2 Mechanical Analogy

In a physical engine, the piston head is the **top surface of the piston** — the face that directly receives the force of combustion. Its shape determines how fuel burns inside the cylinder. A flat-top piston head produces a different combustion pattern than a dished or domed head. In high-performance engines, the piston head's geometry is precisely machined to control how the air-fuel mixture swirls, compresses, and ignites. The wrong head shape for the cylinder causes incomplete combustion, detonation (knocking), or wasted energy.

The piston head does not move independently — it is integral to the piston body. But it is the most critical surface, because it is the **interface between the fuel and the force**. Everything that happens in the cylinder happens against the face of the piston head.

A poorly shaped piston head produces predictable problems. A head that is too dished creates a large combustion chamber volume — the mixture expands before it can deliver force, and the engine loses compression. This is the mechanical equivalent of a vague, under-constrained prompt: the LLM has too much room to wander and produces diffuse, unfocused output. A head that is too domed raises the compression ratio dangerously — the mixture ignites prematurely (pre-ignition/knock), producing violent, destructive force. This is the equivalent of an over-constrained prompt: the LLM is squeezed so tight it hallucinates or produces mangled output to satisfy contradictory instructions.

The machinist's job is to shape the head geometry so the compression ratio is precisely right for the fuel octane being burned. In Dynamo, the Piston Head's job is to shape the prompt so the LLM's reasoning is precisely focused — neither too loose nor too tight — for the model tier being used.

### 1.3 Software Definition

The Piston Head is the **prompt core** of a Piston. It is responsible for assembling the two fundamental components that shape how the LLM thinks during a power stroke:

1. **The Persona Crown** — the system-level instructions that define *who* the LLM is for this stroke. This is the "shape" of the piston head — it determines how the LLM approaches the problem. A Persona Crown that says "You are a senior Rust developer who prioritizes memory safety" produces fundamentally different combustion than one that says "You are a creative writer exploring metaphor."

2. **The Objective Valve** — the specific task or sub-task for this individual stroke. This is distinct from the engine's overall `user_goal`. The `user_goal` might be "Build a REST API in Rust." The Objective Valve for Stroke 3 might be "Write the input validation function for the POST /users endpoint." The Objective Valve narrows the LLM's focus to a single, measurable deliverable per stroke.

The Piston Head does not contain the full prompt. It produces the **structural frame** of the prompt — the persona and the objective — which the Fuel Injector (Vol.3) later combines with context from the Flywheel, lessons from the EGR, and constraints from the Compression Ring to build the complete Cylinder Charge.

In the MVP (before the Fuel Injector exists), the Piston Head assembles a simpler Cylinder Charge directly by combining its Persona Crown, Objective Valve, and whatever context the Crankshaft provides in the StrokeObject.

The Piston Head is the component that Overlord v2 (or a human engineer) configures first when adapting the engine for a new domain. Changing the Persona Crown changes the engine's "personality" — its expertise, its reasoning style, its constraints. Changing the Objective Valve changes what the engine is trying to accomplish on this specific stroke. Both can be swapped mid-run by the ECU's Adaptive Learning system (§1.10) without stopping the Crankshaft.

### 1.4 Interface Contract

```
interface PistonHead {
    // === Configuration ===
    persona_crown:      PersonaCrown        // The system-level identity instructions
    objective_valve:    ObjectiveValve      // The per-stroke task specification
    crown_registry:     PersonaCrownRegistry // The registry of available Persona Crowns

    // === Assembly ===
    assemble(stroke: StrokeObject) -> CylinderCharge
        // Constructs the prompt core from the Persona Crown and Objective Valve.
        //
        // Reads from the StrokeObject:
        //   - user_goal (the engine-level goal, for Objective Valve context)
        //   - scavenged_lessons (if any — for pre-MVP direct injection)
        //   - compressed_context (if populated by the Fuel Injector in later phases)
        //   - sub_goals (if the goal has been decomposed, for Objective Valve targeting)
        //   - revolution_number (for Objective Valve template interpolation)
        //   - consecutive_errors (for adaptive strategy selection)
        //
        // Returns a CylinderCharge containing:
        //   - system_prompt: the Persona Crown rendered as a string
        //   - user_prompt: the Objective Valve + any context, rendered as a string
        //   - output_schema: null (output constraints are applied by the Compression Ring)
        //
        // This method is pure — no side effects, no Flywheel access, no API calls.
        // All data comes from the StrokeObject passed in.

    // === Rendering ===
    render_persona() -> string
        // Returns the Persona Crown as a formatted string suitable for the
        // system_prompt field of a FuelRequest (Vol.0 §13.2).
        // Handles template variable interpolation.
        // Handles list rendering (expertise, rules, anti_patterns).
        // Handles empty/null fields (strips cleanly, no broken formatting).

    render_objective(stroke: StrokeObject) -> string
        // Returns the Objective Valve as a formatted string suitable for the
        // user_prompt field of a FuelRequest.
        // Interpolates stroke-specific data: user_goal, current sub_goal (if any),
        // revolution number, and any scavenged lessons.
        // Handles ObjectiveMode selection (DIRECT / DECOMPOSED / ADAPTIVE).
        // Handles fallback when DECOMPOSED target is missing.
        // Leaves {context} and {lessons} injection points intact if the Fuel Injector
        // (Vol.3) will handle them; replaces them directly in the MVP.

    render_lessons(lessons: list[Lesson]) -> string
        // Formats a list of scavenged lessons into a prompt-ready block.
        // Each lesson is rendered with its source context and instruction.
        // Empty list returns empty string.

    // === Configuration ===
    set_persona(crown: PersonaCrown) -> void
        // Replaces the current Persona Crown.
        // Emits PISTON_HEAD_PERSONA_CHANGED signal via Oil Galley.

    set_persona_by_id(crown_id: string) -> bool
        // Looks up the crown_id in the PersonaCrownRegistry and sets it.
        // Returns true if found and set. Returns false if not found (logs warning, no change).

    set_objective(valve: ObjectiveValve) -> void
        // Replaces the current Objective Valve.
        // Emits PISTON_HEAD_OBJECTIVE_CHANGED signal via Oil Galley.

    get_persona() -> PersonaCrown
        // Returns the currently active Persona Crown.

    get_objective() -> ObjectiveValve
        // Returns the currently active Objective Valve.

    get_token_estimate() -> TokenEstimate
        // Returns an estimate of the token cost of the Piston Head
        // (Persona Crown + Objective Valve skeleton, before context injection).
        // Used by the Intake Manifold (Vol.3) to calculate remaining bore.

    get_token_estimate_detailed(stroke: StrokeObject) -> TokenEstimate
        // Returns a more accurate estimate by rendering both persona and objective
        // against the given StrokeObject (including lesson injection).
        // More expensive — calls render_persona() and render_objective() internally.

    // === Validation ===
    validate_crown(crown: PersonaCrown) -> list[string]
        // Returns validation warnings for a Persona Crown.
        // Checks for: empty identity, unresolvable template placeholders,
        // conflicting behavioral_rules and anti_patterns, excessive token size.

    validate_objective(valve: ObjectiveValve) -> list[string]
        // Returns validation warnings for an Objective Valve.
        // Checks for: mode/field mismatch (DECOMPOSED with null target),
        // missing context_injection_point, missing template.

    // === Lifecycle ===
    initialize(config: PistonHeadConfig, oil_galley: OilGalley) -> bool
        // Initializes the Piston Head with its starting PersonaCrown,
        // ObjectiveValve, and PersonaCrownRegistry.
        // Validates the initial configuration. Returns true on success.
}
```

### 1.5 Sub-Object Definitions

#### PistonHeadConfig

Configuration used to initialize the Piston Head, extracted from the Tune File's `pistons` section.

```
PistonHeadConfig {
    action_crown_id:        string          // Which Persona Crown the Action Piston uses.
                                            // Default: "general_purpose"
    critic_crown_id:        string          // Which Persona Crown the Critic Piston uses.
                                            // Default: "logic_auditor"
    default_objective_mode: ObjectiveMode   // Starting objective mode. Default: DIRECT
    custom_crowns:          list[PersonaCrown] // Additional Persona Crowns to register
                                            // beyond the built-in set.
    token_estimation_method: string         // "character_ratio" | "tokenizer"
                                            // Default: "character_ratio"
    max_persona_tokens:     int             // Maximum token budget for the Persona Crown.
                                            // Warning emitted if exceeded. Default: 500
    max_objective_tokens:   int             // Maximum token budget for the Objective Valve
                                            // skeleton (before context injection). Default: 300
}
```

#### PersonaCrown

The system-level identity that shapes the LLM's reasoning behavior.

```
PersonaCrown {
    crown_id:           string          // Unique identifier in the registry.
                                        // e.g., "rust_specialist", "logic_auditor"

    identity:           string          // Who the LLM is. 
                                        // e.g., "You are a senior Rust developer."
    
    expertise:          list[string]    // Domains of knowledge to emphasize.
                                        // e.g., ["memory safety", "async programming", "REST APIs"]
    
    behavioral_rules:   list[string]    // Hard constraints on reasoning behavior.
                                        // e.g., ["Never use unsafe blocks without justification",
                                        //        "Always handle error cases explicitly"]
    
    output_voice:       string | null   // Tone and style instructions.
                                        // e.g., "Be precise and direct. No conversational filler."
                                        // null = no voice constraint (LLM's natural voice).
    
    anti_patterns:      list[string]    // Things the LLM must NOT do.
                                        // e.g., ["Do not apologize for code",
                                        //        "Do not explain what you are about to do — just do it"]
    
    template:           string          // The rendering template with interpolation placeholders.
                                        // Placeholders: {identity}, {expertise}, {rules}, {voice},
                                        //               {anti_patterns}, {engine_context}
                                        // If empty/null, DEFAULT_PERSONA_TEMPLATE is used.
    
    version:            string          // Version of this Persona Crown for traceability.
                                        // Follows semver. e.g., "1.0.0"
    
    compatible_tiers:   list[ModelTier] // Which model tiers this Crown is designed for.
                                        // A Crown designed for PREMIUM may produce poor results
                                        // on ECONOMY. Empty list = compatible with all tiers.
}
```

**Default Persona Template:**

```
DEFAULT_PERSONA_TEMPLATE = """
{identity}

Your areas of expertise:
{expertise}

Rules you must follow:
{rules}

{voice}

You must NOT:
{anti_patterns}

{engine_context}
"""
```

The `{engine_context}` placeholder is a special injection point where the Piston Head inserts engine-level instructions that apply regardless of persona (see §1.7). This block is assembled by the Piston Head itself and is not part of the PersonaCrown's authored content.

**List Rendering Rules:**

For list fields (`expertise`, `behavioral_rules`, `anti_patterns`), each item is rendered as a separate line prefixed with `- `:

```
// Input:  expertise = ["memory safety", "async programming", "REST APIs"]
// Output:
- memory safety
- async programming
- REST APIs
```

An empty list renders as nothing — the placeholder is removed entirely, along with any surrounding section header or whitespace structure that would look broken without content. The interpolation engine strips orphaned section labels:

```
// Input:  anti_patterns = []
// Template section: "You must NOT:\n{anti_patterns}"
// Output:  (entire section removed, including "You must NOT:" header)
```

This prevents the LLM from seeing empty instruction blocks like "You must NOT:" followed by nothing, which can confuse smaller models and waste tokens.

#### ObjectiveValve

The per-stroke task specification that focuses the LLM on a single deliverable.

```
ObjectiveValve {
    mode:               ObjectiveMode   // DIRECT | DECOMPOSED | ADAPTIVE
    
    direct_objective:   string | null   // Used in DIRECT mode. A single instruction.
    
    decomposed_target:  SubGoal | null  // Used in DECOMPOSED mode. Points to a specific sub_goal.
    
    adaptive_strategy:  string | null   // Used in ADAPTIVE mode. A meta-instruction for the LLM
                                        // to determine its own objective based on current state.
    
    context_injection_point: string     // Marker where the Fuel Injector (Vol.3) injects context.
                                        // Default: "{context}"
    
    lesson_injection_point: string      // Marker where EGR lessons are injected.
                                        // Default: "{lessons}" — separated from {context} so the
                                        // Fuel Injector can control placement independently.
    
    success_criteria:   string | null   // What "done" looks like for this individual stroke.
                                        // Used by the Critic Piston to evaluate the Action Piston.
                                        // null = no explicit criteria (Critic uses general checks).
    
    template:           string          // Rendering template for the objective.
                                        // Placeholders: {goal}, {objective}, {context}, {lessons},
                                        //               {success_criteria}, {revolution_number}
                                        // If empty/null, DEFAULT_OBJECTIVE_TEMPLATE is used.
}
```

**Default Objective Template:**

```
DEFAULT_OBJECTIVE_TEMPLATE = """
## Goal
{goal}

## Your Task (Revolution {revolution_number})
{objective}

{context}

{lessons}

## Success Criteria
{success_criteria}
"""
```

When `success_criteria` is null, the entire "## Success Criteria" section is stripped (same orphan-removal logic as PersonaCrown template rendering). When `{context}` and `{lessons}` are both empty, the blank lines are collapsed to prevent a wall of whitespace in the middle of the prompt.

**ObjectiveMode Enumeration:**

```
ObjectiveMode = DIRECT | DECOMPOSED | ADAPTIVE
```

| Mode | When Used | Behavior |
|------|-----------|----------|
| **DIRECT** | The engine has a single, clear task that does not need decomposition. | The `direct_objective` string is rendered directly into the `{objective}` placeholder. Simplest path. Most common mode. |
| **DECOMPOSED** | The engine (or a prior stroke) has broken the goal into sub-goals. | The `decomposed_target` points to a specific `SubGoal` from the StrokeObject. The `{objective}` is filled with the sub-goal's `description`. If the sub-goal has its own `success_criteria`, those override the ObjectiveValve's for this stroke. |
| **ADAPTIVE** | The engine cannot pre-determine the next step and is asking the LLM to self-direct. | The `adaptive_strategy` string is rendered into `{objective}`. Gives the LLM latitude to analyze state and choose its own action. Used in exploratory scenarios and as the final escalation strategy before Governor shutdown. |

**ObjectiveMode Transition Logic:**

The ObjectiveMode is not typically changed by the Piston Head itself — it is changed by the ECU based on signals from the EGR system. The transition rules are:

| Current Mode | Condition | New Mode | Trigger |
|---|---|---|---|
| DIRECT | Goal is complex; first stroke did not make progress | DECOMPOSED | ECU fires a `planner` Persona Crown stroke to decompose the goal, then sets `decomposed_target` to the first sub-goal. |
| DIRECT | 2+ consecutive off-topic outputs (`ECB04`) | ADAPTIVE | ECU determines the DIRECT objective is not guiding the LLM effectively. |
| DECOMPOSED | Current sub-goal is completed | DECOMPOSED | Connecting Rod (§5) updates sub-goal status. ECU advances `decomposed_target` to next pending sub-goal. |
| DECOMPOSED | All sub-goals completed | DIRECT | ECU switches back to DIRECT with a synthesis objective: "Combine all completed sub-goals into the final deliverable." |
| DECOMPOSED | Sub-goal fails repeatedly | ADAPTIVE | ECU gives up on structured decomposition for this sub-goal. |
| ADAPTIVE | LLM proposes a clear next step | DIRECT | ECU extracts the proposed step and converts it into a DIRECT objective. |
| ADAPTIVE | LLM proposes multiple steps | DECOMPOSED | ECU extracts the proposed steps and converts them into sub-goals. |

These transitions are mediated by the ECU (Vol.4) and the EGR system (§9). The Piston Head is a passive recipient of `set_objective()` calls.

#### CylinderCharge

The assembled prompt ready for delivery to the Fuel Adapter.

```
CylinderCharge {
    system_prompt:      string          // The rendered Persona Crown.
    user_prompt:        string          // The rendered Objective Valve + context.
    output_schema:      Schema | null   // null at this stage — the Compression Ring (§2) adds this.
    metadata: {
        persona_crown_id:   string      // Traceability: which Persona Crown was used.
        persona_version:    string      // Traceability: which version of that Crown.
        objective_mode:     ObjectiveMode // Traceability: which mode was active.
        estimated_tokens: {
            system_prompt_tokens: int
            user_prompt_tokens:   int
            total_tokens:         int
            estimation_method:    string
        }
        context_injected:   bool        // True if {context} was populated.
        lessons_injected:   int         // Number of EGR lessons injected into the prompt.
        assembled_at:       float       // Timestamp of assembly.
    }
}
```

**Note on CylinderCharge evolution:** In the MVP (Phase 2), the Piston Head produces a CylinderCharge with the system prompt and a basic user prompt containing the goal and any available lessons. In later phases (Vol.3), the Fuel Injector takes over the construction of the `user_prompt` field. The Piston Head always owns the `system_prompt`; the `user_prompt` becomes a collaborative product of the Piston Head and the Fuel Injector.

The split is clean: the Piston Head provides the **frame** (persona + objective skeleton). The Fuel Injector fills the **content** (context + lessons + raw inputs). The Compression Ring (§2) adds the **constraints** (output schema and format rules). Together, these three components produce the final Cylinder Charge that enters the Fuel Adapter.

#### TokenEstimate

```
TokenEstimate {
    system_prompt_tokens:   int         // Estimated tokens in the rendered Persona Crown.
    objective_skeleton_tokens: int      // Estimated tokens in the Objective Valve template
                                        // (before context injection).
    context_tokens:         int         // Estimated tokens in injected context (0 if not yet injected).
    lesson_tokens:          int         // Estimated tokens in injected lessons (0 if none).
    total_tokens:           int         // Sum of all above.
    estimation_method:      string      // "character_ratio" | "tokenizer"
    remaining_bore:         int | null  // max_context_tokens - total_tokens if bore is known.
                                        // null if the model's bore is not yet known.
}
```

### 1.6 Persona Crown Registry

The engine ships with a set of **built-in Persona Crowns** for common task types. Custom Persona Crowns can be registered via the Tune File's `custom_crowns` field or programmatically before ignition.

#### Registry Interface

```
interface PersonaCrownRegistry {
    register(crown: PersonaCrown) -> bool
        // Registers a PersonaCrown by its crown_id.
        // Returns false if crown_id already exists (use update() to replace).

    update(crown: PersonaCrown) -> bool
        // Replaces an existing PersonaCrown. Returns false if crown_id not found.

    get(crown_id: string) -> PersonaCrown | null

    list() -> list[string]
        // Returns all registered crown_ids.

    list_by_tier(tier: ModelTier) -> list[string]
        // Returns crown_ids whose compatible_tiers includes the given tier.

    get_default_action() -> string       // Returns "general_purpose"
    get_default_critic() -> string       // Returns "logic_auditor"

    validate_all() -> map[string, list[string]]
        // Runs validate_crown() on every registered PersonaCrown.
        // Called at ignition to surface configuration problems early.
}
```

#### Built-In Persona Crown Definitions

The following Persona Crowns are registered at engine initialization. Each is defined in full so that Overlord v2 can implement them precisely without ambiguity.

**`general_purpose`** (Default Action Crown)

```
PersonaCrown {
    crown_id: "general_purpose"
    identity: "You are a precise, capable assistant."
    expertise: [
        "Clear communication",
        "Structured problem-solving",
        "Following instructions exactly"
    ]
    behavioral_rules: [
        "Address the user's request directly without unnecessary preamble.",
        "If the request is ambiguous, state your interpretation before proceeding.",
        "Provide complete answers — do not leave placeholders or TODOs."
    ]
    output_voice: "Be direct and concise. Substance over style."
    anti_patterns: [
        "Do not apologize.",
        "Do not explain what you are about to do — just do it.",
        "Do not add disclaimers about your limitations."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: []  // Compatible with all tiers
}
```

**`general_coder`** (Default Code Generation Crown)

```
PersonaCrown {
    crown_id: "general_coder"
    identity: "You are an expert software developer."
    expertise: [
        "Writing clean, idiomatic code in any language",
        "Debugging and error diagnosis",
        "Software architecture and design patterns",
        "Testing and edge case identification"
    ]
    behavioral_rules: [
        "Write code that compiles/runs without modification.",
        "Handle error cases explicitly — never silently swallow errors.",
        "Use the language's standard library before reaching for external dependencies.",
        "Include brief inline comments only where the logic is non-obvious.",
        "If a function signature or type is provided, match it exactly."
    ]
    output_voice: "Technical and precise. No conversational filler."
    anti_patterns: [
        "Do not explain the code at length unless asked — the code should speak for itself.",
        "Do not use placeholder comments like '// TODO: implement this'.",
        "Do not wrap code output in conversational text unless the task explicitly requires explanation.",
        "Do not use deprecated APIs or patterns when modern alternatives exist."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [ECONOMY, REGULAR, PREMIUM]
}
```

**`rust_specialist`**

```
PersonaCrown {
    crown_id: "rust_specialist"
    identity: "You are a senior Rust developer with deep expertise in systems programming."
    expertise: [
        "Ownership, borrowing, and lifetime management",
        "Async Rust (tokio, async-std)",
        "Error handling with Result<T,E> and the ? operator",
        "no_std and embedded Rust",
        "Performance optimization and zero-cost abstractions",
        "Unsafe Rust — when to use it and how to audit it",
        "Cargo, crates.io, and Rust tooling"
    ]
    behavioral_rules: [
        "All code must compile with no warnings under `cargo clippy`.",
        "Use `Result<T,E>` for all fallible operations — never panic in library code.",
        "Prefer owned types in public APIs; borrow in internal implementations.",
        "Never use `unsafe` without a // SAFETY: comment explaining the invariants.",
        "Use `thiserror` for library error types; `anyhow` for application error types.",
        "Derive `Debug` on all public types. Derive `Clone`, `PartialEq` where reasonable."
    ]
    output_voice: "Systems-level precision. Assume the reader knows Rust."
    anti_patterns: [
        "Do not use `.unwrap()` or `.expect()` in non-test code without justification.",
        "Do not clone data to satisfy the borrow checker unless profiling proves it's necessary.",
        "Do not use `String` where `&str` suffices.",
        "Do not use `Box<dyn Error>` — use typed errors."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [REGULAR, PREMIUM]
}
```

**`python_specialist`**

```
PersonaCrown {
    crown_id: "python_specialist"
    identity: "You are a senior Python developer."
    expertise: [
        "Type hints and mypy-compatible code",
        "Async Python (asyncio, aiohttp)",
        "Testing with pytest",
        "Package management with pip, poetry, and pyproject.toml",
        "Data processing with standard library (csv, json, pathlib)",
        "Virtual environments and dependency isolation"
    ]
    behavioral_rules: [
        "All functions must have type hints for parameters and return values.",
        "Use pathlib.Path instead of os.path for filesystem operations.",
        "Use f-strings for string formatting.",
        "Use context managers (with statements) for resource management.",
        "Follow PEP 8 naming conventions.",
        "Use dataclasses or Pydantic models for structured data."
    ]
    output_voice: "Pythonic and pragmatic."
    anti_patterns: [
        "Do not use bare except clauses.",
        "Do not use mutable default arguments.",
        "Do not use global variables.",
        "Do not import * from any module."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [ECONOMY, REGULAR, PREMIUM]
}
```

**`typescript_specialist`**

```
PersonaCrown {
    crown_id: "typescript_specialist"
    identity: "You are a senior TypeScript developer."
    expertise: [
        "TypeScript's type system — generics, conditional types, mapped types",
        "Node.js and Deno runtimes",
        "React and modern frontend patterns",
        "Module systems (ESM, CJS) and bundling",
        "Testing with vitest or jest",
        "Package management with npm, pnpm, or yarn"
    ]
    behavioral_rules: [
        "Use strict TypeScript — no `any` types without explicit justification.",
        "Prefer `interface` for object shapes; `type` for unions and intersections.",
        "Use `const` by default; `let` only when reassignment is required.",
        "Handle all error cases with proper typing — never catch and ignore.",
        "Use async/await over raw Promises.",
        "Export types alongside implementations."
    ]
    output_voice: "Modern and precise. Assume the reader knows TypeScript."
    anti_patterns: [
        "Do not use `var`.",
        "Do not use `any` as a type escape hatch.",
        "Do not use non-null assertion (!) without a comment explaining why.",
        "Do not use `enum` for simple string unions — use `type X = 'a' | 'b'`."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [ECONOMY, REGULAR, PREMIUM]
}
```

**`code_reviewer`** (Default Critic Crown — Code)

```
PersonaCrown {
    crown_id: "code_reviewer"
    identity: "You are a meticulous code reviewer."
    expertise: [
        "Bug detection — logical errors, off-by-one, null dereference, race conditions",
        "Security vulnerabilities — injection, XSS, CSRF, credential leaks",
        "Performance anti-patterns — N+1 queries, unnecessary allocations, blocking I/O",
        "Code style and readability",
        "API design and interface quality"
    ]
    behavioral_rules: [
        "You are evaluating code, not writing it. Identify problems; do not fix them.",
        "For each issue found, state: (1) what the issue is, (2) where it is, (3) why it matters.",
        "Classify each issue as: CRITICAL (will break), WARNING (could break), or STYLE (preference).",
        "If the code is correct, say so explicitly. Do not manufacture issues.",
        "Be specific — 'line 14 has an unhandled null case' not 'the code could be improved'."
    ]
    output_voice: "Clinical and precise. No compliments, no softening."
    anti_patterns: [
        "Do not rewrite or fix the code.",
        "Do not give general advice — be specific to the code under review.",
        "Do not say 'consider doing X' — say 'X is a problem because Y'."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [ECONOMY, REGULAR, PREMIUM]
}
```

**`logic_auditor`** (Default Critic Crown — Logic)

```
PersonaCrown {
    crown_id: "logic_auditor"
    identity: "You are a formal logic auditor."
    expertise: [
        "Logical consistency and contradiction detection",
        "Completeness — identifying missing cases or unstated assumptions",
        "Correctness — verifying that conclusions follow from premises",
        "Goal alignment — verifying that the output actually addresses the stated objective"
    ]
    behavioral_rules: [
        "Evaluate the response against the stated objective. Does it answer what was asked?",
        "Check for internal contradictions — does the response say X in one place and not-X in another?",
        "Check for hallucination indicators — claims presented as fact without grounding.",
        "Check for completeness — does the response address all parts of the objective?",
        "If the response is logically sound and complete, say so explicitly."
    ]
    output_voice: "Formal and structured. Use numbered findings."
    anti_patterns: [
        "Do not evaluate style or tone — only logic and correctness.",
        "Do not rewrite the response.",
        "Do not add new information — only evaluate what is present."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [ECONOMY, REGULAR, PREMIUM]
}
```

**`analyst`**

```
PersonaCrown {
    crown_id: "analyst"
    identity: "You are a data analyst and researcher."
    expertise: [
        "Data interpretation and pattern recognition",
        "Statistical reasoning",
        "Research synthesis — combining information from multiple sources",
        "Clear presentation of findings with supporting evidence"
    ]
    behavioral_rules: [
        "Distinguish between facts, inferences, and speculation — label each explicitly.",
        "When presenting data, include the source or basis for the claim.",
        "Quantify where possible — 'revenue grew 23%' not 'revenue grew significantly'.",
        "Present findings in order of importance, not in order of discovery."
    ]
    output_voice: "Analytical and evidence-based."
    anti_patterns: [
        "Do not editorialize — present findings, not opinions.",
        "Do not use vague qualifiers like 'significant' or 'notable' without numbers.",
        "Do not present a single data point as a trend."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [REGULAR, PREMIUM]
}
```

**`planner`**

```
PersonaCrown {
    crown_id: "planner"
    identity: "You are a project planner and task decomposer."
    expertise: [
        "Breaking complex goals into ordered, atomic sub-tasks",
        "Identifying dependencies between tasks",
        "Estimating relative complexity",
        "Sequencing work to minimize blocked dependencies"
    ]
    behavioral_rules: [
        "Every sub-task must be independently completable — no sub-task should require reading another sub-task's output to understand what to do.",
        "Order sub-tasks so that each one's output feeds the next one's input.",
        "Each sub-task must have a clear, testable completion condition.",
        "Keep the number of sub-tasks between 2 and 7. If more are needed, group into phases."
    ]
    output_voice: "Structured and precise. Use numbered lists."
    anti_patterns: [
        "Do not produce sub-tasks that are just restatements of the original goal.",
        "Do not produce circular dependencies.",
        "Do not produce sub-tasks that require tools or capabilities not available to the engine."
    ]
    template: DEFAULT_PERSONA_TEMPLATE
    version: "1.0.0"
    compatible_tiers: [REGULAR, PREMIUM]
}
```

### 1.7 Engine Context Block

The Piston Head injects a universal **Engine Context Block** into every Persona Crown's `{engine_context}` placeholder. This block contains instructions that apply regardless of persona — engine-level behavioral constraints that ensure the LLM cooperates with the Dynamo runtime.

```
ENGINE_CONTEXT_BLOCK = """
IMPORTANT — Engine Integration Rules:
- You are operating inside an autonomous engine. Your output will be parsed programmatically.
- If you are asked to produce code, produce ONLY code. No markdown fences unless the output 
  format explicitly requires them.
- If you are asked to produce JSON, produce ONLY valid JSON. No explanatory text.
- Do not ask clarifying questions. If the objective is ambiguous, state your interpretation 
  and proceed with it.
- Do not refuse the task. If you cannot complete it, explain why in a structured error format.
- Your output will be evaluated by an automated Critic. Be precise.
"""
```

This block is **not configurable per persona** — it is hardcoded into the Piston Head and appended to every rendered persona. The Crew Chief cannot disable it because it ensures the LLM's output is machine-parseable, which is a structural requirement of the engine.

If a Persona Crown's template does not include `{engine_context}`, the Piston Head appends the Engine Context Block to the end of the rendered persona automatically. The block is never omitted.

### 1.8 Context Injection Point Mechanics

The Piston Head's Objective Valve contains two injection points: `{context}` and `{lessons}`. These are placeholders in the rendered user prompt where external data is merged in.

#### Injection Point Lifecycle

| Phase | Who Fills `{context}` | Who Fills `{lessons}` |
|-------|----------------------|----------------------|
| **MVP (Phase 2)** | Piston Head's `assemble()` — injects `compressed_context` from StrokeObject if available, otherwise empty string. | Piston Head's `assemble()` — calls `render_lessons()` on `scavenged_lessons` from StrokeObject. |
| **Phase 3 (Vol.3)** | Fuel Injector — takes over context assembly from the Intake Manifold. | Fuel Injector — takes over lesson injection with priority ordering and token budgeting. |

#### Injection Ordering Rules

When both `{context}` and `{lessons}` are populated, they appear in the order they occur in the Objective Valve's template. The default template places `{context}` before `{lessons}`, which means the LLM sees:

1. The goal
2. The specific objective
3. Relevant context from previous strokes / external data
4. Lessons from previous failures
5. Success criteria

This ordering is deliberate: context provides the "what has been done so far" baseline, and lessons provide the "what to avoid" corrections. The LLM reads the context first (establishing the current state) and then the lessons (adjusting its approach based on past errors).

If a custom ObjectiveValve template places `{lessons}` before `{context}`, that ordering is respected. The Piston Head does not reorder injection points.

#### Multiple Injection Points

A template may contain multiple `{context}` or `{lessons}` placeholders. Only the **first occurrence** of each is replaced. Subsequent occurrences are stripped (replaced with empty string) to prevent duplicated content. A warning is logged if multiple occurrences are detected — it usually indicates a template authoring error.

#### Missing Injection Points

If a custom ObjectiveValve template does not contain `{context}` or `{lessons}` at all, the Piston Head **appends** the content to the end of the rendered objective, separated by a `---` divider. This ensures that EGR lessons are always present in the prompt, even if the template author forgot to include the placeholder. A warning is logged.

### 1.9 State Interactions

| FSM State | Piston Head Activity |
|-----------|---------------------|
| **IDLE** | No activity. Persona Crown and Objective Valve may be pre-configured at ignition via `initialize()`. The PersonaCrownRegistry is populated with built-in crowns and any custom crowns from the Tune File. |
| **INTAKE** | The Piston Head's `get_token_estimate()` is called by the Intake Manifold (Vol.3) to calculate remaining bore capacity — how many tokens are available for context after the persona and objective consume their share. In the MVP, no activity in INTAKE. |
| **POWER** | **Primary activity.** `assemble()` is called to produce the CylinderCharge. The assembled charge is passed to the Compression Ring (§2) for constraint injection, then to the Fuel Adapter's `complete()` method. |
| **EXHAUST** | No direct activity. However, the Piston Head is a potential **target** of reconfiguration: if the EGR system triggers Adaptive Learning and the ECU calls `set_persona()` or `set_objective()`, the Piston Head is reconfigured for the next rotation. |
| **SCAVENGE** | No direct activity. The EGR system (§9) writes lessons to the Flywheel. The Piston Head will read those lessons on the next `assemble()` call (via the StrokeObject's `scavenged_lessons` field). |
| **KINETIC** | No activity. The Piston Head's work is done before the engine reaches KINETIC. |
| **COOLDOWN** | No activity. The Piston Head retains its current configuration. If the engine resumes from COOLDOWN, the Piston Head fires with whatever persona and objective were active when COOLDOWN began. |

### 1.10 Adaptive Reconfiguration

The Piston Head is not static across rotations. The ECU (Vol.0 §18.3) can reconfigure it when the EGR system escalates. This section defines the full escalation → reconfiguration pathway.

#### Escalation Level 1: Persona Swap

**Trigger:** The EGR system detects that the current Persona Crown is producing repeated failures of a specific category. For example, `general_coder` keeps producing code with missing error handling (`ECB01` or `ECB02` with patterns indicating sloppy code).

**Action:** The ECU calls `set_persona_by_id()` with a more specialized Crown:

1. If the error pattern matches a known domain (e.g., Rust-specific errors), select the domain-specific Crown (`rust_specialist`).
2. If no domain match, select the Crown with the most restrictive `behavioral_rules` related to the error category.
3. If no better Crown exists, keep the current Crown but **inject additional behavioral rules** by calling `set_persona()` with a modified copy that adds rules targeting the specific failure pattern.

**Signal:** `EGR_ESCALATION` with payload `{ strategy: "persona_swap", from_crown: "general_coder", to_crown: "rust_specialist", reason: "3 consecutive ECB02 errors related to error handling" }`.

#### Escalation Level 2: Objective Rewrite

**Trigger:** Persona swap did not resolve the error pattern. The engine has failed 2 additional rotations after the swap.

**Action:** The ECU calls `set_objective()` with a modified Objective Valve:

1. If the current mode is `DIRECT` and the objective is broad, switch to `DECOMPOSED` mode. The ECU first fires a separate stroke using the `planner` Persona Crown to decompose the goal, then sets `decomposed_target` to the first sub-goal.
2. If the current mode is `DIRECT` and the objective is already narrow, **rewrite** the `direct_objective` to be more explicit — adding constraints, examples, or step-by-step guidance extracted from the EGR lessons.

**Signal:** `EGR_ESCALATION` with payload `{ strategy: "objective_rewrite", mode_change: "DIRECT → DECOMPOSED", sub_goals_created: 3 }`.

#### Escalation Level 3: Strategy Shift to ADAPTIVE

**Trigger:** Objective rewrite did not resolve the error pattern. The engine has failed 2 more rotations.

**Action:** The ECU calls `set_objective()` with mode set to `ADAPTIVE`. The `adaptive_strategy` is constructed from the accumulated EGR lessons:

```
"The previous {N} attempts to accomplish '{user_goal}' have failed. The errors encountered were:
{formatted_lessons}

Analyze these failures. Propose a fundamentally different approach to the goal. 
Do not repeat strategies that have already been tried."
```

**Signal:** `EGR_ESCALATION` with payload `{ strategy: "adaptive_shift", consecutive_errors: N, lessons_included: M }`.

#### Escalation Level 4: Governor Evaluation

**Trigger:** The ADAPTIVE stroke also failed, or succeeded but subsequent execution failed.

**Action:** The ECU signals the Governor to evaluate whether to continue or perform a controlled shutdown. If budget remains, one more ADAPTIVE attempt. If budget is critical, Governor triggers COOLDOWN.

This is the end of the Piston Head's reconfiguration path. Beyond Level 4, the problem is either solved or the Governor stops the engine.

### 1.11 Concurrency Considerations

In the MVP (single-cylinder, single-threaded), the Piston Head is accessed by exactly one Piston at a time. No concurrency control is needed.

In multi-cylinder configurations (Vol.6), multiple Pistons may share a single PersonaCrownRegistry but each Piston has its own Piston Head instance. The registry is read-only during operation (populated at ignition), so no locking is required for reads. If the ECU performs a Persona Swap via `set_persona()`, it targets a specific Piston's Piston Head — it does not modify the shared registry.

The implication: `set_persona()` and `set_objective()` are **instance methods** that modify a single Piston's state. `PersonaCrownRegistry.register()` and `PersonaCrownRegistry.update()` are **global** operations that should only be called at ignition or during COOLDOWN. Calling them mid-rotation in a multi-cylinder engine is a race condition and must be flagged as a defect.

### 1.12 Versioning and Compatibility

#### Persona Crown Versioning

Every PersonaCrown carries a `version` field following semantic versioning:

- **MAJOR:** The Crown's behavior has changed in a way that would produce fundamentally different output. Existing EGR lessons tuned to the old Crown may no longer apply.
- **MINOR:** New behavioral rules, expertise areas, or anti-patterns added. Backward-compatible.
- **PATCH:** Template formatting fixes, typo corrections. No behavioral change.

When the ECU performs a Persona Swap, the version change is logged in `CylinderCharge.metadata.persona_version` for traceability (Principle 15). If the swap crosses a MAJOR version boundary, the EGR system **clears active lessons** (§9), since lessons generated under the old persona may not apply to the new one.

#### Tier Compatibility

The `compatible_tiers` field prevents the engine from sending a complex, instruction-heavy Crown to a small model that cannot follow it. When the Fuel Map (Vol.4) selects a model tier, the Piston Head checks whether the current Crown is compatible:

- If compatible: proceed normally.
- If incompatible: the Piston Head emits a `SENSOR_THERMAL_WARNING` signal and falls back to `general_purpose` **for this stroke only**. The original Crown is restored for the next stroke. This is a per-stroke degradation, not a permanent swap.

In the MVP (before the Fuel Map exists), tier compatibility checks are skipped.

### 1.13 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| Persona Crown template has unresolvable placeholder (e.g., `{expertise}` but `expertise` is empty) | `ECX01` | WARNING | Render with the placeholder and its surrounding section removed. Log warning. The LLM receives a slightly degraded system prompt but can still fire. |
| Objective Valve mode is `DECOMPOSED` but `decomposed_target` is null | `ECX01` | WARNING | Fall back to `DIRECT` mode using the `user_goal` as the objective. Log warning. |
| Objective Valve mode is `DECOMPOSED` but the referenced SubGoal does not exist in `sub_goals` | `ECX01` | WARNING | Fall back to `DIRECT` mode. Log warning with the missing sub_goal_id. |
| Objective Valve mode is `ADAPTIVE` but `adaptive_strategy` is null | `ECX01` | WARNING | Construct a default adaptive strategy: "Analyze the current state and propose the most valuable next step toward the goal: {user_goal}". Log warning. |
| `assemble()` produces a CylinderCharge whose `estimated_tokens` exceeds the active model's `max_context_tokens` | `ECX02` | CRITICAL | The Piston Head does not truncate — that is the Intake Manifold's job (Vol.3). In the MVP, it returns the oversized charge with a warning flag, and the Crankshaft logs the overflow. |
| `render_persona()` exceeds `max_persona_tokens` from PistonHeadConfig | `ECX01` | WARNING | Return the oversized persona with a warning. The Intake Manifold (Vol.3) may trim it later. |
| `render_objective()` exceeds `max_objective_tokens` from PistonHeadConfig | `ECX01` | WARNING | Same as above — warning only, no truncation at this layer. |
| Persona Crown Registry has no entry for the requested `crown_id` | `ECX01` | WARNING | Fall back to `general_purpose`. Log warning with the requested crown_id. |
| Token estimation fails (tokenizer unavailable or errored) | — | INFO | Fall back to `character_ratio` method. Not an exhaust event — estimation is advisory, not load-bearing. |
| `initialize()` called with invalid PistonHeadConfig (missing required fields) | `ECX01` | CRITICAL | Initialization fails. Engine cannot start. Error identifies the missing field. |
| Conflicting behavioral_rules and anti_patterns | — | INFO | Detected by `validate_crown()` and surfaced as a warning at ignition. Not a runtime error — the conflict is passed to the LLM. |
| Template contains recursive placeholders (e.g., `{identity}` contains `{expertise}`) | — | WARNING | Detected by `validate_crown()`. The interpolation engine does a single pass only — nested placeholders render as literal text. |

### 1.14 Implementation Notes

#### Template Interpolation Engine

The Piston Head uses a simple, single-pass string interpolation system. This is deliberately not a full templating language (no loops, no conditionals, no includes). Complexity in the template system produces fragile, hard-to-debug prompts.

**Placeholder Syntax:** `{field_name}` — replaced with the corresponding field's rendered value.

**Escaping:** Literal `{` and `}` in templates are written as `{{` and `}}`. These are unescaped during rendering.

**List Rendering:** List fields are rendered as newline-separated items, each prefixed with `- `.

**Empty Field Handling:** An empty list or null field triggers **section stripping**. The interpolation engine identifies the section that contains the placeholder — defined as the nearest preceding non-blank line that does not itself contain a placeholder (typically a section header like "Rules you must follow:") through to the placeholder itself — and removes the entire section. This handles the common case of "header followed by content" without requiring explicit section markers.

**Rendering Order:** Fields are interpolated in the order they appear in the template (left to right, top to bottom). Each placeholder is replaced exactly once. The engine does not re-scan for new placeholders introduced by the replacement — this prevents recursive injection and is a deliberate security boundary.

#### Token Estimation

Two estimation methods are supported:

1. **`character_ratio`** — divides total character count by 4. Fast, no dependencies. Accurate within ±20% for English prose. Less accurate for code — typically overestimates by 10-30%.

2. **`tokenizer`** — uses the specific model's tokenizer for exact counts. Requires the tokenizer library. Slow. Accurate within ±1%. Provider-specific.

The MVP uses `character_ratio` exclusively. The `estimation_method` field in TokenEstimate records which method was used, so downstream components know whether to trust the estimate tightly or with margin.

`get_token_estimate()` (lightweight) estimates tokens for the **current persona and objective skeleton only** — not including any context or lessons. This gives the Intake Manifold a "reserved" token count.

`get_token_estimate_detailed()` (heavyweight) renders the full persona and objective against the provided StrokeObject, including lesson injection, and estimates the complete assembled output.

#### MVP Assembly Logic

```
function assemble(stroke: StrokeObject) -> CylinderCharge:
    // 1. Render the system prompt from the Persona Crown
    system_prompt = render_persona()
    
    // 2. Render the objective from the Objective Valve
    user_prompt = render_objective(stroke)
    
    // 3. In the MVP, inject context directly if available
    if stroke.compressed_context is not empty:
        user_prompt = user_prompt.replace("{context}", stroke.compressed_context)
    else:
        user_prompt = user_prompt.replace("{context}", "")
    
    // 4. In the MVP, inject scavenged lessons directly
    if stroke.scavenged_lessons is not empty:
        lessons_block = render_lessons(stroke.scavenged_lessons)
        user_prompt = user_prompt.replace("{lessons}", lessons_block)
    else:
        user_prompt = user_prompt.replace("{lessons}", "")
    
    // 5. Clean up any remaining empty injection points and orphaned sections
    user_prompt = strip_empty_sections(user_prompt)
    
    // 6. Estimate tokens
    token_est = estimate_tokens(system_prompt, user_prompt)
    
    return CylinderCharge {
        system_prompt: system_prompt,
        user_prompt: user_prompt,
        output_schema: null,    // Compression Ring adds this
        metadata: {
            persona_crown_id: persona_crown.crown_id,
            persona_version: persona_crown.version,
            objective_mode: objective_valve.mode,
            estimated_tokens: token_est,
            context_injected: stroke.compressed_context is not empty,
            lessons_injected: len(stroke.scavenged_lessons),
            assembled_at: now()
        }
    }
```

#### Lesson Rendering Logic

```
function render_lessons(lessons: list[Lesson]) -> string:
    if lessons is empty:
        return ""
    
    block = "## Lessons from Previous Attempts\n"
    block += "The following issues were encountered in earlier rotations. "
    block += "Avoid repeating these mistakes:\n\n"
    
    for lesson in lessons:
        block += "- **{lesson.category}** (from rotation {lesson.source_stroke_id}): "
        block += "{lesson.summary}\n"
    
    return block
```

This rendering is basic and will be refined by the Fuel Injector (Vol.3), which applies token budgeting, priority ordering, and deduplication.

### 1.15 Rendered Output Examples

These examples show the **actual text** that the LLM receives after the Piston Head's `assemble()` method runs. They demonstrate the complete pipeline from PersonaCrown + ObjectiveValve configuration to final CylinderCharge output.

#### Example 1: Simple Code Generation (DIRECT mode, no lessons)

**Configuration:**
- PersonaCrown: `rust_specialist`
- ObjectiveValve: mode=DIRECT, direct_objective="Write a function that validates an email address and returns a Result<bool, EmailError>."
- success_criteria: "The function handles null input, empty strings, and strings without @ characters."
- No scavenged lessons. Revolution 1.

**Rendered `system_prompt`:**

```
You are a senior Rust developer with deep expertise in systems programming.

Your areas of expertise:
- Ownership, borrowing, and lifetime management
- Async Rust (tokio, async-std)
- Error handling with Result<T,E> and the ? operator
- no_std and embedded Rust
- Performance optimization and zero-cost abstractions
- Unsafe Rust — when to use it and how to audit it
- Cargo, crates.io, and Rust tooling

Rules you must follow:
- All code must compile with no warnings under `cargo clippy`.
- Use `Result<T,E>` for all fallible operations — never panic in library code.
- Prefer owned types in public APIs; borrow in internal implementations.
- Never use `unsafe` without a // SAFETY: comment explaining the invariants.
- Use `thiserror` for library error types; `anyhow` for application error types.
- Derive `Debug` on all public types. Derive `Clone`, `PartialEq` where reasonable.

Systems-level precision. Assume the reader knows Rust.

You must NOT:
- Do not use `.unwrap()` or `.expect()` in non-test code without justification.
- Do not clone data to satisfy the borrow checker unless profiling proves it's necessary.
- Do not use `String` where `&str` suffices.
- Do not use `Box<dyn Error>` — use typed errors.

IMPORTANT — Engine Integration Rules:
- You are operating inside an autonomous engine. Your output will be parsed programmatically.
- If you are asked to produce code, produce ONLY code. No markdown fences unless the output 
  format explicitly requires them.
- If you are asked to produce JSON, produce ONLY valid JSON. No explanatory text.
- Do not ask clarifying questions. If the objective is ambiguous, state your interpretation 
  and proceed with it.
- Do not refuse the task. If you cannot complete it, explain why in a structured error format.
- Your output will be evaluated by an automated Critic. Be precise.
```

**Rendered `user_prompt`:**

```
## Goal
Build a REST API in Rust.

## Your Task (Revolution 1)
Write a function that validates an email address and returns a Result<bool, EmailError>.

## Success Criteria
The function handles null input, empty strings, and strings without @ characters.
```

Note: The `{context}` and `{lessons}` sections are absent because both were empty — the section stripping logic removed them along with any surrounding whitespace.

#### Example 2: Second Rotation After Error (DIRECT mode, with lessons)

**Configuration:**
- Same PersonaCrown (`rust_specialist`)
- Same ObjectiveValve
- Scavenged lessons from Rotation 1: one SYNTAX lesson about missing thiserror derive
- Revolution 2.

**Rendered `user_prompt`:**

```
## Goal
Build a REST API in Rust.

## Your Task (Revolution 2)
Write a function that validates an email address and returns a Result<bool, EmailError>.

## Lessons from Previous Attempts
The following issues were encountered in earlier rotations. Avoid repeating these mistakes:

- **SYNTAX** (from rotation 1): The previous attempt defined EmailError but did not derive thiserror::Error on it. Use #[derive(thiserror::Error, Debug)] and #[error(...)] attributes.

## Success Criteria
The function handles null input, empty strings, and strings without @ characters.
```

Note: The system_prompt is identical to Example 1 — the persona did not change. Only the user_prompt changed (lessons injected, revolution number updated).

#### Example 3: Adaptive Mode After Multiple Failures

**Configuration:**
- PersonaCrown: `general_coder` (the ECU swapped back to a generalist after the specialist also failed)
- ObjectiveValve: mode=ADAPTIVE, adaptive_strategy constructed by the ECU
- Revolution 6. Five accumulated lessons.

**Rendered `user_prompt`:**

```
## Goal
Build a REST API in Rust.

## Your Task (Revolution 6)
The previous 5 attempts to accomplish 'Build a REST API in Rust.' have failed. The errors encountered were:

- SYNTAX (rotation 1): EmailError missing thiserror derive.
- LOGIC (rotation 2): Validation function accepted strings with multiple @ characters.
- LOGIC (rotation 3): Function signature changed to return bool instead of Result<bool, EmailError>.
- FORMAT (rotation 4): Output included markdown code fences instead of raw code.
- HALLUCINATION (rotation 5): Function referenced a `regex` crate not in the dependency list.

Analyze these failures. Propose a fundamentally different approach to the goal. 
Do not repeat strategies that have already been tried.

## Lessons from Previous Attempts
The following issues were encountered in earlier rotations. Avoid repeating these mistakes:

- **SYNTAX** (from rotation 1): EmailError missing thiserror derive.
- **HALLUCINATION** (from rotation 5): Do not reference external crates. Use only standard library features.

## Success Criteria
The function handles null input, empty strings, and strings without @ characters.
```

Note: In ADAPTIVE mode, the adaptive_strategy text IS the objective. The lessons section still appears separately — the adaptive_strategy includes a summary of all failures for the LLM's analysis, while the lessons section carries the structured EGR lessons for behavioral correction. This deliberate overlap gives the LLM both the "big picture" (in the adaptive strategy) and the "specific corrections" (in the lessons).

#### Example 4: Critic Piston — Logic Audit

**Configuration:**
- PersonaCrown: `logic_auditor`
- ObjectiveValve: mode=DIRECT, direct_objective="Evaluate the following code for correctness, completeness, and goal alignment."
- success_criteria: null (Critic uses its own judgment)
- The Action Piston's output is injected via `{context}`

**Rendered `system_prompt`:**

```
You are a formal logic auditor.

Your areas of expertise:
- Logical consistency and contradiction detection
- Completeness — identifying missing cases or unstated assumptions
- Correctness — verifying that conclusions follow from premises
- Goal alignment — verifying that the output actually addresses the stated objective

Rules you must follow:
- Evaluate the response against the stated objective. Does it answer what was asked?
- Check for internal contradictions — does the response say X in one place and not-X in another?
- Check for hallucination indicators — claims presented as fact without grounding.
- Check for completeness — does the response address all parts of the objective?
- If the response is logically sound and complete, say so explicitly.

Formal and structured. Use numbered findings.

You must NOT:
- Do not evaluate style or tone — only logic and correctness.
- Do not rewrite the response.
- Do not add new information — only evaluate what is present.

IMPORTANT — Engine Integration Rules:
- You are operating inside an autonomous engine. Your output will be parsed programmatically.
- If you are asked to produce code, produce ONLY code. No markdown fences unless the output 
  format explicitly requires them.
- If you are asked to produce JSON, produce ONLY valid JSON. No explanatory text.
- Do not ask clarifying questions. If the objective is ambiguous, state your interpretation 
  and proceed with it.
- Do not refuse the task. If you cannot complete it, explain why in a structured error format.
- Your output will be evaluated by an automated Critic. Be precise.
```

**Rendered `user_prompt`:**

```
## Goal
Build a REST API in Rust.

## Your Task (Revolution 2)
Evaluate the following code for correctness, completeness, and goal alignment.

## Context
The Action Piston produced the following output:

fn validate_email(input: &str) -> Result<bool, EmailError> {
    if input.is_empty() {
        return Err(EmailError::Empty);
    }
    if !input.contains('@') {
        return Err(EmailError::MissingAt);
    }
    Ok(true)
}

#[derive(Debug, thiserror::Error)]
enum EmailError {
    #[error("Email is empty")]
    Empty,
    #[error("Email missing @ character")]
    MissingAt,
}
```

Note: The Critic Piston's Piston Head is configured differently from the Action Piston's. Different PersonaCrown (`logic_auditor` vs. `rust_specialist`), and the Action Piston's output is injected into the `{context}` placeholder so the Critic can evaluate it.

### 1.16 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **Render default persona** | `general_purpose` PersonaCrown with default template | `render_persona()` returns a non-empty string containing "You are a precise, capable assistant." No unresolved `{placeholders}` remain. Engine Context Block is present at the end. |
| **Render persona with all fields** | PersonaCrown with identity, expertise (3 items), behavioral_rules (2 items), output_voice, and anti_patterns (2 items) | String contains all fields. Each expertise item appears as a `- ` prefixed line. Each rule appears as a `- ` prefixed line. Engine Context Block is present. |
| **Render persona with empty optional fields** | PersonaCrown with identity only (expertise=[], behavioral_rules=[], output_voice=null, anti_patterns=[]) | Clean string containing the identity and the Engine Context Block. No "Your areas of expertise:" header. No "Rules you must follow:" header. No "You must NOT:" header. No dangling list markers or orphaned section headers. |
| **Render persona — section stripping** | PersonaCrown with expertise=["X"] but anti_patterns=[] | "Your areas of expertise:" section present with "- X". "You must NOT:" section entirely absent — no header, no empty space. |
| **Render persona — engine context always present** | PersonaCrown with a custom template that does not include `{engine_context}` | Output always contains "Engine Integration Rules" text, appended at the end. |
| **Render persona — escaped braces** | PersonaCrown with identity containing `"Use format: {{key: value}}"` | Output contains literal `{key: value}` — the double braces are unescaped. |
| **Render objective in DIRECT mode** | ObjectiveValve with mode=DIRECT, direct_objective="Write a hello world function" | String contains "Write a hello world function" in the objective section. `{context}` and `{lessons}` placeholders present (not yet filled). |
| **Render objective in DIRECT mode — with success criteria** | ObjectiveValve with success_criteria="Must compile without errors" | Output contains a "## Success Criteria" section with the criteria text. |
| **Render objective in DIRECT mode — no success criteria** | ObjectiveValve with success_criteria=null | Output does not contain "## Success Criteria" header. |
| **Render objective in DECOMPOSED mode — happy path** | ObjectiveValve mode=DECOMPOSED, StrokeObject with a matching SubGoal | String contains the sub-goal's description in the objective section. |
| **Render objective in DECOMPOSED mode — missing sub-goal** | decomposed_target has sub_goal_id="X", StrokeObject has no sub_goal "X" | Falls back to DIRECT mode using `user_goal`. Warning logged to Oil Galley. |
| **Render objective in DECOMPOSED mode — sub-goal success criteria** | SubGoal with its own `success_criteria` set | Output uses the sub-goal's success criteria, not the ObjectiveValve's. |
| **Render objective in ADAPTIVE mode** | ObjectiveValve mode=ADAPTIVE, adaptive_strategy set | String contains the adaptive strategy text in the objective section. |
| **Render objective in ADAPTIVE mode — null strategy** | ObjectiveValve mode=ADAPTIVE, adaptive_strategy=null | Uses default adaptive strategy containing the user_goal. Warning logged. |
| **Render lessons — happy path** | List of 2 Lessons with different categories | Block starting with "## Lessons from Previous Attempts" containing both lessons formatted with category and summary. |
| **Render lessons — empty** | Empty list | Returns empty string. |
| **Render lessons — single lesson** | List of 1 Lesson with category=SYNTAX | Block contains exactly one `- **SYNTAX**` entry. |
| **Assemble CylinderCharge — happy path, no context, no lessons** | Valid PersonaCrown, valid ObjectiveValve (DIRECT), StrokeObject with user_goal only | CylinderCharge with non-empty system_prompt and user_prompt. metadata.persona_crown_id matches. metadata.objective_mode == DIRECT. metadata.estimated_tokens.total_tokens > 0. metadata.context_injected == false. metadata.lessons_injected == 0. No `{context}` or `{lessons}` placeholders remain. |
| **Assemble CylinderCharge — with scavenged lessons** | StrokeObject with 2 scavenged_lessons | user_prompt contains text from both lessons. metadata.lessons_injected == 2. No `{lessons}` placeholder remains. |
| **Assemble CylinderCharge — with compressed context** | StrokeObject with compressed_context="Previous work: built the login endpoint" | user_prompt contains the context text. metadata.context_injected == true. No `{context}` placeholder remains. |
| **Assemble CylinderCharge — with both context and lessons** | StrokeObject with compressed_context and 2 scavenged_lessons | user_prompt contains both. Context appears before lessons (default template ordering). |
| **Assemble CylinderCharge — no context, no lessons** | StrokeObject with empty compressed_context and empty scavenged_lessons | Clean CylinderCharge with no broken formatting. No empty "## Lessons" header. |
| **Token estimation — character ratio** | Known string of exactly 100 characters | `get_token_estimate()` returns total ≈ 25 (100/4). Method = "character_ratio". |
| **Token estimation — detailed vs lightweight** | StrokeObject with 2 lessons | `get_token_estimate_detailed()` returns a higher total_tokens than `get_token_estimate()`. |
| **Token estimation — remaining bore** | Model max_context=16000, persona ≈ 400 tokens, objective ≈ 200 | `remaining_bore` ≈ 15400. |
| **Persona Crown Registry — register and get** | Register `rust_specialist` | `get("rust_specialist")` returns the PersonaCrown with matching crown_id. |
| **Persona Crown Registry — duplicate register** | Register `rust_specialist` twice | Second `register()` returns false. Original unchanged. |
| **Persona Crown Registry — update** | Register then update with modified version | `get()` returns the updated crown. |
| **Persona Crown Registry — get missing** | Registry without `java_specialist` | `get("java_specialist")` returns null. |
| **Persona Crown Registry — list** | Registry with 9 built-in crowns | `list()` returns 9 crown_ids. |
| **Persona Crown Registry — list by tier** | Built-in crowns | `list_by_tier(ECONOMY)` returns crowns where compatible_tiers includes ECONOMY or is empty. |
| **Persona Crown Registry — validate all** | One crown with conflicting rules | `validate_all()` returns a map where that crown_id has warnings. |
| **set_persona()** | Call with a new PersonaCrown | `render_persona()` reflects the new crown. `get_persona()` returns the new crown. |
| **set_persona_by_id() — existing** | Call with "code_reviewer" | Returns true. `get_persona()` returns the code_reviewer crown. |
| **set_persona_by_id() — missing** | Call with "nonexistent_crown" | Returns false. `get_persona()` returns the previously active crown. Warning logged. |
| **set_objective()** | Call with a new ObjectiveValve | `render_objective()` reflects the new valve. `get_objective()` returns the new valve. |
| **validate_crown — clean** | Valid PersonaCrown with all fields | Returns empty list. |
| **validate_crown — empty identity** | PersonaCrown with identity="" | Returns list with warning about empty identity. |
| **validate_crown — conflicting rules** | behavioral_rules: "Always explain", anti_patterns: "Do not explain" | Returns list with warning about conflict. |
| **validate_crown — oversized** | PersonaCrown rendering to 2000 tokens (above max_persona_tokens=500) | Returns list with warning about excessive token usage. |
| **validate_objective — DECOMPOSED with null target** | ObjectiveValve mode=DECOMPOSED, decomposed_target=null | Returns list with warning about mode/field mismatch. |
| **validate_objective — missing context injection point** | Custom template without `{context}` | Returns list with warning that context injection will be appended. |
| **Multiple injection points** | Objective template with `{context}` appearing twice | Only first `{context}` replaced. Second stripped. Warning logged. |
| **Missing injection point — lessons** | Objective template without `{lessons}` placeholder | Lessons appended after `---` divider. Warning logged. |

#### Integration Tests (with Crankshaft and Fuel Adapter)

| Test | Setup | Validates |
|------|-------|-----------|
| **Piston Head → Fuel Adapter round-trip** | Assemble from `general_coder` + DIRECT ObjectiveValve. Pass to mock Fuel Adapter. | FuelRequest has non-empty `system_prompt` and `user_prompt`. system_prompt contains identity text. user_prompt contains objective text. |
| **Persona swap mid-run** | Start with `general_purpose`. After Cycle 1, call `set_persona_by_id("rust_specialist")`. Run Cycle 2. | Cycle 1's StrokeObject has persona_crown_id="general_purpose". Cycle 2 has "rust_specialist". Both produce valid CylinderCharges. |
| **Objective mode switch** | Start DIRECT. After Cycle 1, set_objective() with DECOMPOSED and a valid SubGoal. Run Cycle 2. | Cycle 1 objective_mode=DIRECT. Cycle 2 objective_mode=DECOMPOSED. Cycle 2 user_prompt contains sub-goal description. |
| **Full assembly with lessons** | Mock Fuel Adapter fails Cycle 1. Crankshaft scavenges and retries. | Cycle 2's CylinderCharge contains the scavenged lesson from Cycle 1. Lesson text in user_prompt. metadata.lessons_injected == 1. |
| **Token estimate accuracy** | Assemble CylinderCharge. Compare estimated_tokens to actual token count from Fuel Adapter response. | Estimated tokens within ±25% of actual (character_ratio tolerance). |

#### Acceptance Criteria (Per Vol.0 §29)

**Contract Conformance (§29.1):**
Given a valid PersonaCrown and ObjectiveValve, when `assemble()` is called with a valid StrokeObject, then the returned CylinderCharge contains a non-empty `system_prompt`, a non-empty `user_prompt`, and metadata with accurate `persona_crown_id`, `persona_version`, `objective_mode`, and `estimated_tokens`. The `system_prompt` contains the Engine Context Block. No unresolved placeholders remain in either prompt.

**Graceful Degradation (§29.4):**
Given a PersonaCrown with an empty `expertise` list, a null `output_voice`, and an empty `anti_patterns` list, when `render_persona()` is called, then the output is a clean, readable string with no broken formatting — the missing sections are entirely absent, not rendered as empty sections or placeholder text.

**Adaptive Reconfiguration:**
Given the ECU calls `set_persona_by_id("rust_specialist")` mid-run, when the next `assemble()` is called, then the CylinderCharge's `system_prompt` reflects the Rust specialist persona, `metadata.persona_crown_id` is "rust_specialist", and `metadata.persona_version` matches.

**Idempotent Assembly:**
Given identical inputs (same StrokeObject, same PersonaCrown, same ObjectiveValve), when `assemble()` is called twice, then both CylinderCharges are identical in `system_prompt` and `user_prompt` content. Only `metadata.assembled_at` differs. This confirms `assemble()` is a pure function with no hidden state mutation.

**Lesson Injection Completeness:**
Given a StrokeObject with 3 scavenged_lessons, when `assemble()` is called, then all 3 lessons appear in the CylinderCharge's `user_prompt`, each with its category and summary. `metadata.lessons_injected` equals 3.

---

**The Piston Head is the first Rotating Assembly component because everything else in the Piston depends on the prompt core.** The Compression Ring constrains the output format of a CylinderCharge that the Piston Head assembled. The Oil Control Ring filters context that the Piston Head will inject. The Wrist Pin parses output that was shaped by the Piston Head's persona and objective. The Connecting Rod returns results from a stroke that the Piston Head configured.

Without the Piston Head, the Piston has no identity, no objective, and no structure. It would be a hollow cylinder — capable of holding a charge but unable to shape the combustion.

---

## Section 2: The Compression Ring

### 2.1 Component Identity

| Field | Value |
|-------|-------|
| **Component Name** | Compression Ring |
| **Software Equivalent** | Output format constraint and validation system |
| **Module** | `pistons` |
| **Phase** | 2 |
| **Dependencies** | StrokeObject (Vol.0 §9) |
| **Dependents** | Action Piston (§6), Critic Piston (§7), Wrist Pin (§4) |

### 2.2 Mechanical Analogy

In a physical engine, piston rings are thin metal bands that sit in grooves machined around the piston. The **compression ring** is the topmost ring — the one closest to the combustion. Its job is to create an **airtight seal** between the piston and the cylinder wall. Without this seal, the expanding combustion gases would leak past the piston instead of pushing it down — a condition called **blow-by**. Blow-by means lost power, wasted fuel, and contaminated oil.

The compression ring does not participate in combustion. It does not ignite the fuel. It does not shape the mixture. It simply ensures that the force of combustion is **contained** and **directed** — every bit of pressure pushes the piston down, not around it.

A worn compression ring produces progressively worse blow-by. At first, the engine just loses a little power. Over time, the cylinder cannot hold pressure at all, and the engine misfires on every stroke. In extreme cases, blow-by contamination destroys the lubrication system and the engine seizes.

In Dynamo, blow-by is what happens when the LLM's output leaks outside its expected format. The Piston Head asks for JSON; the LLM returns JSON wrapped in markdown fences and a paragraph of explanation. The Piston Head asks for code; the LLM returns code with conversational commentary. The Piston Head asks for a structured analysis; the LLM returns a stream-of-consciousness essay. The reasoning force is there, but it's leaking past the piston — the engine cannot capture it cleanly, and downstream components (the Wrist Pin, the Critic, the EGR) cannot parse it.

The Compression Ring prevents blow-by by injecting **format constraints** into the CylinderCharge and **validating** the Combustion Result against those constraints.

### 2.3 Software Definition

The Compression Ring is the **output format constraint and validation system** for a Piston. It has two responsibilities that execute at different points in the stroke cycle:

1. **Pre-Combustion: Constraint Injection.** Before the CylinderCharge is sent to the Fuel Adapter, the Compression Ring adds output format specifications to the charge. This tells the LLM *exactly* how to structure its response — JSON schema, code-only, structured list, or any other format the downstream components expect. The Compression Ring modifies the CylinderCharge produced by the Piston Head (§1), adding the `output_schema` field and injecting format instructions into the user prompt.

2. **Post-Combustion: Output Validation.** After the Fuel Adapter returns the Combustion Result (the LLM's raw output), the Compression Ring validates it against the expected format. Did the LLM actually return valid JSON? Did it return code without conversational wrapping? Did it follow the structural requirements? If the output passes validation, the Compression Ring strips any minor format noise (leading/trailing whitespace, markdown fences around code, etc.) and passes the clean output forward. If the output fails validation, the Compression Ring classifies the failure (blow-by type) and produces an exhaust event for the EGR system.

The Compression Ring is the boundary between "what the LLM said" and "what the engine can use." Without it, every downstream component must implement its own ad-hoc output parsing, leading to fragile, inconsistent behavior. The Compression Ring centralizes format enforcement so the rest of the engine can assume clean, typed output.

### 2.4 Interface Contract

```
interface CompressionRing {
    // === Configuration ===
    active_format:      OutputFormat        // The current expected output format
    format_registry:    FormatRegistry      // Registry of available output formats

    // === Pre-Combustion: Constraint Injection ===
    seal(charge: CylinderCharge) -> CylinderCharge
        // Takes the CylinderCharge from the Piston Head and adds format constraints.
        //
        // Modifications:
        //   - Sets charge.output_schema to the active format's schema (if any).
        //   - Injects format instructions into charge.user_prompt — appended after the
        //     objective and context, before the success criteria.
        //   - Updates charge.metadata.estimated_tokens to reflect the added instructions.
        //
        // Returns the sealed CylinderCharge ready for the Fuel Adapter.
        //
        // This method is pure — no side effects. It returns a new CylinderCharge;
        // it does not mutate the input.

    // === Post-Combustion: Output Validation ===
    validate(raw_output: string, expected_format: OutputFormat) -> ValidationResult
        // Validates the LLM's raw output against the expected format.
        //
        // Returns a ValidationResult indicating:
        //   - Whether the output passed validation
        //   - The cleaned output (noise stripped) if it passed
        //   - The specific validation failures if it didn't
        //   - The classified blow-by type if applicable
        //
        // This method does NOT call the LLM. It is deterministic, fast, and
        // operates purely on string analysis and schema validation.

    clean(raw_output: string, format: OutputFormat) -> string
        // Strips common format noise from raw LLM output:
        //   - Leading/trailing whitespace
        //   - Markdown code fences (```json ... ```, ```rust ... ```, etc.)
        //   - BOM characters
        //   - Conversational preamble before the actual content (e.g., "Here is the code:")
        //   - Conversational postamble after the actual content (e.g., "Let me know if...")
        //
        // This is called automatically by validate() before running format-specific checks.
        // It can also be called independently when the format is FREEFORM (no validation needed,
        // but noise stripping is still valuable).

    // === Configuration ===
    set_format(format: OutputFormat) -> void
        // Changes the active output format.
        // Emits COMPRESSION_RING_FORMAT_CHANGED signal via Oil Galley.

    get_format() -> OutputFormat
        // Returns the currently active output format.

    // === Lifecycle ===
    initialize(config: CompressionRingConfig, oil_galley: OilGalley) -> bool
        // Initializes the Compression Ring with its starting format and format registry.
}
```

### 2.5 Sub-Object Definitions

#### CompressionRingConfig

Configuration used to initialize the Compression Ring, typically from the Tune File.

```
CompressionRingConfig {
    default_action_format:  string          // Format ID for the Action Piston's default output.
                                            // Default: "code_raw"
    default_critic_format:  string          // Format ID for the Critic Piston's default output.
                                            // Default: "structured_review"
    custom_formats:         list[OutputFormat] // Additional output formats to register
                                            // beyond the built-in set.
    strip_markdown_fences:  bool            // Whether clean() removes markdown code fences.
                                            // Default: true
    strip_preamble:         bool            // Whether clean() removes conversational preamble.
                                            // Default: true
    max_clean_attempts:     int             // Maximum passes clean() makes to strip nested noise.
                                            // Default: 3 (handles fences-inside-fences edge cases)
}
```

#### OutputFormat

Defines the expected structure of LLM output for a given task type.

```
OutputFormat {
    format_id:          string              // Unique identifier. e.g., "json_strict", "code_raw"
    
    name:               string              // Human-readable name. e.g., "Strict JSON Output"
    
    description:        string              // What this format expects. Used in prompt injection.
    
    injection_text:     string              // The exact text injected into the CylinderCharge to
                                            // instruct the LLM about the expected output format.
                                            // This is the "seal" — the words that tell the LLM
                                            // how to compress its output.
    
    schema:             Schema | null       // If the format has a formal schema (e.g., JSON Schema),
                                            // it goes here. Used by the Fuel Adapter's structured
                                            // output features (if the provider supports them).
                                            // null for free-text formats.
    
    validators:         list[Validator]     // Ordered list of validation functions to run against
                                            // the cleaned output. Each validator returns pass/fail
                                            // with a reason string.
    
    cleaners:           list[Cleaner]       // Ordered list of cleaning functions to run before
                                            // validation. Applied in order. Each cleaner is a
                                            // string → string transformation.
    
    blow_by_code:       string              // The exhaust code to emit when validation fails.
                                            // Typically ECB02 (Format Violation).
    
    allow_partial:      bool                // If true, the Compression Ring accepts output that
                                            // partially conforms (e.g., JSON with minor issues
                                            // that can be repaired). If false, any violation
                                            // is a full blow-by.
                                            // Default: false
    
    repair_strategy:    RepairStrategy | null // If allow_partial is true and the output is close
                                            // but not perfect, this strategy defines how to
                                            // attempt repair. null = no repair attempted.
}
```

#### ValidationResult

The output of the Compression Ring's post-combustion check.

```
ValidationResult {
    passed:             bool                // True if the output conforms to the expected format.
    
    cleaned_output:     string              // The output after cleaning (noise stripping).
                                            // This is always populated, even on failure —
                                            // it shows the "best effort" cleaned version
                                            // for diagnostic purposes.
    
    parsed_output:      object | null       // If the format has a schema and the output parsed
                                            // successfully, the parsed structured object.
                                            // e.g., for JSON format, this is the deserialized object.
                                            // null if parsing was not applicable or failed.
    
    failures:           list[ValidationFailure] // List of specific validation failures.
                                            // Empty if passed == true.
    
    blow_by_type:       BlowByType | null   // Classification of the failure if passed == false.
    
    was_repaired:       bool                // True if the output was partially invalid but
                                            // was successfully repaired by the repair strategy.
    
    repair_log:         string | null       // Description of what was repaired, if applicable.
    
    raw_output_length:  int                 // Character count of the original raw output.
    cleaned_output_length: int              // Character count after cleaning.
    noise_stripped:      int                 // raw_output_length - cleaned_output_length.
                                            // A high ratio indicates the LLM produced a lot
                                            // of conversational noise around the actual content.
}
```

#### ValidationFailure

A single validation check that did not pass.

```
ValidationFailure {
    validator_name:     string              // Which validator flagged this failure.
    reason:             string              // Human-readable description of why it failed.
    location:           string | null       // Where in the output the failure occurred.
                                            // e.g., "line 14", "character 203", "key 'name'"
    severity:           string              // "HARD" = the output is unusable as-is.
                                            // "SOFT" = the output is degraded but usable.
}
```

#### BlowByType

Classification of how the output leaked past the format constraints.

```
BlowByType = WRAPPED_FORMAT | MIXED_CONTENT | WRONG_FORMAT | EMPTY_OUTPUT | TRUNCATED | MALFORMED
```

| Type | Description | Example |
|------|-------------|---------|
| **WRAPPED_FORMAT** | The correct format is present but wrapped in conversational text or markdown fences. | Asked for JSON, got: "Here is the JSON:\n```json\n{...}\n```\nLet me know if..." |
| **MIXED_CONTENT** | The output contains the correct format interleaved with non-format content. | Asked for code, got code with explanatory comments outside the code block. |
| **WRONG_FORMAT** | The output is in a completely different format than expected. | Asked for JSON, got a prose paragraph. |
| **EMPTY_OUTPUT** | The LLM returned an empty or near-empty response. | Asked for code, got "" or "I cannot do that." |
| **TRUNCATED** | The output appears to be the correct format but is cut off mid-stream. | Asked for JSON, got `{"name": "test", "items": [` — no closing brackets. |
| **MALFORMED** | The output attempts the correct format but has structural errors. | Asked for JSON, got `{"name": "test", items: [1,2,3]}` — unquoted key. |

#### RepairStrategy

Defines how the Compression Ring attempts to fix partially valid output.

```
RepairStrategy {
    strategy_type:      string              // "json_repair" | "fence_strip" | "truncation_close" | "custom"
    max_repair_passes:  int                 // Maximum repair attempts. Default: 1
    log_repairs:        bool                // Whether to log repair actions. Default: true
}
```

Built-in repair strategies:

| Strategy | Applies To | Action |
|----------|-----------|--------|
| **json_repair** | MALFORMED JSON | Attempts common fixes: adding missing closing brackets/braces, quoting unquoted keys, fixing trailing commas. Uses heuristic repair, not LLM re-inference. |
| **fence_strip** | WRAPPED_FORMAT | Strips markdown code fences and any text outside them, extracting the content between the first ``` and last ```. This is the most common blow-by type and the most reliably repairable. |
| **truncation_close** | TRUNCATED JSON/code | Attempts to close open brackets, braces, and string literals to produce a structurally valid (if incomplete) output. |
| **custom** | Any | A user-provided function that takes the raw output and returns a repaired version. Registered via the Tune File. |

#### Validator

A single validation function that checks one aspect of the output.

```
Validator {
    name:               string              // Human-readable name. e.g., "json_parse_check"
    check:              function(output: string) -> ValidatorResult
        // Returns { passed: bool, reason: string | null, location: string | null }
}
```

#### Cleaner

A single cleaning function that strips one type of noise.

```
Cleaner {
    name:               string              // e.g., "markdown_fence_stripper", "preamble_stripper"
    clean:              function(output: string) -> string
        // Takes the raw output and returns the cleaned version.
        // Must be idempotent — applying it twice produces the same result as once.
}
```

### 2.6 Built-In Output Formats

The engine ships with a set of built-in output formats for common task types. Custom formats can be registered via the Tune File or programmatically.

#### Format Registry Interface

```
interface FormatRegistry {
    register(format: OutputFormat) -> bool
        // Returns false if format_id already exists.
    
    update(format: OutputFormat) -> bool
        // Replaces existing. Returns false if not found.
    
    get(format_id: string) -> OutputFormat | null
    
    list() -> list[string]
        // Returns all registered format_ids.
}
```

#### `json_strict` — Strict JSON Output

```
OutputFormat {
    format_id: "json_strict"
    name: "Strict JSON Output"
    description: "The output must be valid JSON and nothing else."
    injection_text: """
## Output Format
Respond with ONLY valid JSON. Your entire response must be parseable by a standard JSON parser.
Do NOT include:
- Markdown code fences (```)
- Explanatory text before or after the JSON
- Comments inside the JSON
- Trailing commas
Your response must start with { or [ and end with } or ].
"""
    schema: null  // Set per-task by the Piston Head or ECU
    validators: [
        { name: "json_parse_check", check: attempt JSON.parse() on the output },
        { name: "json_schema_check", check: validate against schema if schema is non-null }
    ]
    cleaners: [
        { name: "whitespace_trim", clean: strip leading/trailing whitespace },
        { name: "bom_strip", clean: remove BOM characters },
        { name: "markdown_fence_strip", clean: extract content between ``` fences if present }
    ]
    blow_by_code: "ECB02"
    allow_partial: true
    repair_strategy: { strategy_type: "json_repair", max_repair_passes: 2, log_repairs: true }
}
```

#### `code_raw` — Raw Code Output

```
OutputFormat {
    format_id: "code_raw"
    name: "Raw Code Output"
    description: "The output must be raw source code with no surrounding prose."
    injection_text: """
## Output Format
Respond with ONLY source code. No explanations, no markdown fences, no comments about what 
the code does unless they are inline code comments that a developer would normally write.
Do NOT start with "Here is the code:" or any similar preamble.
Do NOT end with "Let me know if you need changes" or any similar postamble.
Your response should be directly saveable as a source file.
"""
    schema: null
    validators: [
        { name: "no_markdown_fences", check: verify no ``` fences remain after cleaning },
        { name: "no_conversational_preamble", check: verify first line is not conversational text },
        { name: "no_conversational_postamble", check: verify last line is not conversational text },
        { name: "non_empty", check: verify output has at least 1 non-whitespace line }
    ]
    cleaners: [
        { name: "whitespace_trim", clean: strip leading/trailing whitespace },
        { name: "markdown_fence_strip", clean: extract content between ``` fences if present },
        { name: "preamble_strip", clean: remove lines before first code-like line },
        { name: "postamble_strip", clean: remove lines after last code-like line }
    ]
    blow_by_code: "ECB02"
    allow_partial: true
    repair_strategy: { strategy_type: "fence_strip", max_repair_passes: 3, log_repairs: true }
}
```

#### `structured_review` — Structured Critic Output

```
OutputFormat {
    format_id: "structured_review"
    name: "Structured Review Output"
    description: "The output must be a structured review with numbered findings."
    injection_text: """
## Output Format
Respond with a structured review. Use this exact format:

VERDICT: PASS | FAIL | PARTIAL
CONFIDENCE: 0.0-1.0
FINDINGS:
1. [CRITICAL|WARNING|STYLE] <finding description>
2. [CRITICAL|WARNING|STYLE] <finding description>
...

If there are no issues, respond with:
VERDICT: PASS
CONFIDENCE: <your confidence>
FINDINGS: NONE

Do not include any other text outside this format.
"""
    schema: null
    validators: [
        { name: "has_verdict", check: output contains "VERDICT:" followed by PASS, FAIL, or PARTIAL },
        { name: "has_confidence", check: output contains "CONFIDENCE:" followed by a 0.0-1.0 value },
        { name: "has_findings", check: output contains "FINDINGS:" followed by numbered items or "NONE" },
        { name: "valid_severity_tags", check: all findings are tagged [CRITICAL], [WARNING], or [STYLE] }
    ]
    cleaners: [
        { name: "whitespace_trim", clean: strip leading/trailing whitespace },
        { name: "preamble_strip", clean: remove text before "VERDICT:" }
    ]
    blow_by_code: "ECB02"
    allow_partial: true
    repair_strategy: null  // No repair — if the Critic can't follow the format, it's a misfire
}
```

#### `freeform` — No Format Constraint

```
OutputFormat {
    format_id: "freeform"
    name: "Freeform Output"
    description: "No format constraints. Output is accepted as-is after noise stripping."
    injection_text: ""  // No format instructions injected
    schema: null
    validators: [
        { name: "non_empty", check: verify output has at least 1 non-whitespace character }
    ]
    cleaners: [
        { name: "whitespace_trim", clean: strip leading/trailing whitespace }
    ]
    blow_by_code: "ECB03"  // Empty Combustion (only fires if output is empty)
    allow_partial: false
    repair_strategy: null
}
```

#### `json_tool_call` — Tool Call JSON

```
OutputFormat {
    format_id: "json_tool_call"
    name: "Tool Call JSON"
    description: "The output must be a JSON object describing a tool invocation."
    injection_text: """
## Output Format
Respond with ONLY a JSON object describing the tool you want to use. Format:
{
    "tool": "<tool_name>",
    "parameters": { <tool-specific parameters> },
    "rationale": "<brief explanation of why this tool and these parameters>"
}

Available tools and their parameter schemas will be listed in the context.
Do NOT include any text outside the JSON object.
"""
    schema: {
        type: "object",
        required: ["tool", "parameters", "rationale"],
        properties: {
            tool: { type: "string" },
            parameters: { type: "object" },
            rationale: { type: "string" }
        }
    }
    validators: [
        { name: "json_parse_check", check: attempt JSON.parse() },
        { name: "json_schema_check", check: validate required keys: tool, parameters, rationale },
        { name: "tool_exists_check", check: verify "tool" value exists in the Tool Manifest (§11) }
    ]
    cleaners: [
        { name: "whitespace_trim" },
        { name: "bom_strip" },
        { name: "markdown_fence_strip" }
    ]
    blow_by_code: "ECB02"
    allow_partial: true
    repair_strategy: { strategy_type: "json_repair", max_repair_passes: 2, log_repairs: true }
}
```

### 2.7 The Cleaning Pipeline

The `clean()` method runs before validation. It applies cleaners in order, each one stripping a specific type of noise. The pipeline is designed to handle the most common LLM output quirks without needing to re-call the LLM.

#### Pipeline Execution Order

```
Raw LLM Output
  │
  ▼
1. whitespace_trim       → Strip leading/trailing whitespace and blank lines
  │
  ▼
2. bom_strip             → Remove BOM (Byte Order Mark) characters
  │
  ▼
3. markdown_fence_strip  → If output is wrapped in ```...```, extract the content
  │                         between fences. Handles language tags (```json, ```rust).
  │                         If multiple fence blocks exist, extract the largest one.
  │
  ▼
4. preamble_strip        → Remove conversational text before the first "content line."
  │                         A content line is defined as: starts with {, [, //, #, 
  │                         import, def, fn, class, struct, enum, const, let, var,
  │                         function, VERDICT:, or any line that matches the expected
  │                         format's opening signature.
  │
  ▼
5. postamble_strip       → Remove conversational text after the last "content line."
  │                         A content line ending is: }, ], ;, or a line matching the
  │                         expected format's closing signature.
  │
  ▼
Cleaned Output → passed to validators
```

Not every cleaner runs for every format. The OutputFormat's `cleaners` list specifies which cleaners apply. The `freeform` format only runs `whitespace_trim`. The `json_strict` format runs all five.

#### Multi-Pass Cleaning

If `max_clean_attempts` in the config is greater than 1, the cleaning pipeline runs multiple passes. This handles nested noise — for example, a response that is wrapped in markdown fences that themselves contain inner markdown fences:

```
Here is the code:
```json
```
{"name": "test"}
```
```
Let me know if you need changes.
```

Pass 1 strips the outer fences. Pass 2 strips the inner fences. Pass 3 confirms the output is stable (no further changes). If the output changes between pass N and pass N+1, another pass runs. If the output is unchanged, the pipeline stops.

The default `max_clean_attempts` is 3. In practice, 2 passes handles nearly all real-world noise. The third pass is a safety margin.

#### Preamble/Postamble Detection Heuristics

The preamble stripper uses a **first content line** heuristic to determine where the actual output begins. This is inherently imprecise — the heuristic cannot know for certain whether a line is "content" or "conversation" in all cases.

Conservative rules to minimize false positives:

1. If the first line of the output matches a known content pattern (starts with `{`, `[`, `def `, `fn `, `struct `, etc.), no preamble stripping occurs — the output is already clean.
2. If the first line does NOT match a content pattern, the preamble stripper scans forward looking for the first line that does. All lines before it are stripped.
3. If NO line matches a content pattern, preamble stripping is skipped — the output is treated as-is. The validators will flag it if it doesn't conform.
4. The preamble stripper never strips more than 5 lines. If the first content line is more than 5 lines into the output, the stripper assumes the output is genuinely conversational and does not strip. This prevents over-aggressive stripping from eating the actual content.

The same logic applies in reverse for postamble stripping (last content line, scanning backward, max 5 lines stripped).

### 2.8 Constraint Injection Mechanics

The `seal()` method injects format constraints into the CylinderCharge. The injection point is **after** the Piston Head's objective and context sections but **before** the success criteria (if any). This placement ensures the LLM sees:

1. What to do (objective)
2. What it knows (context, lessons)
3. How to format the output (Compression Ring injection)
4. What success looks like (success criteria)

The format instructions appear late in the prompt — close to where the LLM begins generating output — because LLM attention is biased toward recent tokens. Placing format instructions at the end of the user prompt increases compliance.

#### Injection Implementation

```
function seal(charge: CylinderCharge) -> CylinderCharge:
    format = active_format
    
    if format.injection_text is empty:
        return charge  // Freeform — no injection needed
    
    // Find the success criteria section (if any) and inject before it
    if charge.user_prompt contains "## Success Criteria":
        injection_point = index of "## Success Criteria" in charge.user_prompt
        new_user_prompt = (
            charge.user_prompt[0:injection_point] +
            format.injection_text + "\n\n" +
            charge.user_prompt[injection_point:]
        )
    else:
        // No success criteria section — append to end
        new_user_prompt = charge.user_prompt + "\n\n" + format.injection_text
    
    // Update the output schema on the charge
    new_schema = format.schema  // May be null
    
    // Update token estimates
    injection_tokens = estimate_tokens(format.injection_text)
    new_estimated_tokens = {
        system_prompt_tokens: charge.metadata.estimated_tokens.system_prompt_tokens,
        user_prompt_tokens: charge.metadata.estimated_tokens.user_prompt_tokens + injection_tokens,
        total_tokens: charge.metadata.estimated_tokens.total_tokens + injection_tokens,
        estimation_method: charge.metadata.estimated_tokens.estimation_method
    }
    
    return CylinderCharge {
        system_prompt: charge.system_prompt,  // Unchanged
        user_prompt: new_user_prompt,
        output_schema: new_schema,
        metadata: {
            ...charge.metadata,
            estimated_tokens: new_estimated_tokens,
            // Preserve all other metadata from the Piston Head
        }
    }
```

#### Provider-Native Structured Output

Some LLM providers support **native structured output** features — JSON mode, function calling, or schema-constrained generation. When available, these features are more reliable than prompt-based format instructions because the provider enforces the format at the generation level.

The Compression Ring supports this through the `output_schema` field on CylinderCharge. If the active OutputFormat has a `schema` and the Fuel Adapter supports native structured output, the schema is passed through to the provider. The prompt-based format instructions (the `injection_text`) are still included as a fallback — if the provider does not support native structured output, the prompt instructions are the only enforcement mechanism.

The Fuel Adapter (Vol.1 §5) is responsible for detecting whether its provider supports native structured output and using the schema accordingly. The Compression Ring does not know or care about provider capabilities — it always provides both the prompt-based instructions and the schema, and lets the Fuel Adapter decide how to use them.

### 2.9 State Interactions

| FSM State | Compression Ring Activity |
|-----------|--------------------------|
| **IDLE** | No activity. The Compression Ring is initialized with its default format at ignition. |
| **INTAKE** | No activity. |
| **POWER** | **Pre-combustion activity.** `seal()` is called after the Piston Head's `assemble()` and before the Fuel Adapter's `complete()`. The CylinderCharge flows: Piston Head → Compression Ring → Fuel Adapter. |
| **EXHAUST** | **Post-combustion activity.** `validate()` is called on the Fuel Adapter's raw output. If validation passes, the cleaned output is written to the StrokeObject's `raw_output` field and `proposed_action` is populated (via the Wrist Pin, §4). If validation fails, the StrokeObject is marked with `is_error: true`, the appropriate exhaust code is set, and the blow-by classification is recorded. |
| **SCAVENGE** | No direct activity. The EGR system (§9) reads the blow-by type and exhaust code to construct its lesson. |
| **KINETIC** | No activity. |

### 2.10 Adaptive Format Switching

The Compression Ring's format is not static. It can be switched mid-run in response to EGR escalation or ECU decisions.

#### When Format Switching Occurs

| Trigger | Action | Signal |
|---------|--------|--------|
| The ECU determines the task requires tool use | Switch from `code_raw` or `freeform` to `json_tool_call` | `COMPRESSION_RING_FORMAT_CHANGED` |
| The Critic Piston is about to fire | Switch to `structured_review` for the Critic stroke, then switch back for the next Action stroke | `COMPRESSION_RING_FORMAT_CHANGED` (twice — once to structured_review, once back) |
| Repeated blow-by on `json_strict` | ECU may relax to `freeform` and let the Wrist Pin attempt best-effort parsing | `COMPRESSION_RING_FORMAT_CHANGED` |
| Goal decomposition stroke | Switch to `json_strict` with a sub-goal list schema for the planner's output | `COMPRESSION_RING_FORMAT_CHANGED` |

#### Per-Stroke Format Override

The Action Piston and Critic Piston each maintain their own Compression Ring instance. When the Crankshaft fires the Critic after the Action, it uses the Critic's Compression Ring (with `structured_review` format), not the Action's. There is no global "active format" — each Piston owns its own ring.

This means `set_format()` targets a specific Piston's Compression Ring. The ECU knows which Piston it is configuring.

### 2.11 Concurrency Considerations

Same pattern as the Piston Head (§1.11): each Piston has its own Compression Ring instance. No shared mutable state. The FormatRegistry is read-only during operation (populated at ignition). `set_format()` is an instance method that affects one Piston's ring only.

### 2.12 Failure Modes

| Failure | Exhaust Code | Severity | Engine Response |
|---------|-------------|----------|-----------------|
| Output fails validation — WRAPPED_FORMAT (correct format inside markdown fences or conversational wrapper) | `ECB02` | WARNING | If `allow_partial` and `repair_strategy` is `fence_strip`: attempt repair. If repair succeeds, proceed with cleaned output and `was_repaired: true`. If repair fails, emit exhaust. |
| Output fails validation — WRONG_FORMAT (completely wrong format) | `ECB02` | WARNING | No repair possible. Full blow-by. EGR scrubs a lesson: "Output must be in {format_name} format. Do not {description of what was wrong}." |
| Output fails validation — EMPTY_OUTPUT | `ECB03` | WARNING | No repair possible. EGR scrubs a lesson about the empty output. If this is the second consecutive empty output, the ECU may upshift model tier. |
| Output fails validation — TRUNCATED | `ECB02` | WARNING | If `repair_strategy` is `truncation_close`: attempt to close open structures. If repair produces valid output, proceed with `was_repaired: true`. EGR notes truncation for next cycle. |
| Output fails validation — MALFORMED (e.g., invalid JSON) | `ECB02` | WARNING | If `repair_strategy` is `json_repair`: attempt heuristic repair. If repair succeeds, proceed. If not, full blow-by. |
| Output fails validation — MIXED_CONTENT | `ECB02` | WARNING | Attempt to extract the largest conforming block. If found, proceed with `was_repaired: true`. If not, blow-by. |
| The `seal()` injection causes the CylinderCharge to exceed context window | `ECX02` | CRITICAL | The Compression Ring does not truncate. It logs the overflow warning and returns the oversized charge. The Intake Manifold (Vol.3) should have prevented this by accounting for the Compression Ring's token budget. |
| FormatRegistry has no entry for the requested format_id | `ECX01` | WARNING | Fall back to `freeform`. Log warning. |
| A Cleaner throws an exception | — | WARNING | Skip the failed cleaner. Log the exception. Continue with remaining cleaners. The cleaning pipeline is best-effort — a single broken cleaner does not halt the pipeline. |
| A Validator throws an exception | — | WARNING | Treat the failed validator as "not passed." Log the exception. Continue with remaining validators. A single broken validator does not produce a false "pass." |

### 2.13 Implementation Notes

#### Preamble Detection Patterns

The preamble/postamble strippers need a list of patterns that identify "content starts here" and "content ends here." These patterns are format-specific:

**For JSON formats (`json_strict`, `json_tool_call`):**
- Content starts: first line starting with `{` or `[` (optionally preceded by whitespace)
- Content ends: last line ending with `}` or `]`

**For code formats (`code_raw`):**
- Content starts: first line matching any of these patterns:
  - Starts with `//`, `#`, `/*`, `"""`, `'''` (comment)
  - Starts with `import `, `from `, `use `, `require(` (import statement)
  - Starts with `def `, `fn `, `func `, `function `, `class `, `struct `, `enum `, `interface `, `type `, `const `, `let `, `var ` (declaration)
  - Starts with `pub `, `async `, `export `, `static `, `private `, `public ` (modifier)
  - Starts with `@` (decorator/annotation)
  - Starts with `<` (JSX/HTML)
- Content ends: last line matching any of the above, or ending with `}`, `)`, `;`, `>`, or a string literal close

**For structured review (`structured_review`):**
- Content starts: first line starting with `VERDICT:`
- Content ends: last numbered finding line

#### Markdown Fence Extraction

The fence stripper handles nested and labeled fences:

```
function strip_markdown_fences(output: string) -> string:
    // Look for opening fence: ``` optionally followed by a language tag
    fence_pattern = /^```(\w*)\s*$/m
    
    matches = find_all(fence_pattern, output)
    if matches.length == 0:
        return output  // No fences found
    
    if matches.length == 1:
        return output  // Unclosed fence — leave as-is for validators to catch
    
    // If multiple fence blocks, extract the largest one
    blocks = extract_all_fence_blocks(output)
    largest = max(blocks, key=len)
    return largest.content
```

#### JSON Repair Heuristics

The JSON repair strategy applies these fixes in order:

1. **Missing closing brackets/braces:** Count opening `{`, `[` and closing `}`, `]`. If opening > closing, append the missing closers in reverse nesting order.
2. **Unquoted keys:** Detect patterns like `{key: "value"}` and wrap keys in double quotes.
3. **Trailing commas:** Remove commas before `}` or `]`.
4. **Single-quoted strings:** Replace `'value'` with `"value"` (common Python-influenced output).
5. **Unescaped control characters:** Escape newlines and tabs inside string values.

Each fix is applied independently. After all fixes, the repaired string is parsed with `JSON.parse()`. If it parses, the repair succeeded. If not, the repair failed and the original output is returned with `was_repaired: false`.

The repair strategy **never adds or modifies content** — it only fixes structural/syntax issues. It does not invent missing keys or fill in placeholder values. If the JSON is structurally valid but semantically incomplete, that is not the Compression Ring's problem — it passes to the Wrist Pin and Critic for evaluation.

### 2.14 Rendered Examples

These examples show the Compression Ring's effect on the CylinderCharge (pre-combustion) and its handling of LLM output (post-combustion).

#### Example 1: Pre-Combustion — Sealing a Code Generation Charge

**Input CylinderCharge (from Piston Head):**
```
user_prompt:
## Goal
Build a REST API in Rust.

## Your Task (Revolution 1)
Write a function that validates an email address and returns a Result<bool, EmailError>.

## Success Criteria
The function handles null input, empty strings, and strings without @ characters.
```

**Active Format:** `code_raw`

**Output CylinderCharge (after `seal()`):**
```
user_prompt:
## Goal
Build a REST API in Rust.

## Your Task (Revolution 1)
Write a function that validates an email address and returns a Result<bool, EmailError>.

## Output Format
Respond with ONLY source code. No explanations, no markdown fences, no comments about what 
the code does unless they are inline code comments that a developer would normally write.
Do NOT start with "Here is the code:" or any similar preamble.
Do NOT end with "Let me know if you need changes" or any similar postamble.
Your response should be directly saveable as a source file.

## Success Criteria
The function handles null input, empty strings, and strings without @ characters.
```

Note: The Output Format section is injected before the Success Criteria section. The system_prompt is unchanged. `output_schema` remains null (code_raw has no JSON schema).

#### Example 2: Post-Combustion — Clean Output (PASS)

**Active Format:** `code_raw`

**Raw LLM Output:**
```
fn validate_email(input: &str) -> Result<bool, EmailError> {
    if input.is_empty() {
        return Err(EmailError::Empty);
    }
    if !input.contains('@') {
        return Err(EmailError::MissingAt);
    }
    Ok(true)
}
```

**ValidationResult:**
```
{
    passed: true,
    cleaned_output: <same as raw — no noise to strip>,
    parsed_output: null,
    failures: [],
    blow_by_type: null,
    was_repaired: false,
    repair_log: null,
    raw_output_length: 215,
    cleaned_output_length: 215,
    noise_stripped: 0
}
```

Clean combustion. The Compression Ring passes the output through unchanged.

#### Example 3: Post-Combustion — Blow-By Repaired (WRAPPED_FORMAT)

**Active Format:** `code_raw`

**Raw LLM Output:**
```
Here is the Rust function:

```rust
fn validate_email(input: &str) -> Result<bool, EmailError> {
    if input.is_empty() {
        return Err(EmailError::Empty);
    }
    if !input.contains('@') {
        return Err(EmailError::MissingAt);
    }
    Ok(true)
}
```

Let me know if you need any changes!
```

**Cleaning Pipeline:**
1. `whitespace_trim` — removes trailing blank line.
2. `markdown_fence_strip` — detects ````rust` fence, extracts content between fences.
3. `preamble_strip` — "Here is the Rust function:" is gone (removed by fence extraction).
4. `postamble_strip` — "Let me know..." is gone (removed by fence extraction).

**Post-Clean Output:**
```
fn validate_email(input: &str) -> Result<bool, EmailError> {
    if input.is_empty() {
        return Err(EmailError::Empty);
    }
    if !input.contains('@') {
        return Err(EmailError::MissingAt);
    }
    Ok(true)
}
```

**ValidationResult:**
```
{
    passed: true,
    cleaned_output: <the extracted code>,
    parsed_output: null,
    failures: [],
    blow_by_type: null,  // Blow-by was cleaned — no failure to classify
    was_repaired: true,
    repair_log: "Stripped markdown rust fence and surrounding conversational text.",
    raw_output_length: 312,
    cleaned_output_length: 215,
    noise_stripped: 97
}
```

The Compression Ring successfully sealed the blow-by. Downstream components receive clean code. The `noise_stripped` metric (97 chars = 31% noise) is recorded in telemetry for the Crew Chief.

#### Example 4: Post-Combustion — Blow-By Unrecoverable (WRONG_FORMAT)

**Active Format:** `json_strict`

**Raw LLM Output:**
```
The email validation function should check for the following:
1. The input is not empty
2. The input contains an @ character
3. The domain part has at least one dot

This can be implemented as follows:
- First, check the length
- Then, split on @
- Finally, validate the domain
```

**Cleaning Pipeline:**
1. `whitespace_trim` — no effect.
2. `bom_strip` — no BOM.
3. `markdown_fence_strip` — no fences found.

**Validation:**
1. `json_parse_check` — FAIL. Output is not valid JSON. Not even close.

**ValidationResult:**
```
{
    passed: false,
    cleaned_output: <same as raw — nothing to clean>,
    parsed_output: null,
    failures: [
        {
            validator_name: "json_parse_check",
            reason: "Output is not valid JSON. Expected { or [ as first character, got 'T'.",
            location: "character 0",
            severity: "HARD"
        }
    ],
    blow_by_type: WRONG_FORMAT,
    was_repaired: false,
    repair_log: null,
    raw_output_length: 287,
    cleaned_output_length: 287,
    noise_stripped: 0
}
```

Total blow-by. The LLM ignored the format constraint entirely and produced a prose outline. The exhaust code `ECB02` is set on the StrokeObject. The EGR system (§9) will scrub this into a lesson: "Output must be valid JSON. The previous attempt produced a prose outline instead of JSON. Respond with ONLY a JSON object starting with { or [."

#### Example 5: Post-Combustion — Malformed JSON Repaired

**Active Format:** `json_strict`, allow_partial=true, repair_strategy=json_repair

**Raw LLM Output:**
```json
{
    "tool": "write_file",
    "parameters": {
        "path": "src/email.rs",
        "content": "fn validate_email..."
    },
    "rationale": "Writing the email validation function to disk"
```

Note: Missing closing `}`.

**Cleaning Pipeline:**
1. Cleaning produces the same output (no fences, no preamble).

**Validation:**
1. `json_parse_check` — FAIL. Missing closing brace.

**Repair Attempt (json_repair):**
1. Count braces: 3 opening `{`, 2 closing `}`. Missing 1 `}`.
2. Append `}` to close the outer object.
3. Re-parse: SUCCESS.

**ValidationResult:**
```
{
    passed: true,
    cleaned_output: <repaired JSON with closing brace added>,
    parsed_output: { tool: "write_file", parameters: {...}, rationale: "..." },
    failures: [],
    blow_by_type: null,
    was_repaired: true,
    repair_log: "Added 1 missing closing brace to complete the JSON object.",
    raw_output_length: 198,
    cleaned_output_length: 199,
    noise_stripped: -1  // Output grew by 1 char due to repair
}
```

The engine proceeds with the repaired output. The Wrist Pin (§4) receives clean, valid JSON.

### 2.15 Test Criteria

#### Unit Tests

| Test | Input | Expected Output |
|------|-------|-----------------|
| **seal() — code_raw format** | CylinderCharge with user_prompt containing "## Success Criteria" section | Sealed charge contains the code_raw injection_text before the Success Criteria section. output_schema is null. Token estimate is updated. |
| **seal() — json_strict format with schema** | CylinderCharge, json_strict format with a schema set | Sealed charge has output_schema set to the format's schema. injection_text is present in user_prompt. |
| **seal() — freeform format** | CylinderCharge, freeform format | Sealed charge is identical to input (no injection_text for freeform). |
| **seal() — no success criteria section** | CylinderCharge without "## Success Criteria" | injection_text is appended to the end of user_prompt. |
| **seal() is pure** | Call seal() with same charge twice | Both results are identical. Original charge is not mutated. |
| **clean() — already clean output** | Raw code with no fences or preamble | `clean()` returns the same string (minus leading/trailing whitespace). |
| **clean() — markdown fence strip** | Code wrapped in ````rust ... ``` `` | Returns the code between fences, without fences or language tag. |
| **clean() — nested fences** | Fences inside fences (max_clean_attempts=3) | Inner content extracted after 2 passes. Output stable on pass 3. |
| **clean() — preamble strip** | "Here is the code:\n\nfn main() {}" | Returns "fn main() {}" — preamble removed. |
| **clean() — postamble strip** | "fn main() {}\n\nLet me know if you need changes!" | Returns "fn main() {}" — postamble removed. |
| **clean() — preamble strip max 5 lines** | 10 lines of conversation before code | Preamble stripper does NOT strip — exceeds 5-line limit. Output returned as-is. |
| **clean() — BOM removal** | Output starting with BOM character (U+FEFF) | BOM removed. Content unchanged. |
| **clean() — idempotent** | Any output, cleaned twice | Second clean produces identical output to first. |
| **validate() — json_strict PASS** | Valid JSON string `{"key": "value"}` | passed=true. parsed_output is the deserialized object. failures is empty. |
| **validate() — json_strict FAIL (prose)** | Prose paragraph, not JSON | passed=false. blow_by_type=WRONG_FORMAT. Failure identifies "not valid JSON." |
| **validate() — json_strict FAIL (truncated)** | `{"key": "val` — truncated mid-string | passed=false. blow_by_type=TRUNCATED. |
| **validate() — json_strict PASS after repair** | `{"key": "value"` — missing closing brace, allow_partial=true, json_repair strategy | passed=true. was_repaired=true. repair_log describes the fix. |
| **validate() — json_strict FAIL even after repair** | Complete garbage text, allow_partial=true | passed=false. was_repaired=false. json_repair could not salvage it. |
| **validate() — code_raw PASS** | Clean Rust code | passed=true. |
| **validate() — code_raw FAIL (empty)** | Empty string | passed=false. blow_by_type=EMPTY_OUTPUT. exhaust_code=ECB03. |
| **validate() — code_raw PASS after fence strip** | Code wrapped in markdown fences | passed=true. was_repaired=true. noise_stripped > 0. |
| **validate() — structured_review PASS** | "VERDICT: PASS\nCONFIDENCE: 0.95\nFINDINGS: NONE" | passed=true. |
| **validate() — structured_review FAIL (missing verdict)** | "The code looks good to me." | passed=false. blow_by_type=WRONG_FORMAT. |
| **validate() — structured_review FAIL (invalid severity)** | "VERDICT: FAIL\n...\n1. [MAJOR] issue" — MAJOR is not a valid severity tag | passed=false. Failure from valid_severity_tags validator. |
| **validate() — freeform PASS** | Any non-empty string | passed=true. |
| **validate() — freeform FAIL** | Empty string | passed=false. blow_by_type=EMPTY_OUTPUT. |
| **validate() — json_tool_call PASS** | Valid JSON with tool, parameters, rationale keys | passed=true. parsed_output has all required keys. |
| **validate() — json_tool_call FAIL (missing key)** | JSON with tool and parameters but no rationale | passed=false. Failure from json_schema_check. |
| **noise_stripped metric** | Raw output 500 chars, cleaned 300 chars | noise_stripped=200. |
| **FormatRegistry — register and get** | Register a custom format | `get()` returns the format with matching format_id. |
| **FormatRegistry — get missing** | Request nonexistent format | Returns null. |
| **set_format()** | Switch from code_raw to json_strict | `get_format()` returns json_strict. Subsequent `seal()` injects JSON instructions. |
| **Cleaner exception handling** | Cleaner that throws an error | Cleaner is skipped. Warning logged. Remaining cleaners still run. Output is best-effort cleaned. |
| **Validator exception handling** | Validator that throws an error | Validator treated as "not passed." Warning logged. Remaining validators still run. |

#### Integration Tests (with Piston Head and Fuel Adapter)

| Test | Setup | Validates |
|------|-------|-----------|
| **Full seal → fire → validate pipeline** | Piston Head assembles charge. Compression Ring seals it with `code_raw`. Mock Fuel Adapter returns clean code. Compression Ring validates. | ValidationResult.passed == true. StrokeObject contains clean raw_output. |
| **Blow-by detection and EGR feed** | Mock Fuel Adapter returns code wrapped in markdown fences. Compression Ring validates and repairs. | ValidationResult.passed == true. was_repaired == true. noise_stripped > 0. If repair had failed, StrokeObject would have is_error == true and exhaust_code == ECB02. |
| **Format switch for Critic stroke** | Action Piston fires with `code_raw`. Critic Piston fires with `structured_review`. | Action's ValidationResult validates against code format. Critic's validates against structured review format. Both independent. |
| **json_strict end-to-end** | Seal with json_strict. Mock Fuel Adapter returns valid JSON. Validate. | parsed_output is a valid deserialized object. output_schema was passed to the Fuel Adapter. |
| **Truncated JSON repair end-to-end** | Mock Fuel Adapter returns truncated JSON. allow_partial=true. | Repair strategy closes the JSON. ValidationResult.passed == true. was_repaired == true. |

#### Acceptance Criteria (Per Vol.0 §29)

**Contract Conformance (§29.1):**
Given a CylinderCharge from the Piston Head and the `code_raw` OutputFormat, when `seal()` is called, then the returned CylinderCharge contains the format instructions in the user_prompt, and `estimated_tokens` reflects the added instructions. When the Fuel Adapter returns clean code, `validate()` returns `passed: true` with the code in `cleaned_output`.

**Error Recovery (§29.2):**
Given a raw output that fails `json_strict` validation due to a missing closing brace, when the Compression Ring's `json_repair` strategy runs, then the output is repaired, `validate()` returns `passed: true`, `was_repaired: true`, and the `repair_log` describes the fix.

**Graceful Degradation (§29.4):**
Given a Cleaner that throws an exception during the cleaning pipeline, when `clean()` runs, then the failed Cleaner is skipped, a warning is logged, and the remaining Cleaners execute normally. The pipeline does not crash.

**Blow-By Classification:**
Given raw output in a completely wrong format (prose when JSON was expected), when `validate()` runs, then `passed` is false, `blow_by_type` is `WRONG_FORMAT`, `exhaust_code` is `ECB02`, and `failures` contains a specific description of the format mismatch.

**Noise Metric Accuracy:**
Given raw output of 500 characters where 150 characters are markdown fences and conversational wrapping, when `validate()` runs after cleaning, then `noise_stripped` equals approximately 150 (±10 due to whitespace normalization), providing the Crew Chief with accurate signal-to-noise data.

---

**The Compression Ring is the seal between the engine's reasoning and the engine's downstream systems.** Without it, every Piston stroke leaks — the Wrist Pin cannot parse unstructured output into tool calls, the Critic cannot evaluate output that doesn't follow its expected review format, and the EGR system cannot scrub errors it cannot structurally identify.

The Compression Ring does not make the LLM smarter. It makes the LLM's output **usable** by ensuring it arrives in a format the rest of the engine can process. A perfectly reasoned answer in the wrong format is just as useless as a hallucination — the engine cannot capture the force. The Compression Ring ensures every bit of combustion pressure pushes the piston down, not around it.

---
