# Project Dynamo: The Agentic Engine Framework

> AI Orchestration as a **Mechanical Engine** — not a linear workflow.

Most AI systems are "gliders" — they require constant human prompting to stay aloft. Dynamo is an **Internal Combustion Engine for Logic**, sustaining its own momentum through reciprocating feedback loops.

## The Engine Analogy

| Component | Mechanical | Software |
|-----------|-----------|----------|
| **Intake** | Air + Fuel | Multi-modal data (User intent + System State + Environment) |
| **Compression** | Squeeze mixture | RAG + State memory → high-density context |
| **Power Stroke** | Ignition | LLM inference → hypothesized action |
| **Exhaust** | Waste gases | Failed code, API timeouts, hallucinations |
| **Scavenger** | Turbo recapture | Error learning → pre-heat next intake |
| **Kinetic Energy** | Mechanical output | Actual work performed |

## The Crankshaft (Core Loop)

```
┌─→ INTAKE ──→ COMPRESSION ──→ POWER STROKE ──→ VERIFICATION ─┐
│                                                                │
│   EXHAUST ←── SCAVENGING ←── TELEMETRY ←── CRITIC ───────────┘
│       │                                                        
│       └── Error data feeds back into next INTAKE               
└────────────────────────────────────────────────────────────────┘
```

## Development Levels

| Level | Name | Description |
|-------|------|-------------|
| 1 | **Crankshaft** | Basic Python/Rust loop that self-corrects |
| 2 | **Transmission** | Tool-use integration (Filesystem, Web, APIs) |
| 3 | **The Governor** | Cost and latency optimization logic |
| 4 | **Turbocharging** | Multi-agent parallel processing |

## Architecture

### Module A: Intake Manifold & Fuel Injector (Context & State)
- **State Store (Flywheel):** Fast KV database holding operation history
- **Augmenter (Mixing Chamber):** Combines raw input with relevant state
- **Output:** High-octane compressed context packet

### Module B: Power Stroke Assembly (Logic Kernel)
- **Action Piston:** LLM generates hypothesized output
- **Critic Piston:** Cheaper LLM checks combustion quality
- **Output:** Refined action proposal

### Module C: Exhaust & Scavenging System (Telemetry)
- **Telemetry Sensor:** Measures heat (latency/cost) and exhaust (errors)
- **Scavenger Line:** Writes failure data back to State Store
- **Gearing (End Stop):** Determines if kinetic goal achieved

## Thermal Management

Dynamo automatically shifts between models based on load:
- **Idle:** Small, cheap models for maintenance tasks
- **Cruising:** Medium models for standard reasoning
- **Wide Open Throttle:** Heavy models only when high-torque reasoning required

## License

MIT
