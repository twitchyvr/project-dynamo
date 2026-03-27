# Project Dynamo: The Agentic Engine Framework

## 1. The Vision
Project Dynamo is a software framework that treats AI Orchestration as a **Mechanical Engine** rather than a linear workflow. Most AI systems are "gliders"—they require constant human prompting to stay aloft. Dynamo is designed to be an **Internal Combustion Engine for Logic**, capable of sustaining its own momentum through reciprocating feedback loops, regulated by a central Electronic Control Unit (ECU).

## 2. The Engine Analogy
We define the software components using mechanical equivalents to prioritize performance, efficiency, and sustained "life."

* **The Intake (Input):** Multi-modal data (User intent + System State + Environment).
* **The Compression (Context):** The process of "squeezing" raw data into a high-density prompt using RAG and State memory.
* **The Power Stroke (Inference):** The LLM execution that generates a hypothesized action or solution.
* **The Exhaust (Waste/Errors):** Failed code, API timeouts, or hallucinations.
* **The Scavenger (Learning):** A system that captures "Exhaust" and feeds it back into the next Intake to "pre-heat" the logic.
* **Kinetic Energy (Output):** The actual work performed (e.g., a file written, a server deployed, a complex problem solved).

## 3. The ECU & Electronics (The Intelligence Layer)
The engine's hardware is governed by a persistent middleware layer that monitors telemetry and adjusts timing in real-time.

* **The Wiring Harness (Stroke Object):** The standardized data schema that travels between all components, carrying the prompt, the output, and the sensor data.
* **The ECU (Orchestrator):** The decision-making hub. It controls the **Fuel Map** (routing complex tasks to heavy models like Gemini Pro, and simple tasks to fast models like Flash) and manages **Ignition Timing** (when to fire the API call).
* **O2 Sensor (Token Monitor):** Tracks context window richness. Alerts the ECU if the prompt is too lean (lacking context) or too rich (wasting tokens).
* **Knock Sensor (Validation):** A fast logic check that listens for "knocking" (hallucinations or contradictions) in the AI's output.
* **Thermal Sensor (Cost/Latency):** Monitors the real-world cost and execution time of each stroke.
* **OBD-II Port (Diagnostics):** A real-time telemetry output stream for the developer to monitor RPM, Torque, and Error rates.

## 4. The Crankshaft (The Core Loop)
The "Crankshaft" is the central rhythm of the software. It ensures that every action taken by the AI is immediately followed by a "Critic" or "Verification" stroke, directed by the ECU.

1. **Stroke 1 (Action):** The AI proposes a move.
2. **Stroke 2 (Verification):** The system tests the move against reality.
3. **The Rotation:** The result (Success or Exhaust) is indexed and immediately drives the next Stroke.

## 5. Why This Is Unique
Unlike existing "Chat" frameworks, Dynamo focuses on:
* **Thermal Management:** Automatically downshifting to smaller models (low-cost) for "idling" and upshifting to heavy models (high-cost) only when high-torque reasoning is required.
* **Reciprocating Life:** The system does not "stop" on an error; it treats an error as high-pressure fuel for the next cycle.
* **Hardware-Agnostic Timing:** Designed to run lean on local hardware while leveraging cloud power only when the "throttle" is wide open.

## 6. The Machining Order (Development Path)
To ensure the engine does not seize, components must be built in this strict sequence:

* **Phase 0 (The Wiring):** Define the `StrokeObject` schema so all parts speak the same language.
* **Phase 1 (The Block):** Code the Crankshaft loop and the local State Flywheel (Memory).
* **Phase 2 (The ECU):** Build the Orchestrator, Fuel Map, and Sensor Suite (Token/Cost monitoring).
* **Phase 3 (The Assembly):** Connect the Action-Critic Pistons and the Scavenger logic.
* **Phase 4 (The Drivetrain):** Tool-use integration (Filesystem, Web, APIs).

We are building the central backbone—the Crankshaft—which converts linear "strokes" (discrete AI actions) into continuous rotational energy (a sustained autonomous process).

Each component here is a fractal; diving into "Compression" will reveal sub-systems for context management, embedding strategies, and prompt engineering.

Here is a very high-level architectural draft of the Agentic Crankshaft V1.
Phase 1: The Core Crankshaft Assembly (High-Level MVP)

We begin with a single, two-stroke cycle. The goal is not a finished product, but a system that can sustain its own motion through feedback.
This prototype consists of three core structural modules (or "main bearings") that support the crankshaft's rotation.
Module A: The Intake Manifold & Fuel Injector (Context & State)

This module ensures the AI has exactly the right context. If you just send the same prompt every time, the engine stalls.
 * The State Store (Flywheel): A fast Key-Value database (like Redis or even just a local JSON structure) that holds the history of the engine's operation and current variables.
 * The Augmenter (The Mixing Chamber): A function that takes the raw user input and "mixes" it with the relevant current state.
 * Output: A "high-octane" compressed context packet.

Module B: The Power Stroke Assembly (The Logic Kernel)
This is where the actual LLM (e.g., Gemini, Llama) sits. We treat it as a black-box processing cylinder.
 * Action Piston: Takes the context packet and generates a hypothesized output or action.
 * Critic Piston (Internal Combustion Check): A separate internal logic step (or a faster, cheaper LLM) that checks the "combustion quality" of the Action Piston's output. Does it look right? Did it error?
 * Output: A refined Action proposal.

Module C: The Exhaust and Scavenging System (Telemetry)
This module is unique to your approach. It doesn't just discard "errors"; it uses them to pre-heat the next intake cycle.
 * The Telemetry Sensor: Measures "Heat" (latency/cost) and "Exhaust" (error signals).
 * The Scavenger Line: If Module B failed or generated high exhaust, this module writes that failure data back into the State Store (Module A).
 * The Gearing (The End Stop): A final function that determines if the engine has achieved its kinetic goal. If so, it disengages the clutch and outputs the final result. If not, it triggers the next intake stroke.

The Functional Flow: One Revolution
 * Crank: System receives initial user input.
 * Intake/Compression (Module A): The system combines user input + current system state. It constructs a "cylinder charge" (a rich prompt).
 * Power Stroke (Module B - Action): The primary AI processes the charge and proposes an operation (e.g., "Run Python code to get the user's IP address").
 * Exhaust Stroke (Module B - Critic): The second AI layer checks the proposal. ("Did this Python code have a syntax error?")
 * Scavenging (Module C): The Critic finds an error. This "Exhaust" data ("SyntaxError on line 3") is captured and written to the State Store (Module A).
 * Next Revolution: The Crankshaft rotates. The Intake (Module A) pulls in the previous raw input plus the new "Exhaust" context ("Avoid SyntaxError on line 3").
 * Sustained Motion: The cycle continues until the Power Stroke produces a valid solution that meets the "Gearing" requirements.

Depth and Infinite Branching (A Glimpse of the Branches)
You are absolutely correct that this is a fractal design. Here is where the branches quickly become deep subsystems:
| Crankshaft Part | Divergent Sub-systems (The "Infinite Branches") |
|---|---|
| Module A (State Store) | Branch: "Cylinder Balancing" – If the state database gets too large, how do we perform automatic compression or summarization? |
| Module A (The Mixer) | Branch: "Contextual Relevance Engine" – How do we know which historical data is relevant to the current stroke? (Leads to Vector DB design). |
| Module B (Power Stroke) | Branch: "Model Switching" – When the "heat" is high (expensive tasks), how does the system automatically switch to a cheaper LLM without losing the crankshaft's timing? |
| Module C (Telemetry) | Branch: "Proactive Tuning" – If the system notices a pattern in the "exhaust" (errors), how does it rewrite its own internal instructions for future revolutions? |
Next Step

To move this from a "cool idea" to a "functioning engine," we have to look at the infrastructure and physics of the system. In a real engine, you don't just need the block and pistons; you need a cooling system, a fuel source, and a way to measure performance.

If we are going to build this out, here are the non-coding pillars we need to define:
1. The "Fuel" Strategy (Data & Context)
An engine is only as good as what you feed it.
 * Context Density: How do we "compress" information? If we feed the AI too much data, it gets "flooded" (sluggish and expensive). If we feed it too little, it "stalls" (hallucinates).
 * Memory vs. State: We need to decide how the engine "remembers" previous strokes. Is it a short-term buffer (like a carburetor) or a long-term database (like an ECU memory)?
2. The "Thermal" Management (Cost & Latency)
In the AI world, "Heat" is money and time.
 * The Throttle: When do we use a "heavy" model (like Gemini 1.5 Pro) versus a "light" model (like Gemini 1.5 Flash)?
 * Efficiency Standards: We need to define what "success" looks like. Is a 3-second cycle "idling," and is a 30-second cycle a "heavy load"?
3. The "Exhaust" Philosophy (Error Handling)
This is the most unique part of your vision.
 * Scavenging: Usually, when code fails, the program just stops. In our engine, we need to define how to "scrub" that failure. How do we turn a "Syntax Error" into a "Instructional Adjustment" for the next rotation?
 * Waste Management: What do we do with the logs? Do we throw them away, or do we use them to "tune" the engine for the next time it runs?
4. The "Transmission" (User Interface)
How does a human interact with this engine?
 * The Dashboard: Since you're a crew chief, think about telemetry. Do you want to see a chat box, or do you want to see "RPM," "Torque," and "Fuel Consumption" (tokens)?
 * The Steering: How does the user change the "direction" of the engine while it’s already mid-cycle?
5. Community & Governance (The "Open Source" Build)
If you want collaborators, we need to define the "Blueprints."
 * Standardization: If someone else wants to build a "piston" (a specific AI agent) for your engine, what are the specs they need to follow so it fits the "crankshaft"?
 * Licensing: How do we keep it open while protecting the core architecture you're dreaming up?

If we are going to build an Engine, we have to start with the Crankshaft. Without the central rotating assembly to translate energy into motion, everything else (the fuel, the body, the wheels) is just a pile of parts.

In software terms, the Crankshaft is the Control Loop. It is a script that doesn't just run once and quit; it "idles" or "rotates" through a cycle of:
 * Observation (Intake)
 * Reasoning (Compression/Power)
 * Execution (Kinetic)
 * Self-Correction (Exhaust Scavenging)
Here is a high-level Python draft of that "Crankshaft" logic. This is the "bare metal" code designed to show how a loop can sustain its own life by feeding its errors back into itself.
import time

class DynamoCrankshaft:
    def __init__(self):
        self.state = {"cycle_count": 0, "exhaust_history": []}
        self.is_running = True

    def intake(self, user_goal):
        """Combines the goal with previous 'exhaust' (errors) to refine the next stroke."""
        compression = {
            "goal": user_goal,
            "previous_failures": self.state["exhaust_history"][-3:], # Scavenge last 3 errors
            "timestamp": time.time()
        }
        return compression

    def power_stroke(self, compressed_context):
        """The AI Logic Kernel. Here, the AI attempts to solve the goal."""
        print(f"--- Cycle {self.state['cycle_count']}: Power Stroke ---")
        # Logic for LLM call would go here. 
        # For this draft, let's simulate a 'failure' that needs scavenging.
        if self.state['cycle_count'] < 2:
            return {"status": "error", "output": "SyntaxError: Unexpected token"}
        return {"status": "success", "output": "Task Completed: Kinetic Energy Released"}

    def scavenger(self, stroke_result):
        """Analyzes the 'Exhaust'. If it's an error, it saves it to 'pre-heat' the next intake."""
        if stroke_result["status"] == "error":
            print(f"Exhaust detected: {stroke_result['output']}. Scavenging for next cycle...")
            self.state["exhaust_history"].append(stroke_result["output"])
            return False # Engine keeps turning
        else:
            print("Clean combustion. Goal achieved.")
            return True # Goal reached, engine can idle/stop

    def rotate(self, user_goal):
        """The main crankshaft rotation."""
        while self.is_running:
            self.state["cycle_count"] += 1
            
            # 1. Intake & Compression
            charge = self.intake(user_goal)
            
            # 2. Power Stroke
            result = self.power_stroke(charge)
            
            # 3. Exhaust Scavenging & Kinetic Output
            finished = self.scavenger(result)
            
            if finished or self.state["cycle_count"] > 5:
                self.is_running = False
                print("Final Output:", result["output"])

# Start the engine
engine = DynamoCrankshaft()
engine.rotate("Build a simple calculator function in Rust.")

Why this is the starting point:
 * It handles failure as fuel: Notice the exhaust_history. If the AI fails, the engine doesn't crash; it just adds that failure to the "Intake" for the next lap.
 * It’s a Skeleton: This is the "block." We can now bolt on different "Cylinders" (different AI models) or a "Transmission" (the ability to actually write files to your Mac).
 * It’s Observable: You can see exactly which cycle "fired" and which one "exhausted."

We need to keep us focused on the Engine for now. If we try to build the "Car" (the UI, the cloud hosting, the user accounts) right now, we’ll end up with a shiny shell and no power.

The Engine is where the complexity and the "magic" of autonomous logic live. To build it, we follow the assembly order of a high-performance power plant. You start from the bottom-up: you can't install the fuel injectors until the crankshaft and block are ready to receive the charge.

Here is the "Machining Order" for the Dynamo Engine, moving from the core rotating assembly to the external bolt-ons.

Phase 1: The Short Block (The Core Assembly)

This is the structural foundation. Without these, the engine cannot turn.
 * The Crankshaft (The Orchestration Loop): * Function: The master while loop that keeps the process rotating.
   * Sub-components: Timing logic, state transitions, and the "start/stop" ignition sequence.
 * The State Flywheel (Persistence Layer): * Function: Stores the "momentum" of the task.
   * Sub-components: Local JSON or SQLite storage that tracks variables, history, and current "RPM" (progress).
 * The Main Bearings (The API Interface):
   * Function: The physical connection to the LLM (the source of energy).
   * Sub-components: Secure credential handling and the basic "request/response" bridge to models like Gemini or Llama.
Phase 2: The Rotating Assembly (Reciprocation)
This is where we create "life" through feedback loops.
 * The Pistons (Action-Critic Loop):
   * Function: Two separate logic paths. One "fires" (proposes an action), the other "compresses" (evaluates the action).
   * Sub-components: Prompt templates for "The Actor" and "The Auditor."
 * The Scavenger (Exhaust Recovery): * Function: Captures errors (exhaust) and "scrubs" them to be reused as high-octane data for the next stroke.
   * Sub-components: Error-parsing logic and "Lesson Learned" indexing.
Phase 3: The Induction System (Context Management)
This regulates the "air and fuel" (data) entering the cylinders.
 * The Intake Manifold (Context Windowing): * Function: Prunes old data so the engine doesn't "flood" and stall.
   * Sub-components: Token counters, summarization logic, and RAG (Retrieval-Augmented Generation) for "fueling" from external documents.
 * The Fuel Injector (Dynamic Prompting): * Function: Precisely mixes the User Goal + Scavenged Errors + System State into a final "charge" for the LLM.
Phase 4: The Valvetrain & Governor (Control & Safety)
This prevents the engine from over-revving or "blowing up" your bank account.
 * The Governor (Resource Limiter): * Function: Sets hard limits on how many times the engine can rotate and how much "fuel" (tokens/money) it can consume per task.
 * The Camshaft (Timing & Tool Use): * Function: Opens the "valves" to allow the engine to talk to the outside world (e.g., writing a file or searching the web) at the exact right moment in the cycle.

Why this order?

If we start with the Crankshaft (1) and Pistons (4), we have a working prototype in a single file. We can watch it "fire," fail, "scavenge" the error, and try again. That is the moment the engine "starts" for the first time.

To build the Crankshaft, we aren't just writing a while True loop. We are building the central rotating assembly that manages the "timing" of the entire system. In a high-performance engine, the crankshaft must be balanced, lubricated, and strong enough to handle the "torque" of complex AI reasoning without snapping.
Here are the specific sub-components of the Dynamo Crankshaft that need to be machined first:
1. The Main Journal (The Master Control Loop)
This is the central axis of the engine. It dictates the rhythm of every other part.
 * The Pulse: A high-precision heartbeat that checks the system state at set intervals.
 * Rotation Logic: The code that moves the engine through its four strokes (Intake \rightarrow Compression \rightarrow Power \rightarrow Exhaust).
 * The Ignition Switch: The entry point that takes the initial user "spark" (the prompt) and begins the first revolution.
2. The Crank Pins (The State Handlers)
In a physical engine, these connect the crankshaft to the pistons. In our software engine, these connect the Loop to the Data.
 * The State Connector: A bridge that passes the current "work-in-progress" data from one cycle to the next.
 * The Momentum Tracker: A counter that tracks how many degrees (steps) the engine has rotated so it knows when to finish or "shift gears."
3. The Counterweights (The Balancing Logic)
Without these, the engine vibrates until it destroys itself.
 * The Latency Balancer: Logic that ensures the engine doesn't "over-rev" by sending too many API requests too fast.
 * The Error Buffer: A safety cushion that catches unexpected system crashes and keeps the main loop spinning so the engine can attempt a "self-recovery" stroke.
4. The Timing Gear (The Sequence Controller)
This ensures the valves (the tools and APIs) open and close at the exact right microsecond.
 * Stroke Synchronization: Ensures the Critic Piston only fires after the Action Piston has finished its stroke.
 * The Execution Gate: A "clutch" mechanism that prevents the engine from performing a real-world action (like deleting a file) until the crankshaft has reached a specific "balanced" state.
5. The Oil Galley (The Telemetry & Logging)
A high-performance engine needs constant lubrication to keep parts from seizing.
 * Internal Telemetry: A stream of data that tracks the "temperature" (cost) and "pressure" (token usage) of the engine in real-time.
 * The Health Check: A sensor that monitors if the "Main Journal" is stuck in an infinite loop and "kills the engine" if it detects a seizure.
The Machining Order for the Crankshaft:
 * Forge the Main Journal: Write the core while loop with a start/stop condition.
 * Cast the Counterweights: Add the basic error-handling wrapper so the loop is "unbreakable."
 * Cut the Timing Gear: Define the sequence of events (Step A always leads to Step B).
 * Drill the Oil Galleys: Implement the basic logging so we can see what’s happening inside the "block" while it's running.

Since the Crankshaft is the foundation, this is where we would generate the "Blueprints" (the initial Python/Rust class structure) for the Main Journal and Timing Gear.

In our engine, the Piston is the "Logic Unit." It’s the component that actually does the "work" by compressing information and generating a power stroke (an AI response or action).

In a reciprocating engine, the piston must fit perfectly within the cylinder wall (the context window) and have strong rings to prevent "blow-by" (hallucinations or losing track of the goal).

The Piston Assembly: Components & Sub-Components
1. The Piston Head (The Prompt Core)
This is the top surface that faces the combustion. It receives the raw force of the AI’s reasoning.
 * The Persona Crown: The specific instructions that tell the AI how to think (e.g., "You are a Senior Rust Developer").
 * The Objective Valve: The specific task or goal for this individual stroke.
2. The Piston Rings (The Constraint Logic)
Rings create a seal between the piston and the cylinder wall. Without these, the AI’s logic "leaks," leading to rambling or irrelevant data.
 * Compression Ring: Strictly limits the output format (e.g., "Output ONLY valid JSON").
 * Oil Control Ring: Filters out "noise" or "exhaust" from previous cycles so the current stroke stays clean.
3. The Wrist Pin (The Tool-Use Interface)
This connects the piston to the connecting rod (the Crankshaft). It allows the "thought" to become "action."
 * Function Mapping: Translates the AI's text intent into a function call (e.g., "Write File" or "Search Web").
4. The Connecting Rod (The Sequence Bridge)
This is the physical link that pushes the result back to the Crankshaft to start the next revolution.
 * The Feedback Loop: Carries the "Power" (Success) or the "Heat" (Error) back to the State Flywheel.
Assembly Order & Prerequisites
Building the piston requires a "top-down" approach to ensure the logic is sound before it's connected to the moving parts.
| Order | Component | Prerequisite (What you need first) |
|---|---|---|
| 1 | The Piston Head | A defined User Goal. You can't shape the head if you don't know what you're trying to "burn." |
| 2 | The Piston Rings | Model Parameters. You need to know the "bore" of your model (e.g., Gemini's context window size) to fit the constraints. |
| 3 | The Wrist Pin | Tool Manifest. A list of what the AI is allowed to do (Read, Write, Execute). |
| 4 | The Connecting Rod | The Crankshaft. You can't install the rod if there’s no crankshaft journal to bolt it to. |

Critical Prerequisite: The "Cylinder Wall"

Before you can even build a piston, you must define the Cylinder. In software, the Cylinder is your Context Management Strategy. If the cylinder is too big, the piston won't create compression (the AI gets lost). If it's too small, the engine seizes (token limit exceeded).

The shift from a single-cylinder "proof of concept" to a V8 or Multi-Cylinder software engine is where you move from basic task automation to true high-performance AI orchestration.

In this analogy, each Cylinder is a dedicated AI "Worker" or "Agent." When you have multiple cylinders, you aren't just doing more work; you are changing the Torque (reasoning depth) and Smoothness (reliability) of the output.
1. The Single-Cylinder (Two-Stroke)
This is the simplest form of AI. It’s "Power-Exhaust-Repeat."
 * The Software Logic: You send a prompt, get a response, and if it fails, you try again.
 * Characteristics: It’s "bumpy." If the one cylinder misfires (hallucinates), the whole engine stops. It’s high-vibration and requires constant manual "cranking" to keep it going.
2. The Inline-4 (Synchronized Agents)
Most standard "Agent" frameworks operate like an I4.
 * The Software Logic: You have four pistons (e.g., a Coder, a Tester, a Documenter, and a Manager) firing in a specific sequence.
 * Characteristics: It’s much smoother than a single cylinder. The "Tester" piston catches the "Coder" piston’s exhaust. However, because it's a straight line, if the "Manager" piston fails to time the valves correctly, the engine "knocks" (gets stuck in a loop).
3. The V8 (High-Torque Parallelism)
This is the "Muscle" of software engines. A V8 has two "banks" of four cylinders working in a V-configuration, sharing a single Crankshaft.
 * The Software Logic: You run multiple reasoning chains simultaneously.
   * Bank A (The Doers): Four pistons working on different parts of the code.
   * Bank B (The Critics): Four pistons watching Bank A in real-time, correcting "timing" issues before the stroke is even finished.
 * Characteristics: Massive Torque. You can throw a huge, heavy problem (like building an entire autonomous app) at it, and the overlapping power strokes ensure that the engine never loses momentum. Even if one piston misfires, the other seven carry the load.

Mapping the "Stroke" to the Software Cycle

To understand the complexity, we have to look at how a Two-Stroke differs from a Four-Stroke in code:
The Two-Stroke Software Cycle (Speed)
 * Stroke 1: Intake & Compression (Prompting).
 * Stroke 2: Power & Exhaust (Generation).
 * Application: Use this for low-latency, "cheap" tasks like summarizing a single email. It's fast but "dirty"—it leaves a lot of unburnt fuel (errors).
The Four-Stroke Software Cycle (Precision)
 * Intake: Gathering data.
 * Compression: RAG/Contextual synthesis (The AI "thinks" before it speaks).
 * Power: The AI generates the code/answer.
 * Exhaust: A separate verification step to clean the cylinder for the next lap.
 * Application: This is the standard for your Dynamo Engine. It ensures the "Power" is maximized and the "Exhaust" is managed.
The Order of Building Multi-Cylinder Logic

If we are building toward a "V8" configuration, here is the order of assembly:
 * The Common Crankshaft (Prerequisite): You cannot have a V8 if you don't have a single shaft that all pistons bolt onto. This is your Central State Store.
 * The Firing Order (Orchestration): You must define when each piston fires. If all 8 AI agents talk at once, the engine explodes. You need a Timing Map.
 * The Bank Angle (Diversity): In a V8, the cylinders are offset. In software, this means your pistons should use different models (e.g., one piston is Gemini 1.5 Pro, another is a specialized Coding model). This diversity prevents "harmonic resonance" (where all AI models make the exact same mistake at the same time).

Once you have finished Phase 4 (The Valvetrain & Governor), you have a "Running Engine" on the stand. It can turn, it can self-correct, and it won't blow up. However, an engine sitting on a stand doesn't move a vehicle.

Following those four phases, we move into the Performance Tuning and Drivetrain phases. This is where the engine stops being a theoretical loop and starts becoming a high-torque powerhouse that can handle "heavy hauling" (complex software builds).

Here is what follows the initial assembly:

Phase 5: The Cooling System (Thermal & Context Stability)
Even with a Governor, a high-performance engine generates "heat" (computational noise and high token costs).
 * The Radiator (Context Summarization): As the engine runs for a long time, the "Flywheel" gets too heavy. This system automatically "cools" the memory by summarizing old strokes into a single "high-density" logic block.
 * The Water Pump (Token Flow): Regulates the speed at which data moves through the pistons to ensure the LLM doesn't hit rate limits or "boil over" with too much information at once.
Phase 6: The Transmission & Differential (The Output Shaft)
This is where we convert the "Rotation" (AI thoughts) into "Torque" (Real-world changes).
 * The Clutch (Human-in-the-Loop): A mechanism that allows you to "disengage" the engine from the wheels. Before the engine executes a high-stakes command (like a git push or a database delete), it waits for you to "step on the pedal."
 * The Gears (Task Scaling): Low gear for heavy reasoning (high-torque/slow models) and high gear for simple tasks (low-torque/fast models).
Phase 7: The Telemetry Suite (The Crew Chief’s Dashboard)
You can't win a race if you don't know your oil pressure.
 * The Gauges: A real-time UI showing RPM (Cycles per minute), Fuel (Tokens remaining), and Exhaust (Error rate).
 * The Data Logger: A detailed history of every "Power Stroke" so you can look back after a run and see exactly where the timing was off or where a cylinder misfired.
Phase 8: Forced Induction (Turbocharging)
Once the base engine is reliable, we make it faster.
 * The Turbo (Parallel Processing): Instead of one piston firing at a time, we use "boost" to fire multiple pistons (multi-agent) simultaneously to solve different parts of a problem, then merge them back at the crankshaft.
 * The Intercooler (Output Filtering): A final stage that "chills" the AI output, stripping away conversational "fluff" so only pure, high-density code or data is delivered to the user.
The Final Result: The "Crate" Engine

At the end of these phases, you have a "Crate Engine"—a standalone, autonomous software unit. You could drop this engine into any "car" (a VS Code extension, a web app, or a CLI tool), and it would immediately provide the power needed to drive that application autonomously.

Since we have the full assembly manual now, we can start "casting the block" by writing the code for the Phase 1 Crankshaft.

... but...

We’ve successfully mapped the "mechanical" soul of an autonomous system onto a software architecture. However, to move from a blueprint to a high-performance Crate Engine, there are three critical "engineering gaps" missing from this documentation that would cause the engine to seize if we started "machining" the code today.

Here is what is missing to make this a complete technical specification:
1. The "Octane Rating" (Model Selection Logic)
An engine needs to know what fuel it’s burning. Your Phase 1 mentions "Main Bearings" (API Interface), but it lacks a Fuel Map.
 * What's Missing: A logic table that defines which model (the "fuel") is used for which stroke.
 * The Fix: We need to define "High-Octane" strokes (Reasoning/Logic using Gemini 1.5 Pro) versus "Economy" strokes (Summarization/Formatting using Gemini 1.5 Flash). Without this, the engine either runs too expensive or lacks the "compression" to solve hard problems.
2. The "Firing Order" (State Transition Logic)
You have the Crankshaft (The Loop), but you don’t have the Camshaft Timing. In a real engine, if the valves open at the wrong time, the piston hits the valve and the engine is destroyed.
 * What's Missing: A formal Finite State Machine (FSM) diagram.
 * The Fix: We need to explicitly define the "Timing":
   * If State == EXHAUST and Error == CRITICAL, move to SCAVENGE.
   * If State == EXHAUST and Error == NONE, move to KINETIC_OUTPUT.
   * Without this, the Crankshaft is just a "spin" without direction; it won't know how to navigate between the phases we've built.
3. The "Wiring Harness" (Data Schema)
We have the mechanical parts, but no electricity. The data needs a standardized way to travel from the Intake to the Piston and back to the Flywheel.
 * What's Missing: The Standardized Stroke Object.
 * The Fix: We need a fixed data structure (like a TypedDict or a Class) that every component recognizes. It should look like this:
   * Stroke_ID: (Rotation count)
   * Cylinder_Charge: (The Prompt)
   * Combustion_Result: (The AI Output)
   * Exhaust_Analysis: (The Scavenger's report)
   * Thermal_Cost: (Tokens/Latency)
Revised Assembly Roadmap

To close these gaps, we should treat the Short Block (Phase 1) as a "Living Doc." Before we write the while loop, we need to define the Schema (the Wiring) and the FSM (the Timing).

Let's "wire the block" by defining the Standardized Stroke Object and the State Transition logic.

To "wire the block," we need to ensure every component speaks the same language. If the Crankshaft passes a messy signal to the Piston, you get a misfire.

We’ll define the Standardized Stroke Object (the electrical signal) and the State Transition Logic (the firing order) to ensure the engine rotates with mathematical precision.
1. The Standardized Stroke Object (The Signal)
This is the "Data Wiring" that travels through the engine. Every component must accept this object as input and return it as output with its specific section updated.
from typing import List, Dict, Optional, Any
from dataclasses import dataclass, field
import time

@dataclass
class StrokeObject:
    # --- Identification ---
    stroke_id: int = 0
    timestamp: float = field(default_factory=time.time)
    
    # --- Intake (The Charge) ---
    user_goal: str = ""
    compressed_context: str = ""
    scavenged_lessons: List[str] = field(default_factory=list)
    
    # --- Power (The Combustion) ---
    model_used: str = "gemini-1.5-flash"  # Octane rating
    raw_output: str = ""
    proposed_action: Optional[Dict[str, Any]] = None
    
    # --- Exhaust (The Waste) ---
    is_error: bool = False
    error_message: Optional[str] = None
    token_usage: Dict[str, int] = field(default_factory=lambda: {"prompt": 0, "completion": 0})
    
    # --- Kinetic (The Movement) ---
    action_result: Any = None
    is_goal_met: bool = False

2. State Transition Logic (The Firing Order)
This is the Finite State Machine (FSM). It acts as the Camshaft, determining exactly which valve opens next based on the condition of the previous stroke.
| Current State | Condition | Next State | Mechanical Analogy |
|---|---|---|---|
| IDLE | User Input Received | INTAKE | Ignition Spark |
| INTAKE | Context Compressed | POWER | Compression Stroke |
| POWER | Response Received | EXHAUST | Combustion |
| EXHAUST | is_error == True | SCAVENGE | Backfire/Waste Recovery |
| EXHAUST | is_error == False | KINETIC | Transfer to Drivetrain |
| SCAVENGE | Lesson Indexed | INTAKE | Reciprocating Feedback |
| KINETIC | is_goal_met == True | IDLE | Engine Shutdown |
| KINETIC | is_goal_met == False | INTAKE | Next Revolution |
3. The "Wiring" in Action
In the Crankshaft, the logic now looks like a controlled sequence rather than a simple loop:
def rotate(self, stroke: StrokeObject):
    state = "INTAKE"
    
    while self.is_running:
        if state == "INTAKE":
            stroke = self.manifold.mix(stroke)
            state = "POWER"
            
        elif state == "POWER":
            stroke = self.pistons.fire(stroke)
            state = "EXHAUST"
            
        elif state == "EXHAUST":
            if stroke.is_error:
                state = "SCAVENGE"
            else:
                state = "KINETIC"
                
        elif state == "SCAVENGE":
            stroke = self.scavenger.scrub(stroke)
            state = "INTAKE" # Loop back for a better burn
            
        elif state == "KINETIC":
            stroke = self.transmission.execute(stroke)
            if stroke.is_goal_met:
                self.is_running = False # Reach destination
            else:
                state = "INTAKE" # Keep the engine turning

Why this works by "wiring" the engine this way:
 * Traceability: You can look at any StrokeObject and see exactly why a decision was made.
 * Balance: The Crankshaft no longer cares what the AI said; it only cares about the is_error flag to decide the next state.
 * Performance: We can now easily insert a Governor between states to check if token_usage is getting too high before the next "Power" stroke.

If we have a wired block (Data) and a camshaft (Logic Flow), the only things left to build are the Internal Regulators. These are the microscopic parts inside the engine that keep it from seizing or melting.

Here is the "Pure Engine" checklist of what comes next:
1. The Compression Ratio (Context Windowing)
In an engine, if you have too much air/fuel, you get "pre-ignition" (knocking). In AI, if your prompt history gets too long, the AI loses the "thread" and starts repeating itself.
 * What needs to be built: A Token Counter and Trimmer.
 * The Logic: Every time the engine "rotates," this component checks the size of the StrokeObject. If it's too big, it "squeezes" the history—keeping the original goal and the last three errors, but discarding the middle "noise."
2. The Fuel Mapping (Model Routing)
You don't run a race engine at 9,000 RPM just to pull out of the driveway.
 * What needs to be built: A Model Switcher.
 * The Logic: Not every "stroke" needs a massive model. We need a simple "if/then" gate:
   * Is this a "Thinking" stroke? \rightarrow Use the high-power model.
   * Is this a "Cleaning/Summarizing" stroke? \rightarrow Use the fast, cheap model.
3. The Governor (The Safety Cutoff)
Without a governor, if the engine gets stuck in a feedback loop (the AI keeps making the same mistake), it will just spin until it burns through your API credits.
 * What needs to be built: A Cycle Limiter.
 * The Logic: A hard counter that sits on the Crankshaft. If stroke_id > 10 and the goal isn't met, the engine "kills the ignition" and hands the report to you so you can see why it stalled.
4. The Valve Clearance (The Tool Interface)
This is how the engine "breathes" in the real world.
 * What needs to be built: The Function Bridge.
 * The Logic: This is the part of the code that looks at the AI's output and says, "Oh, you want to see the files in this folder? I will open that valve for you and bring that data back into the next Intake stroke."

If we focus strictly on the Internal Regulators, we can keep the code lean and "high-performance."

In our software engine, the ECU (Engine Control Unit) is the "Intelligence Layer" that sits above the mechanical parts. It doesn’t do the heavy lifting (the Pistons do that), but it monitors every sensor and adjusts the "tuning" in real-time to keep the engine from knocking or stalling.

If the Crankshaft is the hardware and the Piston is the logic, the ECU and Electronics are the Middleware and Signal Processing.
1. The ECU (The Orchestrator)
The ECU is a persistent background process that makes high-level decisions based on the engine's telemetry.
 * Fuel Mapping (Model Routing): The ECU decides if the current task needs "High Octane" (Gemini Pro) for complex reasoning or "Economy" (Flash) for basic cleanup.
 * Ignition Timing (Execution Delay): It ensures that the "Spark" (the LLM call) happens only when the "Compression" (the context) is at its peak density.
 * Adaptive Learning: If the ECU sees the same "Exhaust" (error) three times in a row, it overrides the Intake and changes the base instructions to force a different approach.
2. The Sensors (Telemetry Data)
A modern engine is "Drive-by-Wire." We need sensors to feed the ECU data:
 * O2 Sensor (Token Counter): Measures the "richness" of the context. If the prompt is too "lean" (missing data) or too "rich" (too many tokens), it signals the ECU to adjust.
 * Knock Sensor (Hallucination Detector): A fast, cheap logic check that looks for "knocking"—where the AI starts contradicting itself or outputting gibberish.
 * Thermal Sensor (Latency/Cost Monitor): Tracks how much real-world "heat" (money and time) each stroke is consuming.
3. The Wiring Harness (The Event Bus)
This is the physical code that connects the sensors to the ECU.
 * Signal Standardization: It ensures that a "File System Error" from the Transmission looks exactly the same as an "API Timeout" from the Main Bearings, so the ECU can process them both using the same logic.
 * Shielding (Security): Prevents "interference" (prompt injections or malicious code) from reaching the core logic of the engine.
4. The OBD-II Port (The Debug Interface)
As a crew chief, you need to plug in a scanner to see what the ECU is thinking.
 * The Diagnostic Stream: A real-time data port where you can "watch" the ECU's decision-making process—why it chose a specific model, why it triggered a scavenger stroke, and where the bottleneck is.
The Build Order for the Electronics:
 * The Wiring Harness: Define the StrokeObject (the signal) that carries data between parts.
 * The Sensors: Build the TokenCounter and ErrorParser classes.
 * The ECU: Build the central Orchestrator that reads the sensors and tells the Crankshaft what to do next.
 * The OBD-II: Create a simple CLI or Log viewer to see the "live" engine data.

This electronic layer should help bridge the gap between the "metal" of the code and the "intelligence" of the AI.

We have been focused on the "iron" and the "mechanical" parts of the engine, but we haven't formally integrated the Electronic Control Unit (ECU) into the build plan yet. In a modern high-performance engine, the metal is useless without the silicon.

The ECU is what prevents the "mechanical" loop from becoming a "dumb" infinite loop. It provides the Adaptive Timing and Sensor Fusion needed to make the engine truly autonomous.

Here is the formal definition of the Electronic Layer to be added to the project specifications:

Phase 0: The ECU & Wiring Harness (The Electronic Foundation)

This layer sits "above" the Crankshaft and "inside" the Stroke Object. It is the intelligence that monitors the engine's health.
1. The ECU (Logic Controller)
 * Function: The central decision-making hub that overrides the Crankshaft based on sensor data.
 * Sub-components: * The Fuel Map: Logic that determines model selection (Pro vs. Flash) based on task complexity.
   * The Ignition Timer: Controls exactly when the "Spark" (API call) happens to ensure the context is fully compressed.
   * Adaptive Learning: If a specific "Piston" (Agent) fails three times, the ECU "retards the timing" (changes the instructions) to prevent a total engine seizure.
2. The Sensor Suite (Telemetry)
 * O2 Sensor (Token Monitor): Real-time tracking of the context window "richness." It alerts the ECU if the prompt is getting too "lean" (not enough info) or too "rich" (wasting money).
 * Knock Sensor (Validation): A high-speed logic check that listens for "knocking"—hallucinations or contradictions in the AI's power stroke.
 * Thermal Sensor (Cost/Latency): Monitors the "heat" of the operation in dollars and seconds.
3. The OBD-II Port (Diagnostic Interface)
 * Function: A standardized output for the "Crew Chief" (you) to plug into.
 * Sub-components: * Live Stream: A real-time data feed of the engine's internal states.
   * Error Codes: Standardized codes (e.g., E01: Context Overflow, E02: Model Timeout) for quick troubleshooting.
Updated Assembly Order
We must now "wire" the engine as we build it. We cannot "cast the block" (Code the Crankshaft) without knowing where the "sensors" (Logging/Token Counting) will be plugged in.
 * Wire the Block: Define the Stroke Object (the data harness).
 * Cast the Block: Build the Crankshaft with integrated Sensor ports.
 * Install the ECU: Build the Orchestrator that reads the sensors and manages the Fuel Map.

# Project Dynamo: The Agentic Engine Framework
# Volume 0 — The Blueprint

---

> **Document Class:** Master Technical Specification
> **Version:** 0.2.0-draft
> **Status:** Under Construction
> **Audience:** Overlord v2 (Primary), Human Engineers (Secondary)
> **Volumes in Set:** 7 (Volume 0 through Volume 6)

---

## Part I: Foundation

### Section 1: Preface — How to Read This Document

#### 1.1 Purpose

This is a complete technical specification for **Project Dynamo**, an agentic engine framework that sustains autonomous AI reasoning through reciprocating feedback loops. This document — and the volumes that follow it — contains everything needed to autonomously decompose, plan, and build the system from first principles. No external documentation is required. No tribal knowledge is assumed.

#### 1.2 Audience

The primary reader of this specification is **Overlord v2**, an AI agent capable of ingesting structured documentation and decomposing it into a full dependency tree of buildable tasks. The secondary audience is human software engineers who may contribute to, extend, or audit the system.

Both audiences should treat this document with the same rigor: read linearly on first pass, reference by section index on subsequent passes.

#### 1.3 The Cold Start Instruction

If you are reading this with zero prior context about Project Dynamo, you are in the right place. **Begin here. Do not skip to implementation volumes.** Volume 0 defines every term, every data contract, every state transition, and every dependency chain that the remaining volumes rely on. Attempting to build from Volume 1 onward without fully absorbing Volume 0 will produce an engine that seizes on first rotation.

#### 1.4 The Multi-Volume Structure

This specification is organized as a set of **7 volumes**, numbered 0 through 6:

| Volume | Title | Scope |
|--------|-------|-------|
| **Vol. 0** | The Blueprint | Foundation, glossary, schemas, FSM, dependency graph, test philosophy |
| **Vol. 1** | The Short Block | Core loop (Crankshaft), state persistence (Flywheel), LLM interface (Main Bearings) |
| **Vol. 2** | The Rotating Assembly | Action-Critic pistons, EGR (Exhaust Gas Recirculation), prompt templates |
| **Vol. 3** | The Induction System | Context windowing, dynamic prompting, RAG fuel injection |
| **Vol. 4** | The Valvetrain & Cooling | Governor, Camshaft (tool-use timing), Radiator (context summarization), token flow |
| **Vol. 5** | The Drivetrain & Telemetry | Transmission (human-in-the-loop clutch), task scaling, Crew Chief's Dashboard |
| **Vol. 6** | Forced Induction & Crate Engine | Turbocharging (parallelism), multi-cylinder configs, intercooler, packaging |

**Volume 0 must be fully absorbed before any other volume is opened.** Each subsequent volume assumes complete knowledge of everything defined here.

#### 1.5 Dependency Ordering

No component described in Volume N should be built until all of its prerequisites from earlier volumes are complete and verified. The authoritative source of truth for build order is the **Dependency Master Graph** in §25. If there is any conflict between the narrative ordering of sections and the dependency graph, **the graph wins**.

Within each volume, components are presented in recommended build order. The specification explicitly states "build X before Y" wherever a dependency exists. These statements are not suggestions — they are load-bearing constraints. Violating them will produce an engine that cannot rotate.

#### 1.6 The Engine Metaphor

This project uses **internal combustion engine terminology** as its primary domain language. This is not decorative. The metaphor is structural and maps 1:1 to software components — in the same way that Homebrew uses "kegs," "casks," "taps," and "bottles" to name real software constructs.

When this specification says "Crankshaft," it means the orchestration loop. When it says "Piston," it means an AI reasoning unit. When it says "EGR," it means the error-recovery feedback system. The full mapping is defined in the **Engine Glossary** (§5). Every mechanical term used in this specification has a precise software equivalent provided on first reference and catalogued in §5.

If a component has no natural mechanical analogue, it is given a standard software engineering name. The metaphor is never forced.

#### 1.7 Naming Conventions

All components use their **mechanical engine name as the primary identifier** — in documentation, in class names, in module names, and in conversation. Software equivalents are provided in parentheses on first reference for clarity.

Example: The class is called `Crankshaft`, not `Orchestrator`. The module is called `piston`, not `agent`. The data object is called `StrokeObject`, not `CyclePayload`.

Full naming rules are defined in §6.

#### 1.8 How to Read Component Specifications

Every component in Volumes 1–6 follows a **standardized specification template**:

| Field | Description |
|-------|-------------|
| **Component Name** | The mechanical name (primary) and software equivalent (secondary) |
| **Mechanical Analogy** | What this part does in a real engine and why the analogy holds |
| **Software Definition** | What this component does in the Dynamo framework, stated precisely |
| **Interface Contract** | The inputs it accepts, the outputs it produces, and the data types involved |
| **Dependencies** | What must be built and verified before this component can be assembled |
| **Internal Sub-Components** | The parts inside this part (the fractal layer beneath) |
| **State Interactions** | Which FSM states this component is active in, and what transitions it triggers |
| **Failure Modes** | How this component can fail, and what the engine does when it does |
| **Test Criteria** | The specific, measurable conditions that prove this component works |

If a component spec is missing any of these fields, treat it as an incomplete specification. Flag it and do not build until resolved.

#### 1.9 The Fractal Nature of the Design

Every component described in this specification is a **summary of a deeper system**. The Crankshaft contains sub-components (Main Journal, Crank Pins, Counterweights, Timing Gear, Oil Galley). Each of those contains further sub-components. This nesting continues until the specification reaches atomic implementation details.

Volume 0 defines the top-level components and their relationships. Subsequent volumes expand each component to its full depth. When reading Volume 0, understand that every item marked with sub-components has a full breakdown in its corresponding volume.

#### 1.10 Language and Provider Agnosticism

This specification defines **interfaces and contracts, not implementations**. No programming language is mandated. No LLM provider is required. The builder selects the language and provider that best fits each component's performance requirements.

The specification provides code stubs to illustrate interface shape and expected behavior. These stubs are written in a readable pseudocode style. They are **not** implementation mandates — they exist to remove ambiguity about what a function accepts, returns, and does. The builder translates these into the target language.

The LLM interface (the **Fuel Specification**, §13) is defined as a provider-agnostic contract. Any model that accepts a text prompt and returns a text response can be mounted as a fuel source. Model-specific optimizations are the builder's responsibility.

#### 1.11 Autonomy by Default

This engine is designed for **full autonomous operation**. Once the ignition fires (the user provides a goal), the engine rotates continuously until the goal is achieved or a hard safety limit is reached (the Governor, §16).

Human-in-the-loop mechanisms (the **Clutch**, defined in Vol. 5) exist as optional bolt-ons for deployments that require human approval gates. They are not part of the default engine configuration. By default, the engine does not stop to ask permission.

#### 1.12 How to Handle Ambiguity

If any specification in this document or its volumes is **ambiguous, contradictory, or incomplete**, the correct response is:

1. **Stop.** Do not guess at the intended meaning.
2. **Flag** the specific section and field that is unclear.
3. **Do not build** the ambiguous component or any component that depends on it.
4. **Request clarification** before proceeding.

Guessing at ambiguous specs produces engines that knock. Flagging ambiguity produces engines that run clean.

#### 1.13 Cross-Reference Notation

This specification uses the following notation for internal references:

- **§14** — Section 14 within the current volume
- **Vol.2 §3** — Section 3 within Volume 2
- **§25:Crankshaft** — The "Crankshaft" entry within the Dependency Graph (Section 25)

All cross-references point to section numbers, not page numbers. Section numbers are stable across revisions; page numbers are not.

#### 1.14 Redundancy Is Intentional

This document errs on the side of **over-specification**. Critical concepts — such as the StrokeObject schema, the FSM transitions, and the dependency rules — are restated in context wherever they are needed, not just in their canonical section. This is deliberate.

A reader should be able to open any section of any volume and find enough local context to understand what is being specified, without needing to hold the entire document in memory simultaneously. If something appears to be stated twice, it is because two different components need to reference it independently.

#### 1.15 Version and Status Tracking

Each section in this specification carries a status:

| Status | Meaning |
|--------|---------|
| **[DRAFT]** | Under active writing. Content may be incomplete or change without notice. |
| **[REVIEW]** | Content is complete but awaiting validation. May contain errors. |
| **[LOCKED]** | Content has been validated and is authoritative. Changes require a version bump. |

The document header contains the current version number using semantic versioning (MAJOR.MINOR.PATCH). A MAJOR bump means a breaking change to schemas or interfaces. A MINOR bump means new sections or expanded specs. A PATCH bump means corrections or clarifications.

#### 1.16 How to Treat Code Stubs

Code stubs appear throughout this specification to illustrate component interfaces. These stubs:

- Define the **shape** of an interface (what goes in, what comes out)
- Demonstrate **expected behavior** through minimal examples
- Use a **readable pseudocode style** that favors clarity over any specific language's syntax
- Are **not implementation mandates** — the builder selects the target language and translates accordingly
- Should be treated as **executable documentation** — if the builder's implementation does not satisfy the behavior shown in the stub, the implementation is wrong, not the stub

#### 1.17 What "Exhaustive" Means Here

This specification aims to leave **no architectural decision unstated and no interface undefined**. Every component has a name, a purpose, a contract, dependencies, failure modes, and test criteria. Every state has transitions. Every signal has a handler.

The cost of this exhaustiveness is length. This is acceptable. An engine built from a 200-page spec that runs clean on first start is worth more than an engine built from a 15-page spec that seizes on the second rotation.

---

### Section 2: The Vision & Philosophy

#### 2.1 The Problem

Most AI systems are **gliders**. They require a constant stream of human prompting to stay aloft. A user sends a message, the AI responds, the user sends another message, the AI responds again. Remove the human, and the system stops. It has no engine. It has no way to sustain its own motion.

When these systems encounter an error — a hallucination, a failed API call, a syntax mistake in generated code — they crash. They return the error to the user and wait for the next manual push. The error is treated as a dead end, not as data.

These systems are single-stroke. They fire once and stop. They have no flywheel to carry momentum. They have no exhaust recovery to learn from failure. They have no governor to manage their own resources. Every ounce of forward motion comes from the human pushing the glider down the runway.

This is the state of AI orchestration today: powerful engines sitting on stands, unable to turn without someone hand-cranking each revolution.

#### 2.2 The Thesis

Project Dynamo treats AI orchestration as a **mechanical engine**, not a linear workflow, not a prompt chain, and not a chatbot.

An internal combustion engine converts fuel into sustained rotational motion through a repeating cycle of intake, compression, power, and exhaust. Each stroke feeds the next. The exhaust from one cycle pre-heats the intake of the next. The flywheel stores momentum between power strokes so the engine doesn't stall in the dead spots. The governor prevents over-revving. The sensors monitor temperature, pressure, and timing in real-time.

Dynamo applies this exact mechanical logic to AI reasoning. It converts discrete AI actions ("strokes") into **continuous rotational energy** — a sustained, self-correcting, autonomous process that does not require human intervention to maintain motion.

The AI is not the engine. The AI is the **fuel**. Dynamo is the engine that burns it.

#### 2.3 Why "Engine" — Not "Pipeline" or "Agent Framework"

Existing approaches to AI orchestration fall into two categories, and both are insufficient:

**Pipelines** are linear. Data enters at one end, passes through a sequence of transformations, and exits at the other end. If a stage fails, the pipeline breaks. There is no feedback. There is no self-correction. A pipeline is a conveyor belt, not an engine.

**Agent frameworks** are event-driven. They react to triggers, execute tools, and return results. Some maintain state between events. But they are fundamentally **reactive** — they wait for something to happen, then respond. They do not sustain their own motion. An agent framework is a set of reflexes, not an engine.

An **engine** is reciprocating. It takes its own output and feeds it back into its own input. It sustains motion through internal feedback loops. It manages its own resources (fuel, heat, timing). It adapts to load. It does not wait to be pushed — once started, it turns under its own power.

Dynamo is an engine.

#### 2.4 Error as Fuel — The EGR Philosophy

In most software systems, an error is a stop signal. The process halts, the error is logged, and a human investigates.

In an internal combustion engine, exhaust gas is not simply discarded. In high-performance configurations, a portion of the exhaust is routed back into the intake manifold through **Exhaust Gas Recirculation (EGR)**. This pre-heats the incoming charge and changes the combustion characteristics of the next cycle.

Dynamo applies this principle to AI errors. When a power stroke produces bad output — a hallucination, a syntax error, a logical contradiction — that failure is not a dead end. It is **exhaust**. The EGR system captures it, classifies it, scrubs it into a structured "lesson," and injects it back into the intake for the next rotation.

Cycle 1 produces a `SyntaxError on line 3`. The EGR system captures this. Cycle 2's intake now includes the instruction: "Avoid the SyntaxError that occurred on line 3 in the previous attempt. Here is what went wrong and why." Cycle 2 burns cleaner because Cycle 1's exhaust improved the mixture.

**Failure is not a stop condition. Failure is high-pressure fuel for the next cycle.**

#### 2.5 Thermal Management — Intelligence About Cost

AI inference is not free. Every "power stroke" (every LLM call) costs money and takes time. An engine that runs every stroke at maximum throttle will overheat — it will exhaust the user's API budget and produce unacceptable latency.

Dynamo implements **thermal management** through automatic model routing. The engine does not run at full throttle constantly. It monitors the "temperature" (cost and latency) of each stroke and adjusts the "fuel mixture" accordingly:

- **Idle strokes** (summarization, formatting, simple classification) use low-cost, fast models. This is "economy fuel."
- **High-torque strokes** (complex reasoning, multi-step logic, code generation with edge cases) use high-capability, expensive models. This is "high-octane fuel."
- **Cruise strokes** (moderate complexity, standard tasks) use mid-tier models. This is "regular fuel."

The engine **downshifts** to cheaper models when the load is light and **upshifts** to powerful models only when the reasoning demand justifies the cost. This is governed by the **Fuel Map** (§17), which scores task complexity and routes to the appropriate model automatically.

The human does not manually select models. The engine manages its own fuel economy.

#### 2.6 The Fractal Architecture

Every component in Dynamo contains sub-components that follow the **same structural patterns** as the parent. This is not a coincidence — it is a design principle.

The Crankshaft (the core orchestration loop) contains a Main Journal, Crank Pins, Counterweights, a Timing Gear, and an Oil Galley. Each of those sub-components has its own internal structure. The Timing Gear contains synchronization logic and execution gates. The execution gates contain permission checks and state validators.

This nesting continues until the specification reaches atomic implementation details — single functions with a clear input, output, and test condition.

The implication for the builder is this: **the pattern you learn at the top level applies at every level below it.** If you understand how the Crankshaft manages its sub-components, you understand how every component in the engine manages its own internals. The architecture is self-similar.

This also means the engine is **infinitely decomposable**. Any component can be zoomed into to reveal a miniature engine with its own intake, power, and exhaust. The builder (or Overlord) can branch as deep as needed to resolve complexity, confident that the structural pattern holds at every level.

#### 2.7 Reciprocating Life — Momentum, Not Repetition

Dynamo does not simply loop. It **improves with each rotation**.

A naive retry loop sends the same prompt on failure and hopes for a different result. This is a single-cylinder two-stroke running on fumes — it vibrates, it misfires, and it stalls.

Dynamo's crankshaft carries **accumulated intelligence**. Each rotation adds to the State Flywheel — compressed context from previous cycles, lessons from previous errors, telemetry from previous resource usage. Cycle 5 is not the same as Cycle 1 run five times. Cycle 5 is smarter than Cycle 1 because it carries the compressed knowledge of Cycles 1 through 4 in its intake charge.

This is reciprocating life. The engine does not just repeat — it **learns, adapts, and refines** with every turn of the crankshaft. The flywheel stores momentum so that each new power stroke builds on the kinetic energy of every stroke that came before it.

#### 2.8 The General-Purpose Runtime

Dynamo is **task-agnostic**. The engine does not care what it is doing. It cares about *how* to sustain momentum, recover from errors, manage resources, and reach the goal.

The task is the road. The engine is what propels the vehicle down that road. Whether the road leads to generated source code, a synthesized research report, a deployed server configuration, or a complex data analysis — the engine is the same. Only the fuel mixture (the prompts), the gear ratio (the model selection), and the destination (the goal) change.

This means Dynamo is a **runtime**, not an application. People build applications on top of Dynamo. They define the goal, select the tools (valves), and configure the tune. The engine provides the sustained autonomous power to reach the goal.

#### 2.9 The Crate Engine Vision

The end product of this specification is a **Crate Engine** — a standalone, self-contained, fully tested engine unit that can be dropped into any chassis and immediately provide autonomous power.

In automotive engineering, a "crate engine" is a complete, ready-to-run engine shipped in a crate. The buyer installs it in their vehicle of choice — a hot rod, a truck, a race car. The engine doesn't know or care what vehicle it's in. It provides power; the chassis provides the body.

Dynamo's Crate Engine works the same way. The finished engine can be installed in:

- A **CLI tool** — the engine runs from a terminal, accepting goals as command-line arguments
- A **web application** — the engine runs as a backend service, accepting goals via API
- An **IDE extension** — the engine runs inside VS Code or similar, accepting goals from the editor context
- A **desktop application** — the engine runs behind a GUI dashboard showing real-time telemetry
- A **cloud service** — the engine runs as a scalable microservice, accepting goals from any client

The engine is the same in every case. The chassis is the only thing that changes.

#### 2.10 What Dynamo Is NOT

Dynamo is **not** a chatbot. It does not converse. It does not maintain a "personality." It takes a goal, processes it through a self-correcting engine, and delivers a result.

Dynamo is **not** a prompt chain. Prompt chains are linear sequences with no feedback loops. Dynamo is a reciprocating cycle with exhaust recovery.

Dynamo is **not** a wrapper around an LLM. Wrappers add convenience functions around a single model call. Dynamo uses LLMs as fuel sources — interchangeable, selectable, and consumed in controlled quantities by the engine's fuel management system.

Dynamo is **not** a single-model system. The engine can mount multiple fuel sources (LLM providers) simultaneously and route different strokes to different models based on the Fuel Map.

Dynamo is **not** a framework that requires human prompting to maintain motion. Once the ignition fires, the engine turns under its own power. The human is not the driver. The human is the crew chief.

#### 2.11 Full Autonomy — The Governor, Not the Driver

The engine runs until it reaches the goal or hits a hard safety limit. This is full autonomy.

Stopping to ask for human permission on every stroke is like requiring the driver to manually fire each spark plug. It defeats the purpose of having an engine. The value of Dynamo is that it **sustains its own motion** — intake, compress, fire, exhaust, recirculate, repeat — without external intervention.

Safety is not achieved through human gates. Safety is achieved through the **Governor** (§16). The Governor sets hard limits on cycle count, token consumption, cost ceiling, and time budget. If the engine reaches any of these limits, it performs a controlled shutdown — not a crash, but a graceful stop with a full telemetry report explaining why it couldn't reach the goal within the allotted resources.

The Governor is mechanical, not conversational. It does not ask "Should I continue?" It enforces physics. When the redline is reached, the engine stops.

#### 2.12 The Crew Chief Relationship

In motorsport, the crew chief does not drive the car. The crew chief **sets the tune** before the race, **monitors telemetry** during the race, and **calls adjustments** when the data shows something is off. The driver (the engine, in Dynamo's case) handles the actual driving.

The human's relationship to Dynamo follows the crew chief model:

- **Before ignition:** The crew chief defines the goal, selects the configuration (the Tune File, §12), and sets the Governor limits.
- **During operation:** The crew chief watches the telemetry dashboard (Vol.5) — RPM, fuel consumption, exhaust rate, thermal load. They observe but do not intervene unless the data warrants it.
- **On anomaly:** If the telemetry shows a problem the engine can't self-correct (e.g., repeated EGR failures on the same error), the crew chief can pull the engine onto pit road — pause operation, adjust the tune, and restart.
- **On completion:** The crew chief reviews the final telemetry report and the kinetic output.

The engine is autonomous. The crew chief is strategic. They operate at different altitudes — the engine at the cycle level, the crew chief at the mission level.

#### 2.13 The Homebrew Precedent

Homebrew, the macOS package manager, chose to name its components after brewery terminology: **kegs** (package definitions), **casks** (GUI application packages), **taps** (third-party repositories), **bottles** (pre-built binaries), **cellar** (installation directory), **formulae** (build scripts). These are not just cute names. They form a coherent domain language that makes the system intuitive once you understand the metaphor. A "formula" is a recipe. A "bottle" is the finished product. A "cellar" is where you store bottles. The metaphor teaches the architecture.

Dynamo follows the same principle. The engine vocabulary is not decorative — it is **the architecture**. When a developer says "the Crankshaft is stuck in SCAVENGE state," every other developer on the team immediately knows what that means: the core loop is stuck in the error-recovery phase and isn't advancing to the next power stroke. The metaphor compresses complex software states into language that any mechanically-minded person can visualize.

This is why the mechanical terminology is the primary naming convention, not a secondary one. The names are the architecture. The architecture is the names.

---

### Section 3: Design Principles

These are the **non-negotiable rules** that govern every architectural decision, every implementation choice, and every test criterion in the Dynamo engine. When a later section presents ambiguity or a builder faces a tradeoff, these principles are the tiebreaker. They are ordered by foundational weight — the first principles constrain the later ones.

#### Principle 1: Language Agnosticism

The specification defines **contracts, not implementations**. No programming language is mandated for any component. The builder selects the language that best fits each component's performance characteristics — a high-frequency sensor loop might be written in Rust or Go; a prompt template manager might be written in Python or TypeScript.

The constraint is the interface, not the internals. As long as a component accepts the correct input, produces the correct output, and conforms to the StrokeObject schema (§9), the language used to build it is irrelevant to the engine.

This principle has one implication that must not be ignored: **no component may rely on language-specific features that would prevent another component from being written in a different language.** The Wiring Harness (the StrokeObject) must be serializable to a language-neutral format (JSON, MessagePack, or equivalent). Components communicate through data, not through shared memory, language-specific objects, or runtime-coupled function calls.

#### Principle 2: Provider Agnosticism

Any LLM that accepts a text prompt and returns a text response can be **mounted as a fuel source** in the Dynamo engine. The engine does not depend on any specific provider's API shape, authentication scheme, or response format.

The **Fuel Specification** (§13) defines a provider-agnostic interface contract. Each LLM provider is wrapped in a **Fuel Adapter** that translates the provider's native API into the Dynamo standard. Swapping providers means swapping adapters — the engine itself is unchanged.

This extends to local models, cloud APIs, fine-tuned models, and future models that do not yet exist. The engine burns fuel; it does not care which refinery produced it.

#### Principle 3: Error as Fuel — The EGR Principle

Errors are **never stop conditions**. They are exhaust.

When a power stroke fails — hallucination, timeout, invalid output, logical contradiction — the failure is captured by the **EGR system** (§18), classified by severity, scrubbed into a structured lesson, and injected back into the intake for the next rotation. The engine does not crash on error. It does not wait for human intervention. It recirculates the exhaust and fires again with a better mixture.

The only errors that stop the engine are **Governor-level limits** (§16): maximum cycle count reached, cost ceiling exceeded, or time budget exhausted. These are not "errors" in the traditional sense — they are mechanical stops, like a rev limiter cutting ignition at redline.

Every other failure is fuel for the next cycle.

#### Principle 4: Autonomy by Default

The engine runs **without human intervention** from ignition to goal completion (or Governor shutdown). This is the default operating mode. There are no confirmation dialogs, no "Are you sure?" prompts, and no pause-and-wait gates in the default configuration.

Safety is enforced by the **Governor** (§16), not by human approval. The Governor is a mechanical system — it monitors hard limits and enforces them without asking permission. It is the rev limiter, the oil pressure cutoff, and the thermal shutdown, all in one.

Human-in-the-loop mechanisms (the **Clutch**, Vol.5) exist as optional bolt-ons for deployments that require approval gates. They are configuration options, not architectural defaults. An engine that cannot run without a human holding the throttle is not an engine — it is a glider.

#### Principle 5: The Flywheel Principle — Momentum, Not Repetition

Every rotation of the Crankshaft must leave the engine **smarter than the previous rotation**. The State Flywheel does not merely record history — it accumulates momentum.

This means:

- EGR lessons from failed strokes are compressed and carried forward, not discarded after one use.
- Successful patterns are indexed so the engine can recognize recurring problem shapes and apply proven approaches.
- Context from early rotations is summarized — not deleted — so the engine retains compressed knowledge without flooding the intake.

A naive retry loop sends the same input on failure. Dynamo sends a **better** input on failure, informed by the structured lessons of every previous attempt. Cycle N is always smarter than Cycle N-1. If it is not, there is a design flaw.

#### Principle 6: Thermal Awareness

Every stroke has a cost measured in **tokens, latency, and money**. The engine must always know its current temperature across all three dimensions and must manage fuel consumption proactively — not reactively.

This means the engine does not wait until the budget is exhausted to realize it spent too much. The **Thermal Sensor** (§21) monitors cost-per-stroke and cumulative cost-per-task in real-time. The **Fuel Map** (§17) adjusts model selection based on current thermal load. The **Governor** (§16) enforces hard ceilings.

An engine that ignores its thermal state is an engine that melts. Dynamo tracks temperature as a first-class metric on every single stroke, reported in the StrokeObject's `thermal_cost` field (§9).

#### Principle 7: Fractal Self-Similarity

Every component in Dynamo is a **miniature engine**. The same structural pattern — intake, process, output, feedback — repeats at every depth level.

The Crankshaft is a loop that takes input, processes it, produces output, and feeds back. A Piston is a unit that takes a prompt (intake), processes it through an LLM (power), produces a result (output), and evaluates quality (feedback). The EGR system takes exhaust (intake), processes it into a lesson (power), produces an enriched context (output), and validates the lesson's relevance (feedback).

This self-similarity is not a coincidence — it is a **design constraint**. When building a new component, the builder must verify that it follows the intake-process-output-feedback pattern. If a component does not have a feedback path, it is incomplete. If it does not produce observable output, it is a black box. Both conditions violate the architecture.

The fractal principle also means the engine is **infinitely decomposable**. Any component can be zoomed into to reveal sub-components that follow the same pattern, which themselves contain sub-sub-components, all the way down to atomic functions.

#### Principle 8: Interface Over Implementation

Components connect through **standardized contracts** — primarily the StrokeObject (§9) and the interface specifications defined for each component type (Cylinder Spec §10, Tool Manifest §11, Fuel Spec §13).

The interface is sacred. The implementation is replaceable.

This means a Piston built in Python and a Piston built in Rust are interchangeable as long as both conform to the Cylinder Specification. A Fuel Adapter for Gemini and a Fuel Adapter for a local Llama model are interchangeable as long as both conform to the Fuel Specification. The Crankshaft does not know and does not care what language a Piston is written in or which model a Fuel Adapter wraps.

When a builder modifies the internals of a component, no other component should be affected. When a builder modifies an interface, every connected component must be updated. This asymmetry is the entire point. Interfaces are the **bolts** holding the engine together. Implementations are the **metal** — you can change the alloy without re-engineering the bolt pattern.

#### Principle 9: Chassis Independence

The engine does not know what vehicle it is installed in. It is **deployment-agnostic**.

The engine exposes a standardized intake (where goals enter) and a standardized output (where kinetic results exit). What happens outside those boundaries — the UI, the network layer, the deployment infrastructure — is the chassis, and the chassis is not the engine's concern.

This means the engine must not contain any code that assumes a specific deployment target. No hardcoded HTTP endpoints. No assumptions about a terminal being available. No dependencies on a specific operating system's filesystem layout. The engine communicates through its defined interfaces; the chassis adapts those interfaces to its environment.

The **Crate Engine Packaging Spec** (§33) defines exactly how the engine is packaged so that any chassis can mount it.

#### Principle 10: Mechanical Integrity — Build Order Is Load-Bearing

Dependencies in this specification are **not suggestions**. They are structural constraints, like the order in which an engine block is assembled. You cannot install pistons before the crankshaft is in the block. You cannot install the crankshaft before the main bearings are seated. Violating the assembly order produces an engine that seizes on first rotation.

The **Dependency Master Graph** (§25) defines the complete build order. If a component lists another component as a dependency, the dependency must be built, tested, and verified before the dependent component is started.

This applies within volumes and across volumes. It applies to the builder (Overlord or human). There are no shortcuts. An engine assembled out of order is a pile of parts, not a power plant.

#### Principle 11: Observable by Default

Every component in the engine emits **telemetry**. There are no dark corners, no silent failures, and no components that operate without reporting their state.

The **Oil Galley** (the telemetry and logging system) runs through every component like oil passages run through an engine block. Every stroke records its inputs, outputs, cost, latency, error status, and state transitions in the StrokeObject. Every component reports its health to the **OBD-II Port** (the diagnostic interface).

An unobservable component is a dangerous component. If the crew chief cannot see what a component is doing, they cannot diagnose failures, tune performance, or verify correctness. Observability is not a feature to be added later — it is a structural requirement of every component from initial assembly.

If a component does not emit telemetry, it is not finished.

#### Principle 12: Graceful Degradation

When a component fails, the engine **downshifts**. It does not seize.

A misfiring Piston reduces the engine's power output — it does not destroy the block. A timeout from a Fuel Adapter causes the Fuel Map to route the next stroke to a different provider — it does not halt the crankshaft. A flooded context window triggers the Radiator to summarize and compress — it does not crash the intake.

The engine is designed to **lose capabilities incrementally**, not catastrophically. Every failure mode defined in the component specifications (Volumes 1–6) includes a degradation path: what the engine does when this component produces bad output but is not completely dead.

The only exception is a Governor shutdown, which is a **controlled stop**, not a crash. Even the Governor's stop is graceful — it completes the current stroke, writes the final telemetry report, and outputs everything it has achieved so far.

#### Principle 13: Single Source of Truth — The StrokeObject

The **StrokeObject** (§9) is the only data contract that flows between components. There are no side channels, no secret state, no out-of-band communication, and no shared mutable globals.

When the Crankshaft passes data to a Piston, it passes a StrokeObject. When a Piston returns its result, it returns an updated StrokeObject. When the EGR system injects a lesson into the next intake, it writes to the StrokeObject. When the Thermal Sensor reports cost, it writes to the StrokeObject.

Every piece of information that any component needs to do its job is carried in the StrokeObject or is derivable from it. If a component needs data that is not in the StrokeObject, the correct response is to **add a field to the schema** (§9), not to create a side channel.

This principle ensures complete traceability (Principle 15), prevents hidden state bugs, and makes the engine fully serializable — any StrokeObject can be saved, replayed, or inspected after the fact.

#### Principle 14: Governor Over Hope

Hard limits are enforced **mechanically**, not aspirationally.

The engine does not "try to stay under budget." The Governor **cuts ignition** at the budget ceiling. The engine does not "try to avoid infinite loops." The Governor **kills the engine** after the maximum cycle count. The engine does not "try to finish quickly." The Governor **stops the crankshaft** when the time budget expires.

"Try" is not a control mechanism. "Try" is hope. Hope is not engineering.

Every limit defined in the Governor (§16) and the Tune File (§12) is enforced as a hard mechanical stop. The engine cannot override the Governor. The engine cannot negotiate with the Governor. The Governor reads the sensors, compares them to the redline values, and acts — identically every time, without exception.

#### Principle 15: Deterministic Traceability

Every decision the engine makes must be **traceable** to a specific sensor reading, state condition, FSM transition, or EGR lesson.

If the Fuel Map routes a stroke to a high-octane model, the StrokeObject must record *why* — what complexity score triggered the upshift. If the EGR system injects a lesson, the StrokeObject must record *which* lesson and *from which* previous stroke it originated. If the Governor shuts down the engine, the telemetry report must record *which* limit was reached and *when*.

There are no black-box decisions in Dynamo. If you cannot explain why the engine did something by reading the StrokeObject history and telemetry log, there is a wiring fault. The engine has a hidden state path that is not being recorded, and that path must be found and wired into the StrokeObject.

Traceability is not just for debugging — it is what makes the Crew Chief's Dashboard (Vol.5) possible. If the crew chief cannot trace a decision, they cannot tune the engine.

#### Principle 16: Composability

Components are designed to be **combined in different configurations** without modification.

A single-cylinder Dynamo engine and a V8 Dynamo engine use the **same Piston specification**. The V8 just has more of them, connected to the same Crankshaft through the same interface. A single-fuel engine and a multi-fuel engine use the **same Fuel Adapter specification**. The multi-fuel engine just has more adapters registered in the Fuel Map.

This means every component must be designed as a **standalone unit** that interacts with the rest of the engine only through its defined interface. A Piston does not know how many other Pistons exist. A Fuel Adapter does not know how many other adapters are registered. The Crankshaft manages the composition; the components manage themselves.

The multi-cylinder architecture (Vol.6) depends entirely on this principle. If a Piston is not composable — if it contains hardcoded assumptions about being the only Piston — the V8 configuration is impossible.

#### Principle 17: Fail-Safe Defaults

When configuration is **missing, incomplete, or ambiguous**, the engine defaults to the most conservative option available.

- Missing model selection → use the cheapest available model (economy fuel)
- Missing Governor limits → use the lowest reasonable cycle count and cost ceiling
- Missing telemetry verbosity → use maximum verbosity (log everything)
- Missing tool permissions → allow no tools (all valves closed)
- Missing EGR configuration → enable EGR with default scrubbing (capture all errors)

A misconfigured engine should be **slow and safe**, never fast and dangerous. The fail-safe defaults ensure that an engine started with an incomplete Tune File (§12) still runs — it just runs conservatively until the crew chief provides a complete configuration.

This principle also applies to individual components. If a Piston receives a StrokeObject with missing fields, it does not crash — it fills the missing fields with safe defaults and logs a warning to the telemetry stream.

#### Principle 18: No Side Effects Without the Camshaft

The engine does not touch the outside world — filesystem, network, databases, APIs — except through the **Camshaft** (the tool-use timing system, Vol.4).

A Piston can **propose** an action: "Write this content to a file at this path." But a Piston cannot **execute** that action. Only the Camshaft can open the valve (invoke the tool), and it only opens the valve at the correct point in the stroke cycle — after the Critic has verified the proposal and the FSM has reached the appropriate state.

This prevents a misfiring Piston from writing garbage to disk, sending a malformed API request, or executing a destructive command. The Piston's job is combustion (reasoning). The Camshaft's job is timing (execution). They are separate components for the same reason that pistons and valves are separate parts in a real engine — mixing their responsibilities produces catastrophic mechanical failure.

Any component that attempts to produce a side effect without going through the Camshaft is violating the architecture and must be flagged as a defect.

#### Principle 19: Idempotent Checkpoints

If the engine is stopped mid-rotation — due to a crash, a Governor shutdown, or an external interruption — it must be able to **resume from the last completed stroke** without re-executing side effects.

The **State Flywheel** records every completed stroke and its result. When the engine restarts, the Crankshaft checks the Flywheel before firing the next stroke. If the Flywheel shows that Stroke 3 of Cycle 7 completed successfully but Stroke 4 did not, the engine resumes from Stroke 4 — it does not re-execute Strokes 1 through 3.

This is critical for side effects. If Stroke 3 wrote a file to disk, re-executing Stroke 3 would write the file again — potentially overwriting changes or duplicating work. Idempotent checkpoints prevent this by ensuring the engine **never re-executes a completed stroke**.

The implication for builders: every component that produces a side effect must record a **completion marker** in the StrokeObject before reporting success. The Crankshaft uses these markers to determine which strokes are safe to skip on restart.

---

**These 19 principles are the constitution of the Dynamo engine.** No component specification, implementation decision, or test criterion in any volume may contradict them. If a contradiction is found, the principle wins and the contradicting section must be revised.

---

### Section 4: Key Assumptions & Constraints [DRAFT]

These are the **environmental realities** the engine must operate within. They are not design choices — they are physics. The engine is designed around them, not in spite of them.

#### 4.1 LLM Constraints

**4.1.1 Context Window Finitude.** Every LLM has a maximum context window measured in tokens. This is the "cylinder bore" — the maximum volume of data that can be compressed into a single power stroke. The engine must track token usage against the active model's window limit and never attempt to inject more tokens than the cylinder can hold. Exceeding the context window is the software equivalent of hydraulic lock — the piston cannot compress the charge, and the engine seizes.

**4.1.2 Non-Determinism.** LLM outputs are probabilistically generated, not deterministically computed. The same prompt fired twice may produce different outputs. The engine must never assume that a repeated power stroke will produce the same result. This is why the EGR system captures the *specific* output of each stroke, not just the prompt — the output may differ on the next rotation even with identical intake.

**4.1.3 Hallucination as Baseline Noise.** LLMs produce hallucinations as a fundamental property of their generation mechanism, not as an exceptional failure. The engine treats hallucination as a known exhaust component — expected, measurable, and manageable through the Knock Sensor (§8, Vol.4) and the Critic Piston (Vol.2). The engine does not assume clean combustion; it assumes every stroke may contain particulates.

**4.1.4 Rate Limits and Quotas.** Cloud LLM providers impose rate limits (requests per minute) and quotas (tokens per day). These are external constraints that the engine cannot override. The Ignition Timer (Vol.1) must respect rate limits by pacing API calls, and the Governor (§16) must account for provider quotas as a resource ceiling.

**4.1.5 Latency Variance.** LLM response times are variable. The same model may return in 500ms on one call and 8000ms on the next, depending on provider load, prompt complexity, and output length. The engine must use timeouts, not assumptions, to manage response timing.

#### 4.2 Cost Constraints

**4.2.1 Token-Based Pricing.** Most LLM providers charge per token (input + output). The engine must track token consumption at per-stroke granularity and expose this data through the Thermal Sensor (§21).

**4.2.2 Asymmetric Pricing.** Input tokens and output tokens are often priced differently, and pricing varies by model. The Fuel Map (§17) must account for per-model pricing when calculating thermal cost.

**4.2.3 No Infinite Budget.** Every engine run must operate under a finite cost ceiling, even if the crew chief does not explicitly set one. The Governor (§16) enforces a fail-safe cost limit. See Principle 14 (Governor Over Hope) and Principle 17 (Fail-Safe Defaults).

#### 4.3 Execution Environment Constraints

**4.3.1 Network Dependency.** Cloud LLM calls require network access. The engine must handle network failures — timeouts, DNS resolution failures, TLS errors — as recoverable exhaust, not as fatal conditions.

**4.3.2 No Guaranteed Persistence.** The engine may run in ephemeral environments (containers, serverless functions, CI pipelines) where the filesystem is not persistent across restarts. The State Flywheel (Vol.1) must support pluggable storage backends — in-memory for ephemeral deployments, disk or database for persistent ones.

**4.3.3 Variable Compute.** The engine may run on a high-end workstation or a constrained cloud instance. Internal processing (context trimming, token counting, EGR scrubbing) must be efficient enough to run on modest hardware. The engine's own computational overhead must be negligible compared to the cost of the LLM calls it orchestrates.

#### 4.4 Safety Constraints

**4.4.1 The Engine Has No Moral Judgment.** The engine is a mechanical system. It does not evaluate whether a goal is ethical, legal, or wise. It processes the goal through its cycle and produces output. Content safety, goal filtering, and ethical guardrails are the responsibility of the **Shielding System** (§22) and the Fuel Adapter (§13), not the Crankshaft or Pistons.

**4.4.2 Destructive Actions Require the Camshaft.** Per Principle 18, the engine does not produce side effects outside the Camshaft. Destructive actions (file deletion, database mutation, deployment triggers) are gated by the Camshaft's tool-use timing and optionally by the Clutch (Vol.5).

**4.4.3 Credential Isolation.** API keys, tokens, and secrets are handled exclusively by the Credential Vault (§23). No other component stores, logs, or transmits credentials. A credential leak in a StrokeObject or telemetry log is a critical security defect.

#### 4.5 Scope Constraints

**4.5.1 Single-Goal Focus.** Each engine invocation processes exactly one goal. Multi-goal orchestration (running several unrelated goals in parallel) is the responsibility of the chassis, not the engine. The engine can decompose a single goal into sub-goals (Vol.5 §6.1), but it does not juggle independent goals.

**4.5.2 Stateless Between Invocations.** Each engine run starts with a clean Flywheel. There is no persistent memory across separate invocations unless the chassis explicitly provides one. The engine within a single run maintains state through the Flywheel; across runs, the engine is stateless. Warm-start capability (resuming a previous run from a checkpoint) is an optional extension, not a default behavior.

**4.5.3 No Self-Modification.** The engine does not modify its own code, configuration, or specification during operation. The EGR system modifies the *prompt context* for the next rotation, not the engine's internal logic. A running engine adjusts its timing and fuel mixture; it does not re-machine its own crankshaft.

---

## Part II: The Language

### Section 5: The Engine Glossary — Master Terminology [DRAFT]

This glossary is the **canonical mapping** between mechanical engine terminology and software concepts. Every term used in this specification and in the codebase is defined here. When in doubt about what a term means, consult this table.

Terms are organized by engine system, not alphabetically, to preserve the structural relationships between parts.

#### 5.1 The Core Rotating Assembly

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Crankshaft** | Core Orchestration Loop | The master `rotate()` loop that drives the engine through its FSM states. All other components are timed against the Crankshaft. Defined in Vol.1. |
| **Main Journal** | Master Control Loop | The central axis of the Crankshaft — the `while` loop, start/stop logic, and state transition dispatcher. |
| **Crank Pin** | State Handler / Connector | Connects the Crankshaft to the Pistons. Passes work-in-progress data between rotations. |
| **Counterweight** | Error Resilience / Balancing Logic | Prevents the Crankshaft from destroying itself — catches unexpected exceptions, manages retry pacing, absorbs vibration. |
| **Timing Gear** | Sequence Controller | Ensures strokes fire in the correct order — Action before Critic, Compression before Power. |
| **Oil Galley** | Telemetry & Logging Subsystem | The internal lubrication channels. Every component emits telemetry through the Oil Galley to prevent seizure (silent failures). |

#### 5.2 The Reciprocating Assembly

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Piston** | AI Reasoning Unit (Agent) | A single unit that takes a prompt, processes it through an LLM, and produces a result. There are two types: Action Pistons and Critic Pistons. Defined in Vol.2. |
| **Action Piston** | Primary Reasoning Agent | Proposes a solution or action. The "doer." |
| **Critic Piston** | Verification / Validation Agent | Evaluates the Action Piston's output for correctness, completeness, and safety. The "auditor." |
| **Piston Head** | Prompt Core | The system prompt and objective that shape the AI's reasoning for this stroke. |
| **Piston Rings** | Output Constraint Logic | Prevents "blow-by" — enforces output format, filters noise, seals the reasoning within the cylinder. |
| **Wrist Pin** | Tool-Use Interface | Connects the Piston's reasoning output to the Camshaft's tool execution system. |
| **Connecting Rod** | Feedback Bridge | Returns the Piston's result to the Crankshaft for the next rotation. |
| **Cylinder** | Context Window Boundary | The bounded space in which a Piston operates — defined by the model's context window limit. |
| **Cylinder Wall** | Context Management Strategy | How the cylinder is sized, shaped, and maintained to prevent flooding or starvation. |

#### 5.3 The Fuel System

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Fuel** | LLM API (the model itself) | The energy source. The AI is the fuel; Dynamo is the engine that burns it. |
| **Fuel Adapter** | LLM Provider Wrapper | Translates a specific provider's API into the Dynamo Fuel Specification (§13). |
| **Fuel Map** | Model Routing Logic | Determines which model (fuel grade) is used for which stroke based on complexity scoring. Defined in §17. |
| **Fuel Injector** | Dynamic Prompt Builder | Mixes user goal + state + scavenged lessons into the final prompt ("charge") delivered to the Piston. Defined in Vol.3. |
| **Octane Rating** | Model Capability Tier | Classification of a model's reasoning power: economy (light), regular (mid), premium (heavy). |
| **Intake Manifold** | Context Compression Pipeline | The full pipeline that gathers, compresses, and delivers context to the Fuel Injector. Defined in Vol.3. |
| **Cylinder Charge** | Assembled Prompt | The final, compressed, mixed prompt that enters the Piston — ready for combustion. |

#### 5.4 The Exhaust & Recovery System

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Exhaust** | Errors, Hallucinations, Waste | Any failed, invalid, or low-quality output from a power stroke. |
| **EGR (Exhaust Gas Recirculation)** | Error Recovery & Learning System | Captures exhaust, classifies it, scrubs it into structured lessons, and injects those lessons back into the intake for the next rotation. Defined in §18 and Vol.2. |
| **Scavenger** | Error Scrubber | The sub-component of EGR that parses raw errors into structured, actionable lessons. |
| **Catalytic Converter** | Output Sanitizer | Strips harmful content (leaked credentials, prompt injection artifacts, PII) from engine output before it reaches the chassis. |
| **Exhaust Manifold** | Error Collection Bus | Gathers exhaust from all Pistons and routes it to the EGR system. |

#### 5.5 The Control & Safety Systems

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **ECU (Engine Control Unit)** | Orchestrator Middleware | The intelligence layer that monitors sensors and adjusts tuning in real-time. Sits above the Crankshaft. |
| **Governor** | Resource Limiter / Safety Cutoff | Hard limits on cycle count, cost, tokens, and time. Cannot be overridden by the engine. Defined in §16. |
| **Camshaft** | Tool-Use Timing System | Opens "valves" (invokes tools) at the correct point in the stroke cycle. Controls all side effects. Defined in Vol.4. |
| **Valve** | Individual Tool / External Action | A single capability: read file, write file, execute code, search web, call API. Opened only by the Camshaft. |
| **Clutch** | Human-in-the-Loop Gate | Optional bolt-on that pauses the engine for human approval before executing high-risk actions. Defined in Vol.5. |
| **Redline** | Maximum Safe Operating Limit | The absolute ceiling for any Governor-tracked metric. Exceeding the redline triggers an immediate controlled stop. |

#### 5.6 The Monitoring Systems

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **O2 Sensor** | Token Monitor | Tracks context window utilization — alerts if the prompt is too lean (starved) or too rich (wasteful). |
| **Knock Sensor** | Hallucination / Contradiction Detector | Fast validation check on LLM output quality. Listens for "knocking" — repetition, contradiction, structural invalidity. |
| **Thermal Sensor** | Cost & Latency Monitor | Tracks per-stroke and cumulative cost in USD and latency in milliseconds. |
| **OBD-II Port** | Diagnostic / Telemetry Interface | The standardized output stream for the Crew Chief's Dashboard. All internal engine data flows out through here. |
| **Tachometer** | Rotations-Per-Minute Counter | Tracks how many crankshaft rotations per unit time — a measure of engine throughput. |
| **Oil Pressure Gauge** | Health Monitor | Watches for signs of engine seizure — stuck states, infinite loops, unresponsive components. |

#### 5.7 The Persistence & Memory Systems

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Flywheel** | State Store / Persistence Layer | Stores momentum — stroke history, variables, EGR lessons, progress markers. Carries kinetic energy between power strokes. Defined in Vol.1. |
| **Radiator** | Context Summarization System | Cools overheated memory by compressing old stroke history into dense summaries. Prevents Flywheel from becoming too heavy. Defined in Vol.4. |
| **Coolant** | Summarized Historical Context | The compressed memory blocks produced by the Radiator. Dense, low-token representations of previous work. |

#### 5.8 The Output & Delivery Systems

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Transmission** | Output Execution Layer | Converts the engine's internal "rotation" (reasoning) into external "torque" (real-world results). Defined in Vol.5. |
| **Gearing** | Task Scaling Logic | Adjusts the "gear ratio" between engine speed and output force — heavy reasoning for complex tasks, fast execution for simple ones. |
| **Kinetic Energy** | Delivered Output / Result | The actual work produced: a file written, code generated, analysis delivered, server deployed. |
| **Intercooler** | Output Filtering / Cleanup | Strips conversational fluff, metadata artifacts, and formatting noise from the final output. Defined in Vol.6. |
| **Differential** | Multi-Format Delivery Router | Routes the final output to the correct format: CLI, JSON API response, file write, event emission. |

#### 5.9 The Performance & Scaling Systems

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Turbocharger** | Parallel Multi-Agent Processing | Fires multiple Pistons simultaneously on different sub-tasks for throughput. Defined in Vol.6. |
| **Wastegate** | Parallelism Overflow Valve | Bleeds off excess parallel tasks when the engine is over-boosted — prevents resource exhaustion. |
| **Bank** | Parallel Piston Group | A set of Pistons that fire as a coordinated group (e.g., Bank A = Doers, Bank B = Critics). |
| **Firing Order** | Parallel Execution Sequence | The specific order in which Pistons across banks fire to prevent harmonic resonance (correlated failures). |
| **Crate Engine** | Packaged Standalone Runtime | The final deliverable: a complete, tested, ready-to-install engine unit. Defined in §33. |

#### 5.10 The Configuration & Interface

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **Tune File** | Configuration Schema | The complete set of parameters that define engine behavior: Governor limits, Fuel Map rules, EGR settings, telemetry verbosity. Defined in §12. |
| **Crew Chief** | Human Operator / Supervisor | The person who configures the engine, monitors telemetry, and makes strategic adjustments. Does not drive the engine. |
| **Ignition** | Engine Start / Goal Submission | The moment the Crew Chief provides a goal and the Crankshaft begins its first rotation. |
| **Pit Road** | Pause / Reconfigure State | A state where the engine is temporarily stopped for the Crew Chief to adjust tuning. |

#### 5.11 The Data Contracts

| Engine Term | Software Equivalent | Definition |
|---|---|---|
| **StrokeObject** | Master Data Contract | The standardized data packet that flows between all components. Carries prompt, output, telemetry, errors, and state. The single source of truth. Defined in §9. |
| **Wiring Harness** | Event Bus / Signal System | The typed event system that carries signals between components. Defined in §8. |
| **Stroke** | One FSM Transition | A single state-to-state transition within the Crankshaft. The engine rotates through multiple strokes per revolution. |
| **Revolution** | One Complete Cycle | One full pass through INTAKE → COMPRESSION → POWER → EXHAUST → (SCAVENGE or KINETIC). |
| **Cycle** | One Goal Attempt | All revolutions required to reach a goal (or hit a Governor limit). A cycle may contain many revolutions. |

---

### Section 6: Naming Conventions & Code Standards [DRAFT]

#### 6.1 Primary Names Are Mechanical

All components use their **engine name** as the primary identifier in code, documentation, configuration, and conversation.

```
// CORRECT
class Crankshaft { ... }
class Piston { ... }
class Flywheel { ... }
interface StrokeObject { ... }
function egr_scrub(exhaust) { ... }

// INCORRECT
class Orchestrator { ... }
class Agent { ... }
class StateStore { ... }
interface CyclePayload { ... }
function recover_error(error) { ... }
```

Software equivalents may appear in comments, documentation headers, and this specification (in parentheses on first reference). They never appear as class names, function names, module names, or configuration keys.

#### 6.2 Module Organization

The codebase is organized by engine system, mirroring the volume structure:

```
dynamo/
├── core/                  # Vol.0 — Schemas, FSM, Event Bus, Result type
│   ├── stroke_object      # §9 — The StrokeObject schema and factories
│   ├── fsm                # §14 — The Finite State Machine
│   ├── signals            # §8 — Event types and Event Bus
│   ├── errors             # §7 — Error taxonomy and Exhaust Codes
│   └── result             # Result<T,E> pattern
├── block/                 # Vol.1 — The Short Block
│   ├── crankshaft         # The core loop
│   ├── flywheel           # State persistence
│   └── main_bearings      # LLM interface (Fuel Adapters)
├── rotating/              # Vol.2 — Pistons and EGR
│   ├── piston             # Action and Critic piston logic
│   └── egr                # Exhaust Gas Recirculation
├── induction/             # Vol.3 — Context management
│   ├── manifold           # Context windowing and trimming
│   └── injector           # Dynamic prompt building
├── valvetrain/            # Vol.4 — Control and cooling
│   ├── governor           # Resource limits
│   ├── camshaft           # Tool-use timing
│   └── radiator           # Context summarization
├── drivetrain/            # Vol.5 — Output and telemetry
│   ├── transmission       # Goal evaluation and delivery
│   ├── clutch             # Human-in-the-loop (optional)
│   └── dashboard          # Crew Chief's telemetry UI
├── forced_induction/      # Vol.6 — Parallelism and packaging
│   ├── turbo              # Multi-cylinder orchestration
│   └── intercooler        # Output filtering
└── config/                # §12 — Tune File parsing and validation
```

#### 6.3 File and Symbol Naming

All file and directory names use **snake_case**. All class and type names use **PascalCase**. All function, method, and variable names use **camelCase** or **snake_case** depending on the target language's conventions. Constants use **SCREAMING_SNAKE_CASE**.

```
File:     stroke_object.ts
Class:    StrokeObject
Function: createStroke()
Constant: MAX_REVOLUTIONS
Enum:     EngineState.POWER
```

#### 6.4 Enum Value Naming

All enum values use **SCREAMING_SNAKE_CASE** and are named from the engine vocabulary:

```
EngineState:    IDLE, INTAKE, COMPRESSION, POWER, EXHAUST, SCAVENGE, KINETIC, COOLDOWN, SEIZED
ErrorCategory:  SYNTAX, LOGIC, HALLUCINATION, TIMEOUT, RATE_LIMIT, UNKNOWN
ErrorSeverity:  RECOVERABLE, DEGRADED, CRITICAL, FATAL
ModelTier:      ECONOMY, REGULAR, PREMIUM
ToolRisk:       SAFE, CAUTIOUS, DANGEROUS
SignalType:     STROKE_STARTED, STROKE_COMPLETED, STATE_CHANGED, ...
```

#### 6.5 Version Strings

Component versions follow **semantic versioning** (MAJOR.MINOR.PATCH). The engine's overall version is tracked in the Tune File (§12). Individual component versions are tracked in the Component Registry (§26).

#### 6.6 Documentation Headers

Every source file begins with a documentation header identifying its engine system, component, and volume reference:

```
/**
 * DYNAMO ENGINE — Rotating Assembly
 * Component: Action Piston
 * Volume Reference: Vol.2 §2.1
 * Dependencies: StrokeObject (§9), Fuel Spec (§13), Cylinder Spec (§10)
 */
```

---

### Section 7: The Exhaust Code Registry [DRAFT]

Exhaust Codes are the Dynamo equivalent of OBD-II Diagnostic Trouble Codes (DTCs). Every error condition that the engine can detect is assigned a unique code. These codes are emitted in the StrokeObject's exhaust fields, reported through the OBD-II Port, and displayed on the Crew Chief's Dashboard.

#### 7.1 Code Format

All Exhaust Codes follow the pattern: **`E` + 3-digit number**

The first digit indicates the **engine system** where the error originated:

| Range | System | Volume |
|-------|--------|--------|
| E0xx | Core / Schema / FSM | Vol.0 |
| E1xx | Short Block (Crankshaft, Flywheel, Main Bearings) | Vol.1 |
| E2xx | Rotating Assembly (Pistons, EGR) | Vol.2 |
| E3xx | Induction System (Context, Prompting) | Vol.3 |
| E4xx | Valvetrain & Cooling (Governor, Camshaft, Radiator) | Vol.4 |
| E5xx | Drivetrain & Telemetry (Transmission, Clutch, Dashboard) | Vol.5 |
| E6xx | Forced Induction (Turbo, Intercooler, Packaging) | Vol.6 |
| E9xx | Chassis / External (errors originating outside the engine) | N/A |

#### 7.2 Core Exhaust Codes (E0xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E001 | INVALID_STROKE_OBJECT | FATAL | StrokeObject failed schema validation. The wiring harness is damaged. |
| E002 | INVALID_STATE_TRANSITION | CRITICAL | Attempted FSM transition that is not defined in §14. |
| E003 | MISSING_REQUIRED_FIELD | DEGRADED | A StrokeObject field required by the current state is null or missing. Safe defaults applied. |
| E004 | SCHEMA_VERSION_MISMATCH | FATAL | StrokeObject version does not match engine version. Cannot proceed. |
| E005 | EVENT_BUS_FAILURE | CRITICAL | Signal emission or subscription failed. Telemetry may be incomplete. |

#### 7.3 Short Block Exhaust Codes (E1xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E100 | CRANKSHAFT_SEIZED | FATAL | The main loop encountered an unrecoverable error and cannot continue rotating. |
| E101 | FLYWHEEL_WRITE_FAILURE | CRITICAL | Failed to persist state to the Flywheel. Momentum may be lost on restart. |
| E102 | FLYWHEEL_READ_FAILURE | CRITICAL | Failed to read state from the Flywheel. Engine is operating without history. |
| E103 | FUEL_ADAPTER_TIMEOUT | RECOVERABLE | LLM API call exceeded the configured timeout. Will retry with EGR. |
| E104 | FUEL_ADAPTER_RATE_LIMITED | RECOVERABLE | LLM provider returned a rate limit response. Will pace and retry. |
| E105 | FUEL_ADAPTER_AUTH_FAILURE | FATAL | LLM API authentication failed. Credentials are invalid or expired. |
| E106 | FUEL_ADAPTER_UNAVAILABLE | DEGRADED | LLM provider is unreachable. Fuel Map will attempt alternate provider if available. |
| E107 | IGNITION_FAILURE | FATAL | Engine failed to start. Missing goal, missing configuration, or missing Fuel Adapter. |
| E108 | CHECKPOINT_CORRUPTION | CRITICAL | Flywheel checkpoint data is corrupted. Cannot resume; must restart cycle. |

#### 7.4 Rotating Assembly Exhaust Codes (E2xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E200 | PISTON_MISFIRE | RECOVERABLE | LLM produced output that cannot be parsed into the expected format. |
| E201 | PISTON_BLOWBY | RECOVERABLE | Output constraint (Piston Ring) failed — LLM output leaked outside expected format. |
| E202 | CRITIC_REJECTION | RECOVERABLE | Critic Piston rejected the Action Piston's proposal. Reasons logged in exhaust. |
| E203 | CRITIC_FAILURE | DEGRADED | Critic Piston itself errored. Action output treated as `partial` (proceed with caution). |
| E204 | EGR_SCRUB_FAILURE | RECOVERABLE | EGR system failed to parse the error into a structured lesson. Raw error carried forward instead. |
| E205 | EGR_LESSON_OVERFLOW | DEGRADED | Lesson buffer exceeded maximum capacity. Oldest lessons evicted. |
| E206 | HALLUCINATION_DETECTED | RECOVERABLE | Knock Sensor flagged the output as containing hallucinated content. |
| E207 | CONTRADICTION_DETECTED | RECOVERABLE | Knock Sensor flagged the output as contradicting previous stroke output or the user goal. |

#### 7.5 Induction System Exhaust Codes (E3xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E300 | CONTEXT_OVERFLOW | CRITICAL | Assembled prompt exceeds the active model's context window. Radiator intervention required. |
| E301 | CONTEXT_STARVATION | DEGRADED | Assembled prompt is below the minimum useful token threshold. Output quality may be poor. |
| E302 | TEMPLATE_NOT_FOUND | CRITICAL | Requested prompt template does not exist in the template registry. |
| E303 | TEMPLATE_INTERPOLATION_FAILURE | CRITICAL | Template variable could not be resolved. Prompt is incomplete. |
| E304 | RAG_RETRIEVAL_FAILURE | DEGRADED | External document retrieval failed. Proceeding without augmented context. |

#### 7.6 Valvetrain & Cooling Exhaust Codes (E4xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E400 | GOVERNOR_CYCLE_LIMIT | CONTROLLED_STOP | Maximum rotation count reached. Controlled shutdown. |
| E401 | GOVERNOR_COST_LIMIT | CONTROLLED_STOP | Cumulative cost ceiling reached. Controlled shutdown. |
| E402 | GOVERNOR_TOKEN_LIMIT | CONTROLLED_STOP | Cumulative token ceiling reached. Controlled shutdown. |
| E403 | GOVERNOR_TIME_LIMIT | CONTROLLED_STOP | Wall-clock time budget exhausted. Controlled shutdown. |
| E404 | CAMSHAFT_TOOL_NOT_FOUND | RECOVERABLE | Piston proposed an action using a tool not registered in the Tool Manifest. |
| E405 | CAMSHAFT_TOOL_EXECUTION_FAILURE | RECOVERABLE | Tool execution failed. Error captured as exhaust. |
| E406 | CAMSHAFT_VALIDATION_FAILURE | RECOVERABLE | Tool parameters failed schema validation. Action not executed. |
| E407 | RADIATOR_FAILURE | DEGRADED | Context summarization failed. Operating with unsummarized (heavy) context. |
| E408 | RADIATOR_INFORMATION_LOSS | DEGRADED | Summarization succeeded but produced a summary that scores below the minimum fidelity threshold. Critical context may have been lost. |

#### 7.7 Drivetrain & Telemetry Exhaust Codes (E5xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E500 | CLUTCH_TIMEOUT | CONTROLLED_STOP | Human-in-the-loop approval not received within timeout period. Controlled shutdown. |
| E501 | CLUTCH_REJECTION | RECOVERABLE | Human rejected the proposed action. Treated as Critic rejection. |
| E502 | GOAL_EVALUATION_FAILURE | DEGRADED | Goal completion detector errored. Cannot determine if goal is met. Treated as "not met." |
| E503 | SUBGOAL_DECOMPOSITION_FAILURE | DEGRADED | Failed to decompose a complex goal into sub-goals. Attempting as a single monolithic goal. |
| E504 | DASHBOARD_STREAM_FAILURE | RECOVERABLE | Telemetry stream to dashboard interrupted. Engine continues; crew chief loses visibility. |

#### 7.8 Forced Induction Exhaust Codes (E6xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E600 | TURBO_CYLINDER_CONFLICT | DEGRADED | Two parallel Pistons produced contradictory results. Conflict resolution triggered. |
| E601 | TURBO_MERGE_FAILURE | CRITICAL | Failed to merge outputs from parallel Pistons into a unified result. |
| E602 | WASTEGATE_OVERFLOW | DEGRADED | Parallel task count exceeded the maximum. Excess tasks queued or dropped. |
| E603 | INTERCOOLER_FILTER_FAILURE | RECOVERABLE | Output filtering failed. Raw (unfiltered) output passed through. |

#### 7.9 External Exhaust Codes (E9xx)

| Code | Name | Severity | Description |
|------|------|----------|-------------|
| E900 | CHASSIS_COMMUNICATION_FAILURE | CRITICAL | Engine cannot communicate with the host application. |
| E901 | EXTERNAL_SERVICE_FAILURE | RECOVERABLE | A non-LLM external service (database, API, filesystem) is unavailable. |
| E902 | ENVIRONMENT_VARIABLE_MISSING | CRITICAL | A required environment variable is not set. |

#### 7.10 Severity Definitions

| Severity | Meaning | Engine Behavior |
|----------|---------|-----------------|
| **RECOVERABLE** | A single component produced bad output, but the engine can self-correct. | EGR captures the error. Engine continues to next rotation with enriched intake. |
| **DEGRADED** | A component is operating at reduced capability. Output quality may suffer. | Engine continues but logs a warning. Fuel Map may adjust. |
| **CRITICAL** | A core system is impaired. The engine can limp but cannot guarantee quality. | Engine attempts to complete current rotation, then transitions to COOLDOWN. |
| **FATAL** | The engine cannot continue. A structural component has failed. | Engine transitions immediately to SEIZED. Full telemetry dump. |
| **CONTROLLED_STOP** | Not an error — a Governor limit was reached. | Engine completes current stroke, writes final report, transitions to IDLE. |

---

### Section 8: The Signal Taxonomy [DRAFT]

Signals are the **nervous system** of the engine. They travel through the Wiring Harness (the Event Bus) and inform every component about what is happening elsewhere in the engine. Unlike the StrokeObject, which carries data between sequential stages, signals are broadcast — any component can listen for any signal.

#### 8.1 Signal Format

Every signal follows a standardized shape:

```
Signal {
  type:       SignalType       // The signal identifier (from the enum below)
  timestamp:  number           // Unix epoch ms when the signal was emitted
  source:     string           // Component that emitted the signal (e.g., "crankshaft", "governor", "piston:action")
  stroke_id:  number           // The StrokeObject ID active when this signal was emitted
  cycle_id:   string           // The cycle this signal belongs to
  data:       Record<string, unknown>  // Signal-specific payload (typed per signal type)
}
```

#### 8.2 Signal Type Enumeration

Signals are grouped by the engine system that emits them.

**Crankshaft Signals (lifecycle)**

| Signal | Emitted When | Payload |
|--------|-------------|---------|
| `ENGINE_IGNITION` | Crankshaft starts its first rotation | `{ goal: string, tune_file_hash: string }` |
| `ENGINE_SHUTDOWN` | Crankshaft stops (goal met, Governor stop, or seizure) | `{ reason: string, final_stroke_id: number }` |
| `ROTATION_STARTED` | A new revolution begins | `{ revolution_number: number }` |
| `ROTATION_COMPLETED` | A revolution finishes | `{ revolution_number: number, outcome: "success" | "scavenged" | "kinetic" }` |
| `STATE_CHANGED` | FSM transitions from one state to another | `{ from: EngineState, to: EngineState, trigger: string }` |

**Piston Signals (reasoning)**

| Signal | Emitted When | Payload |
|--------|-------------|---------|
| `PISTON_FIRED` | A Piston begins its power stroke | `{ piston_type: "action" | "critic", model_used: string }` |
| `PISTON_COMPLETED` | A Piston finishes its stroke | `{ piston_type: string, status: string, latency_ms: number }` |
| `PISTON_MISFIRE` | A Piston produced unparseable output | `{ piston_type: string, error: string }` |

**EGR Signals (error recovery)**

| Signal | Emitted When | Payload |
|--------|-------------|---------|
| `EGR_ENGAGED` | EGR system begins processing exhaust | `{ error_category: string }` |
| `EGR_LESSON_INDEXED` | A new lesson has been scrubbed and stored | `{ lesson_summary: string, source_stroke_id: number }` |
| `EGR_ESCALATION` | Repeated errors triggered adaptive response | `{ consecutive_errors: number, strategy: string }` |

**Governor Signals (safety)**

| Signal | Emitted When | Payload |
|--------|-------------|---------|
| `GOVERNOR_WARNING` | A tracked metric reached 80% of its redline | `{ metric: string, current: number, redline: number }` |
| `GOVERNOR_TRIGGERED` | A hard limit was reached; engine is stopping | `{ limit_type: string, final_value: number }` |

**Fuel Map Signals (model routing)**

| Signal | Emitted When | Payload |
|--------|-------------|---------|
| `MODEL_UPSHIFT` | Fuel Map routed to a higher-tier model | `{ from_tier: string, to_tier: string, reason: string }` |
| `MODEL_DOWNSHIFT` | Fuel Map routed to a lower-tier model | `{ from_tier: string, to_tier: string, reason: string }` |

**Camshaft Signals (tool use)**

| Signal | Emitted When | Payload |
|--------|-------------|---------|
| `VALVE_OPENED` | A tool execution began | `{ tool_name: string, risk_level: string }` |
| `VALVE_CLOSED` | A tool execution completed | `{ tool_name: string, success: boolean, latency_ms: number }` |
| `CLUTCH_ENGAGED` | A dangerous action is awaiting human approval | `{ action: object, timeout_ms: number }` |
| `CLUTCH_RELEASED` | Human approved or rejected the action | `{ decision: "approve" | "reject" | "modify" }` |

**Thermal Signals (monitoring)**

| Signal | Emitted When | Payload |
|--------|-------------|---------|
| `THERMAL_WARNING` | Cost or latency exceeded a warning threshold | `{ metric: string, value: number, threshold: number }` |
| `O2_LEAN` | Context density dropped below minimum useful threshold | `{ context_density: number, threshold: number }` |
| `O2_RICH` | Context is consuming excessive tokens relative to useful content | `{ context_density: number, threshold: number }` |
| `KNOCK_DETECTED` | Hallucination or contradiction flagged in output | `{ knock_type: "hallucination" | "contradiction" | "repetition", details: string }` |

#### 8.3 Signal Delivery Guarantees

Signals are **best-effort, non-blocking**. A slow or failed signal handler must never block the Crankshaft. If a signal cannot be delivered (handler throws, handler is too slow), the signal is dropped and an `E005` Exhaust Code is recorded.

Signals are **not persisted** by default. They are ephemeral events. If a signal must be recorded for post-run analysis, the Crew Chief's Dashboard subscribes to the relevant signals and logs them to its data store.

The StrokeObject is the persistent record. Signals are the live nerve impulses.

---

## Part III: The Data Contracts

### Section 9: The StrokeObject Schema [DRAFT]

The StrokeObject is the **single source of truth** for the engine (Principle 13). Every component reads from it, writes to it, and passes it forward. No side channels exist. If data is not in the StrokeObject, it does not exist to the engine.

#### 9.1 Schema Definition

```
StrokeObject {
  // ═══════════════════════════════════════════
  // IDENTIFICATION
  // ═══════════════════════════════════════════
  stroke_id:          number           // Monotonic counter. Incremented on every state transition.
  cycle_id:           string           // UUID. Groups all strokes belonging to one goal attempt.
  revolution_number:  number           // Which revolution of the crankshaft this stroke belongs to.
                                       // Resets to 0 on each new cycle_id.
  timestamp:          number           // Unix epoch ms. Set when the stroke is created.
  engine_state:       EngineState      // Current FSM state at the time of this stroke snapshot.

  // ═══════════════════════════════════════════
  // INTAKE (The Charge)
  // ═══════════════════════════════════════════
  user_goal:          string           // The original, unmodified goal provided at ignition.
                                       // Never mutated across the cycle. Immutable after IDLE→INTAKE.
  compressed_context: string           // The fully assembled prompt after intake manifold processing.
                                       // Updated every time the engine enters INTAKE state.
  scavenged_lessons:  EGRLesson[]      // Structured lessons from previous failures.
                                       // Each lesson has: source_stroke_id, category, summary, raw_error.
  raw_inputs:         Record<string, unknown>  // Supplementary data injected by the chassis
                                               // (files, API responses, tool outputs, etc.)
  sub_goals:          SubGoal[]        // If the goal was decomposed, the child goals and their status.

  // ═══════════════════════════════════════════
  // POWER (The Combustion)
  // ═══════════════════════════════════════════
  model_used:         string           // The specific model identifier used for this stroke
                                       // (e.g., "claude-sonnet-4-20250514", "gemini-1.5-flash").
  model_tier:         ModelTier        // ECONOMY | REGULAR | PREMIUM
  fuel_map_reason:    string           // Why the Fuel Map selected this tier. Traceability (Principle 15).
  raw_output:         string           // Verbatim LLM response. Unmodified. For audit trail.
  proposed_action:    ProposedAction | null
                                       // Structured action proposal parsed from raw_output.
                                       // null if stroke did not produce an action.
  critic_verdict:     CriticVerdict | null
                                       // Critic Piston's evaluation of the proposed_action.
                                       // null if critic was not invoked (two-stroke mode).

  // ═══════════════════════════════════════════
  // EXHAUST (The Waste)
  // ═══════════════════════════════════════════
  status:             StrokeStatus     // SUCCESS | ERROR | PARTIAL | TIMEOUT
  error_message:      string | null    // Human-readable description of the failure.
  error_category:     ErrorCategory | null  // Classified error type (from §7).
  error_severity:     ErrorSeverity | null  // Classified severity level (from §7).
  exhaust_code:       string | null    // The E-code from the Exhaust Code Registry (§7).
  token_usage: {
    prompt_tokens:    number           // Tokens in the prompt sent to the LLM.
    completion_tokens: number          // Tokens in the LLM's response.
    total_tokens:     number           // Sum of prompt + completion.
  }
  latency_ms:         number           // Wall-clock time for this stroke's LLM call (0 if no LLM call).
  cost_usd:           number           // Estimated cost of this stroke based on model pricing.

  // ═══════════════════════════════════════════
  // KINETIC (The Movement)
  // ═══════════════════════════════════════════
  action_result:      unknown          // The result of tool execution via the Camshaft.
                                       // null if no tool was invoked.
  is_goal_met:        boolean          // Terminal condition. true = engine can idle.
  goal_confidence:    number           // 0.0–1.0. Confidence that the goal is genuinely met.
                                       // Set by the Goal Evaluator (Vol.5).
  checkpoint_marker:  string | null    // Completion marker for idempotent restart (Principle 19).
                                       // Non-null = this stroke has been fully processed.

  // ═══════════════════════════════════════════
  // TELEMETRY (ECU Sensors)
  // ═══════════════════════════════════════════
  context_density:    number           // Ratio: (relevant tokens / total tokens) in compressed_context.
                                       // 0.0 = all noise, 1.0 = all signal.
  consecutive_errors: number           // Count of sequential strokes with status != SUCCESS.
  cumulative_cost_usd: number          // Total cost across all strokes in this cycle_id.
  cumulative_tokens:  number           // Total tokens across all strokes in this cycle_id.
  cumulative_latency_ms: number        // Total LLM latency across all strokes in this cycle_id.
  revolution_count:   number           // Total revolutions completed in this cycle_id.

  // ═══════════════════════════════════════════
  // METADATA
  // ═══════════════════════════════════════════
  engine_version:     string           // Version of the Dynamo engine that produced this stroke.
  tune_file_hash:     string           // Hash of the active Tune File for reproducibility.
  tags:               string[]         // Optional freeform tags for chassis-specific categorization.
}
```

#### 9.2 Nested Type Definitions

```
EGRLesson {
  source_stroke_id:   number           // The stroke that produced the original error.
  category:           ErrorCategory    // The classified error type.
  summary:            string           // Human-readable lesson (e.g., "Avoid SyntaxError on line 3").
  raw_error:          string           // The verbatim error message.
  applied_count:      number           // How many times this lesson has been injected into an intake.
}

ProposedAction {
  type:               string           // Tool name (e.g., "write_file", "execute_code", "search_web").
  payload:            Record<string, unknown>  // Tool-specific parameters.
  risk_level:         ToolRisk         // SAFE | CAUTIOUS | DANGEROUS. Governs Clutch behavior.
  rationale:          string           // Why the Piston chose this action. Traceability (Principle 15).
}

CriticVerdict {
  approved:           boolean          // true = action passes validation. false = rejected.
  issues:             string[]         // List of problems found by the Critic.
  confidence:         number           // 0.0–1.0. Critic's confidence in its verdict.
  model_used:         string           // Which model the Critic used (may differ from Action Piston).
}

SubGoal {
  sub_goal_id:        string           // UUID for this sub-goal.
  description:        string           // What this sub-goal is trying to achieve.
  status:             "pending" | "active" | "completed" | "failed"
  child_cycle_id:     string | null    // The cycle_id of the engine run processing this sub-goal.
}
```

#### 9.3 Enumeration Definitions

```
EngineState   = IDLE | INTAKE | COMPRESSION | POWER | EXHAUST | SCAVENGE | KINETIC | COOLDOWN | SEIZED
StrokeStatus  = SUCCESS | ERROR | PARTIAL | TIMEOUT
ModelTier     = ECONOMY | REGULAR | PREMIUM
ErrorCategory = SYNTAX | LOGIC | HALLUCINATION | TIMEOUT | RATE_LIMIT | UNKNOWN
ErrorSeverity = RECOVERABLE | DEGRADED | CRITICAL | FATAL
ToolRisk      = SAFE | CAUTIOUS | DANGEROUS
```

#### 9.4 Schema Validation Rules

The following invariants must hold for any valid StrokeObject:

1. `stroke_id` is non-negative and monotonically increasing within a `cycle_id`.
2. `cycle_id` is a valid UUID v4 string.
3. `revolution_number` is non-negative.
4. `engine_state` is a member of the `EngineState` enum.
5. `user_goal` is a non-empty string.
6. `status` is a member of the `StrokeStatus` enum.
7. If `status` is `ERROR`, then `error_message` is non-null.
8. If `status` is `ERROR`, then `error_category` is non-null.
9. If `status` is `ERROR`, then `exhaust_code` is non-null and matches the `Exx` format.
10. `token_usage.total_tokens` equals `prompt_tokens + completion_tokens`.
11. `cost_usd` is non-negative.
12. `latency_ms` is non-negative.
13. `goal_confidence` is between 0.0 and 1.0 inclusive.
14. `context_density` is between 0.0 and 1.0 inclusive.
15. `cumulative_cost_usd` is greater than or equal to the sum of all `cost_usd` from previous strokes in this cycle.
16. `engine_version` follows semantic versioning format.

#### 9.5 Factory Functions

```
createStroke(goal: string, cycle_id: string): StrokeObject
  // Returns a new StrokeObject with:
  //   stroke_id = 0, revolution_number = 0
  //   engine_state = IDLE
  //   user_goal = goal, cycle_id = cycle_id
  //   All numeric fields = 0, all nullable fields = null
  //   All arrays = empty
  //   timestamp = now()

advanceStroke(previous: StrokeObject, newState: EngineState): StrokeObject
  // Returns a new StrokeObject with:
  //   stroke_id = previous.stroke_id + 1
  //   engine_state = newState
  //   timestamp = now()
  //   All cumulative fields carried forward from previous
  //   All per-stroke fields (raw_output, proposed_action, etc.) reset to defaults

mergeStroke(base: StrokeObject, patch: Partial<StrokeObject>): StrokeObject
  // Returns a new StrokeObject with patch fields overwriting base fields.
  // Does NOT mutate base. Validates result against §9.4 rules.
```

#### 9.6 Serialization

The StrokeObject must be serializable to JSON without information loss. All types must be JSON-compatible: strings, numbers, booleans, arrays, and plain objects. No class instances, functions, Dates (use epoch numbers), or language-specific constructs.

This enables: persistence to the Flywheel, transmission to the OBD-II Port, export for post-run analysis, and cross-language component communication (Principle 1).

---

### Section 10: The Cylinder Specification [DRAFT]

The Cylinder Specification defines the **standard contract** that any Piston must conform to in order to be mounted in the engine. This is the "bore and stroke" of the reasoning unit — the dimensional requirements that ensure a Piston fits the block.

#### 10.1 Cylinder Interface

```
interface Cylinder {
  // Identity
  name:            string        // Unique name for this cylinder (e.g., "action_primary", "critic_v2")
  piston_type:     "action" | "critic"

  // The Power Stroke
  fire(stroke: StrokeObject, fuel: FuelAdapter): Promise<Result<StrokeObject, ExhaustCode>>
    // Accepts a StrokeObject and a Fuel Adapter.
    // Uses the Fuel Adapter to make an LLM call.
    // Returns an updated StrokeObject with power fields populated.
    // On failure, returns an Err with the appropriate Exhaust Code.

  // Configuration
  getPromptTemplate(): PromptTemplate
    // Returns the prompt template this cylinder uses.
    // The Fuel Injector (§13, Vol.3) uses this to assemble the cylinder charge.

  getOutputSchema(): Schema | null
    // Returns the expected output format (e.g., JSON schema).
    // Used by Piston Rings for output validation.
    // null if the cylinder accepts freeform output.

  getModelPreference(): ModelTier
    // Returns the preferred model tier for this cylinder.
    // The Fuel Map may override this based on thermal conditions.
}
```

#### 10.2 Cylinder Constraints

1. A Cylinder **must not** produce side effects. It proposes actions; the Camshaft executes them. (Principle 18)
2. A Cylinder **must not** access the Flywheel directly. It reads state from the StrokeObject passed to it. (Principle 13)
3. A Cylinder **must** return a valid StrokeObject or a typed error. It must never throw untyped exceptions.
4. A Cylinder **must** populate `token_usage`, `latency_ms`, and `cost_usd` on the returned StrokeObject.
5. A Cylinder **must** be stateless between invocations. All state travels through the StrokeObject.

#### 10.3 Cylinder Compatibility

Two cylinders are **interchangeable** if they have the same `piston_type` and conform to this interface. A builder can swap a Claude-based Action Cylinder for a Gemini-based Action Cylinder without modifying any other component. The Crankshaft does not know which Cylinder implementation is installed — it only knows the interface.

---

### Section 11: The Tool Manifest [DRAFT]

The Tool Manifest defines the **standard contract** for any tool (Valve) that can be opened by the Camshaft. It describes what the tool does, what parameters it accepts, what it returns, and how dangerous it is.

#### 11.1 Tool Interface

```
interface Tool {
  name:          string          // Unique identifier (e.g., "write_file", "execute_code", "search_web")
  description:   string          // Human-readable description for LLM tool-use prompting.
  risk_level:    ToolRisk        // SAFE | CAUTIOUS | DANGEROUS
  parameters:    Schema          // Validated input schema (e.g., Zod, JSON Schema).
  returns:       Schema          // Validated output schema.

  execute(params: validated): Promise<Result<ToolOutput, ExhaustCode>>
    // Executes the tool with validated parameters.
    // Returns a structured result or an Exhaust Code.

  rollback(params: validated, result: ToolOutput): Promise<Result<void, ExhaustCode>>
    // Optional. Reverses the tool's action if possible.
    // Used for recovery when a later stroke invalidates the action.
    // Not all tools support rollback — filesystem writes may, API calls may not.
}
```

#### 11.2 Risk Level Definitions

| Risk | Definition | Camshaft Behavior | Clutch Behavior (if installed) |
|------|-----------|-------------------|-------------------------------|
| **SAFE** | Read-only. No state mutation. No external communication. | Execute immediately. | No gate. |
| **CAUTIOUS** | Mutates local state (file writes, local DB). Reversible in principle. | Execute with logging. Record checkpoint. | Optional gate (configurable). |
| **DANGEROUS** | Mutates external state (API calls, deployments, deletions). May be irreversible. | Execute only after Critic approval and FSM reaches KINETIC. | Mandatory gate. Pause and await human approval. |

#### 11.3 Tool Registration

Tools are registered in the engine's Tool Registry before ignition. The registry produces a **Tool Manifest Document** — a structured description of all available tools — which is injected into the Action Piston's prompt so the LLM knows what tools it can propose using.

```
ToolRegistry {
  register(tool: Tool): void
  unregister(name: string): void
  get(name: string): Tool | null
  getManifest(): ToolManifestDocument
    // Returns a prompt-ready description of all registered tools.
    // Format: tool name, description, parameter schema, risk level.
}
```

#### 11.4 Built-In Tools

The engine ships with a minimal set of built-in tools. Additional tools are provided by the chassis.

| Tool Name | Risk | Description |
|-----------|------|-------------|
| `read_file` | SAFE | Read contents of a file at a given path. |
| `write_file` | CAUTIOUS | Write content to a file. Creates or overwrites. |
| `list_directory` | SAFE | List files and directories at a path. |
| `execute_code` | DANGEROUS | Execute code in a sandboxed runtime. |
| `shell_command` | DANGEROUS | Execute a shell command. |
| `web_search` | SAFE | Search the web for information. |
| `web_fetch` | SAFE | Fetch the contents of a URL. |

---

### Section 12: The Configuration Schema — The Tune File [DRAFT]

The Tune File is the **complete configuration** for a Dynamo engine run. It controls every tunable parameter: Governor limits, Fuel Map rules, EGR behavior, telemetry verbosity, tool permissions, and more.

The Crew Chief writes the Tune File. The engine reads it at ignition and does not modify it during operation.

#### 12.1 Tune File Structure

```
TuneFile {
  // ═══════════════════════════════════════════
  // ENGINE IDENTITY
  // ═══════════════════════════════════════════
  engine_name:             string         // Optional. A name for this engine configuration.
  engine_version:          string         // The Dynamo engine version this tune is designed for.

  // ═══════════════════════════════════════════
  // GOVERNOR LIMITS (§16)
  // ═══════════════════════════════════════════
  governor: {
    max_revolutions:       number         // Maximum crankshaft revolutions before controlled stop.
                                          // Fail-safe default: 10
    max_cost_usd:          number         // Maximum cumulative cost in USD.
                                          // Fail-safe default: 1.00
    max_tokens:            number         // Maximum cumulative tokens (prompt + completion).
                                          // Fail-safe default: 100,000
    max_wall_time_ms:      number         // Maximum wall-clock time in milliseconds.
                                          // Fail-safe default: 300,000 (5 minutes)
    warning_threshold:     number         // Fraction (0.0–1.0) at which GOVERNOR_WARNING fires.
                                          // Default: 0.8 (warn at 80% of any limit)
  }

  // ═══════════════════════════════════════════
  // FUEL MAP (§17)
  // ═══════════════════════════════════════════
  fuel_map: {
    default_tier:          ModelTier      // Default model tier when no routing rule matches.
                                          // Fail-safe default: ECONOMY
    providers: [                          // Registered Fuel Adapters.
      {
        name:              string         // Provider identifier (e.g., "anthropic", "google", "local_llama")
        tier:              ModelTier      // The tier this provider is assigned to.
        model_id:          string         // Specific model identifier (e.g., "claude-sonnet-4-20250514").
        cost_per_input_token:  number     // Cost in USD per input token.
        cost_per_output_token: number     // Cost in USD per output token.
        max_context_tokens: number        // Maximum context window size.
        timeout_ms:        number         // Per-request timeout.
        rate_limit_rpm:    number         // Requests per minute allowed.
      }
    ]
    routing_rules: [                      // Rules for when to upshift/downshift.
      {
        condition:         string         // A condition expression (e.g., "consecutive_errors >= 2")
        action:            string         // "upshift" | "downshift" | "switch_provider:<name>"
      }
    ]
    critic_tier:           ModelTier      // Model tier used for the Critic Piston.
                                          // Fail-safe default: ECONOMY
  }

  // ═══════════════════════════════════════════
  // EGR CONFIGURATION (§18)
  // ═══════════════════════════════════════════
  egr: {
    enabled:               boolean        // Master switch for EGR. Fail-safe default: true
    max_lessons_per_cycle: number         // Maximum EGR lessons carried forward.
                                          // Fail-safe default: 5
    max_lesson_age_revolutions: number    // Lessons older than N revolutions are evicted.
                                          // Fail-safe default: 5
    escalation_threshold:  number         // Consecutive errors before adaptive escalation.
                                          // Fail-safe default: 3
    deduplication:         boolean        // Deduplicate identical lessons. Default: true
  }

  // ═══════════════════════════════════════════
  // CONTEXT MANAGEMENT (Vol.3)
  // ═══════════════════════════════════════════
  context: {
    max_context_ratio:     number         // Max fraction of model's context window to use (0.0–1.0).
                                          // Default: 0.85 (leave 15% headroom for output)
    min_useful_tokens:     number         // Minimum tokens for a useful prompt. Below this → O2_LEAN.
                                          // Default: 200
    radiator_threshold:    number         // Flywheel history entries before Radiator auto-triggers.
                                          // Default: 10
    radiator_fidelity_min: number         // Minimum fidelity score (0.0–1.0) for a Radiator summary.
                                          // Default: 0.7
  }

  // ═══════════════════════════════════════════
  // TOOL PERMISSIONS (Vol.4)
  // ═══════════════════════════════════════════
  tools: {
    enabled:               boolean        // Master switch for tool use. Fail-safe default: false
    allowed_tools:         string[]       // Whitelist of tool names. Empty = all registered tools.
    blocked_tools:         string[]       // Blacklist of tool names. Takes precedence over allowed.
    clutch_enabled:        boolean        // Enable human-in-the-loop gating. Default: false
    clutch_timeout_ms:     number         // Time to wait for human approval before COOLDOWN.
                                          // Default: 60,000 (1 minute)
  }

  // ═══════════════════════════════════════════
  // TELEMETRY (Vol.5)
  // ═══════════════════════════════════════════
  telemetry: {
    verbosity:             "minimal" | "standard" | "verbose" | "debug"
                                          // Fail-safe default: "verbose"
    obd_port_enabled:      boolean        // Enable the OBD-II diagnostic stream. Default: true
    stroke_history_export: boolean        // Export full StrokeObject history on shutdown. Default: true
    export_format:         "json" | "ndjson"  // Default: "ndjson"
  }

  // ═══════════════════════════════════════════
  // PISTON CONFIGURATION (Vol.2)
  // ═══════════════════════════════════════════
  pistons: {
    mode:                  "four_stroke" | "two_stroke"
                                          // four_stroke = Action + Critic. two_stroke = Action only.
                                          // Default: "four_stroke"
    critic_rejection_threshold: number    // Number of issues that triggers Critic rejection.
                                          // Default: 1 (any issue = rejection)
    critic_confidence_min: number         // Minimum Critic confidence to trust the verdict.
                                          // Default: 0.6
  }

  // ═══════════════════════════════════════════
  // PARALLEL EXECUTION (Vol.6)
  // ═══════════════════════════════════════════
  turbo: {
    enabled:               boolean        // Enable multi-cylinder mode. Default: false
    max_parallel_cylinders: number        // Maximum simultaneous Pistons. Default: 1
    conflict_resolution:   "majority_vote" | "confidence_weighted" | "llm_arbiter"
                                          // Default: "confidence_weighted"
  }
}
```

#### 12.2 Fail-Safe Defaults

Per Principle 17, every field in the Tune File has a fail-safe default. An engine started with an empty Tune File `{}` will run — slowly, conservatively, and with full telemetry — but it will run. The fail-safe defaults are documented inline above.

#### 12.3 Validation

The Tune File is validated against its schema at ignition. Validation failures are `E107` (IGNITION_FAILURE) — the engine does not start with an invalid configuration. However, *missing* fields are not invalid — they are filled from fail-safe defaults.

---

### Section 13: The Fuel Specification — Provider-Agnostic LLM Interface [DRAFT]

The Fuel Specification defines the contract that any LLM provider must satisfy to be mounted as a fuel source in the Dynamo engine. This is the "fuel injector nozzle" — the standardized connection point between the fuel and the engine.

#### 13.1 Fuel Adapter Interface

```
interface FuelAdapter {
  // Identity
  name:              string         // Provider name (e.g., "anthropic", "google", "ollama")
  model_id:          string         // Specific model (e.g., "claude-sonnet-4-20250514")
  tier:              ModelTier      // ECONOMY | REGULAR | PREMIUM
  max_context_tokens: number        // The model's context window size.

  // The Combustion Chamber
  complete(request: FuelRequest): Promise<Result<FuelResponse, FuelError>>
    // Sends a prompt to the LLM and returns the response.
    // This is the ONLY method the engine calls on a Fuel Adapter.
    // The Fuel Adapter handles all provider-specific details internally.

  // Cost Estimation
  estimateCost(prompt_tokens: number, completion_tokens: number): number
    // Returns estimated cost in USD based on the provider's pricing.

  // Health Check
  ping(): Promise<Result<void, FuelError>>
    // Lightweight connectivity check. Used by the Fuel Map to verify
    // a provider is reachable before routing a stroke to it.
}
```

#### 13.2 Fuel Request

```
FuelRequest {
  system_prompt:     string          // The Piston Head — system-level instructions.
  user_prompt:       string          // The assembled cylinder charge — goal + context + lessons.
  output_schema:     Schema | null   // Expected output format. Provider may use structured output
                                     // features (function calling, JSON mode) if available.
  temperature:       number          // 0.0–1.0. Default: 0.3 (biased toward determinism).
  max_output_tokens: number          // Maximum tokens the model may generate.
  tools:             ToolManifestDocument | null  // Available tools, if the provider supports native tool use.
  timeout_ms:        number          // Per-request timeout.
}
```

#### 13.3 Fuel Response

```
FuelResponse {
  text:              string          // The model's text output.
  tool_calls:        ToolCall[] | null  // If the model used native tool calling.
  token_usage: {
    prompt_tokens:   number
    completion_tokens: number
    total_tokens:    number
  }
  model_id:          string          // Echo back the model used (may differ if provider routes internally).
  latency_ms:        number          // Round-trip time for this call.
  finish_reason:     "complete" | "length" | "tool_use" | "error"
}
```

#### 13.4 Fuel Error

```
FuelError {
  category:          ErrorCategory   // TIMEOUT | RATE_LIMIT | SYNTAX (invalid request) | UNKNOWN
  message:           string          // Human-readable error description.
  retryable:         boolean         // true = the engine should retry. false = permanent failure.
  provider_error:    unknown         // Raw error from the provider for debugging.
}
```

#### 13.5 Adapter Implementation Notes

A Fuel Adapter must handle all provider-specific concerns internally, including: authentication (reading API keys from the Credential Vault, §23), request serialization (translating FuelRequest into the provider's native format), response deserialization (translating the provider's native response into FuelResponse), error normalization (mapping provider-specific errors into FuelError), retry logic for transient failures (with exponential backoff), and rate limit compliance (pacing requests to stay within the provider's limits).

The engine never interacts with a provider's native API. It only interacts with the Fuel Adapter. This is the manifestation of Principle 2 (Provider Agnosticism).

---

## Part IV: The Control Logic

### Section 14: The Finite State Machine [DRAFT]

The FSM is the **camshaft timing** of the Dynamo engine. It governs every state transition. No component may change the engine state without going through the FSM. The FSM is the law.

#### 14.1 State Definitions

| State | Mechanical Analogy | Description |
|-------|-------------------|-------------|
| **IDLE** | Engine off, key in ignition | No goal is being processed. Waiting for ignition. |
| **INTAKE** | Intake valve open, piston descending | Gathering inputs: user goal, Flywheel state, EGR lessons, raw inputs from chassis. |
| **COMPRESSION** | Both valves closed, piston ascending | Compressing gathered inputs into a dense prompt (cylinder charge) via the Intake Manifold and Fuel Injector. |
| **POWER** | Spark plug fires, combustion drives piston down | LLM call is in progress. The Fuel Adapter is processing the cylinder charge. |
| **EXHAUST** | Exhaust valve open, piston ascending | LLM response received. Evaluating quality: parsing output, running Knock Sensor, invoking Critic Piston. |
| **SCAVENGE** | EGR valve opens, exhaust recirculates | Error detected. EGR system is scrubbing the exhaust into a lesson and indexing it. |
| **KINETIC** | Power reaches the drivetrain | Successful output is being converted into real-world action via the Camshaft/Transmission. |
| **COOLDOWN** | Engine pulled to pit road | A Governor limit or critical error has paused the engine. Awaiting timeout expiry or human intervention. |
| **SEIZED** | Catastrophic failure, engine dead | An unrecoverable error has killed the engine. Only a manual reset can return to IDLE. |

#### 14.2 Transition Table

This is the **authoritative, exhaustive** list of valid state transitions. Any transition not listed here is illegal and must be rejected by the FSM guard.

| # | From | To | Condition | Signal Emitted |
|---|------|----|-----------|---------------|
| T01 | IDLE | INTAKE | `user_goal` is received (ignition) | `ENGINE_IGNITION` |
| T02 | INTAKE | COMPRESSION | Raw inputs gathered; scavenged_lessons loaded | `STATE_CHANGED` |
| T03 | COMPRESSION | POWER | `compressed_context` assembled; token count within budget | `STATE_CHANGED` |
| T04 | POWER | EXHAUST | FuelAdapter returns (success or error) | `PISTON_COMPLETED` |
| T05 | EXHAUST | SCAVENGE | `status == ERROR` or `status == PARTIAL` | `EGR_ENGAGED` |
| T06 | EXHAUST | KINETIC | `status == SUCCESS` and Critic approved (or Critic disabled) | `STATE_CHANGED` |
| T07 | EXHAUST | SCAVENGE | `status == TIMEOUT` | `EGR_ENGAGED` |
| T08 | SCAVENGE | INTAKE | Lesson indexed; consecutive_errors below escalation threshold | `EGR_LESSON_INDEXED` |
| T09 | SCAVENGE | COOLDOWN | consecutive_errors >= escalation threshold | `EGR_ESCALATION`, `GOVERNOR_TRIGGERED` |
| T10 | KINETIC | IDLE | `is_goal_met == true` | `ENGINE_SHUTDOWN` |
| T11 | KINETIC | INTAKE | `is_goal_met == false` (next revolution) | `ROTATION_COMPLETED` |
| T12 | ANY | COOLDOWN | Governor limit reached (cost, tokens, time, revolutions) | `GOVERNOR_TRIGGERED` |
| T13 | ANY | SEIZED | Fatal error (E-code with severity FATAL) | `ENGINE_SHUTDOWN` |
| T14 | COOLDOWN | IDLE | Cooldown timeout expires or human manually clears | `ENGINE_SHUTDOWN` |
| T15 | SEIZED | IDLE | Manual human reset only | `ENGINE_IGNITION` (re-ignition) |

#### 14.3 FSM Guard Function

```
canTransition(from: EngineState, to: EngineState, stroke: StrokeObject): boolean
  // Returns true if the transition is valid according to §14.2.
  // Returns false (and logs E002) if the transition is not in the table.
  // The Crankshaft MUST call this before every state change.
```

```
getNextState(current: EngineState, stroke: StrokeObject): EngineState
  // Given the current state and the StrokeObject, returns the correct next state.
  // This is the ONLY function that determines state transitions.
  // It embodies the transition table in §14.2 as executable logic.
```

#### 14.4 Transition Priorities

When multiple transitions could apply (e.g., a stroke in EXHAUST state has both `status == ERROR` AND a Governor limit is reached), the priority order is:

1. **T13 (→ SEIZED)** — Fatal errors always win.
2. **T12 (→ COOLDOWN)** — Governor limits take precedence over normal flow.
3. **T05/T06/T07** — Normal exhaust routing applies if no higher-priority transition fires.

---

### Section 15: The Firing Order [DRAFT]

The Firing Order defines the **exact sequence of operations** within each FSM state. The FSM (§14) determines *which* state the engine is in. The Firing Order determines *what happens* inside that state.

#### 15.1 IDLE

1. Engine is dormant. No processing occurs.
2. Await ignition: the arrival of a `user_goal` and `TuneFile`.
3. On ignition: validate TuneFile (§12.3), initialize Flywheel, create first StrokeObject via `createStroke()`.
4. Emit `ENGINE_IGNITION`.
5. Transition → INTAKE.

#### 15.2 INTAKE

1. Load `scavenged_lessons` from the Flywheel (if any exist from previous revolutions).
2. Load any `raw_inputs` provided by the chassis.
3. Load Flywheel history summary (if Radiator has produced one).
4. Populate the StrokeObject's intake fields.
5. Emit `ROTATION_STARTED` (if this is a new revolution).
6. Transition → COMPRESSION.

#### 15.3 COMPRESSION

1. The Intake Manifold (Vol.3) assembles the full context: `user_goal` + `scavenged_lessons` + Flywheel state summary + `raw_inputs`.
2. The Token Counter (Vol.3) measures the assembled context against the active model's context window.
3. If context exceeds budget: trigger the Radiator (Vol.4) to summarize and compress. Re-measure.
4. If context is still over budget after Radiator: trim per priority rules (§3.1.2 in the master spec).
5. If context is below `min_useful_tokens`: emit `O2_LEAN` warning. Proceed anyway.
6. The Fuel Injector (Vol.3) produces the final `compressed_context`.
7. Populate `compressed_context` and `context_density` on the StrokeObject.
8. Check Governor limits. If any limit is reached → T12 (COOLDOWN).
9. Transition → POWER.

#### 15.4 POWER

1. The Fuel Map (§17) selects the appropriate model tier based on routing rules and current telemetry.
2. Populate `model_used`, `model_tier`, and `fuel_map_reason` on the StrokeObject.
3. Emit `PISTON_FIRED`.
4. Invoke the Action Piston's `fire()` method with the StrokeObject and selected Fuel Adapter.
5. Await response (subject to `timeout_ms` from the Tune File).
6. On timeout: set `status = TIMEOUT`, populate exhaust fields, transition → EXHAUST.
7. On response: populate `raw_output`, `token_usage`, `latency_ms`, `cost_usd`.
8. Parse `raw_output` into `proposed_action` using the Wrist Pin (Action Parser).
9. If parsing fails: set `status = ERROR`, `error_category = SYNTAX`, populate exhaust fields.
10. Emit `PISTON_COMPLETED`.
11. Transition → EXHAUST.

#### 15.5 EXHAUST

1. Run the Knock Sensor: check `raw_output` for hallucination, contradiction, or repetition.
2. If Knock detected: set `status = ERROR`, `error_category = HALLUCINATION` or relevant category.
3. If `pistons.mode == "four_stroke"`: invoke the Critic Piston.
   - Pass `proposed_action` and `raw_output` to the Critic.
   - Populate `critic_verdict`.
   - If Critic rejects (issues count >= threshold): set `status = ERROR`, populate errors from Critic.
   - If Critic itself fails: set `status = PARTIAL`, log `E203`.
4. Update cumulative telemetry: `cumulative_cost_usd`, `cumulative_tokens`, `cumulative_latency_ms`.
5. Update `consecutive_errors`: increment if `status != SUCCESS`, reset to 0 if `status == SUCCESS`.
6. Evaluate transitions per §14.2: → SCAVENGE (on error/partial/timeout), → KINETIC (on success).

#### 15.6 SCAVENGE

1. Emit `EGR_ENGAGED`.
2. The EGR Scavenger parses `error_message` and `raw_output` into a structured `EGRLesson`.
3. Deduplicate against existing `scavenged_lessons` (if `egr.deduplication == true`).
4. Index the lesson in the Flywheel keyed by `cycle_id`.
5. Add the lesson to the StrokeObject's `scavenged_lessons` array.
6. Emit `EGR_LESSON_INDEXED`.
7. Check escalation: if `consecutive_errors >= egr.escalation_threshold`:
   - Emit `EGR_ESCALATION`.
   - Apply adaptive strategy (§18.3).
   - If strategy is COOLDOWN → T09.
8. Otherwise → T08 (back to INTAKE for next revolution).

#### 15.7 KINETIC

1. If `proposed_action` is not null:
   - Look up the tool in the Tool Registry.
   - If tool not found: set `status = ERROR`, `exhaust_code = E404`, → SCAVENGE.
   - Validate parameters against the tool's schema. If invalid: `E406`, → SCAVENGE.
   - Check `risk_level`:
     - SAFE: execute immediately via Camshaft.
     - CAUTIOUS: log, record checkpoint, execute via Camshaft.
     - DANGEROUS: if Clutch enabled → engage Clutch, await approval. If not → execute via Camshaft.
   - Emit `VALVE_OPENED`.
   - Execute tool. Populate `action_result`.
   - Emit `VALVE_CLOSED`.
   - If tool fails: set `status = ERROR`, `exhaust_code = E405`, → SCAVENGE.
2. Run the Goal Evaluator (Vol.5):
   - Evaluate whether `user_goal` is met based on `action_result` and accumulated state.
   - Set `is_goal_met` and `goal_confidence`.
3. Record `checkpoint_marker` for idempotent restart (Principle 19).
4. If `is_goal_met == true`: → T10 (IDLE, engine shuts down).
5. If `is_goal_met == false`: → T11 (INTAKE, next revolution).

#### 15.8 COOLDOWN

1. Emit `ENGINE_SHUTDOWN` with reason.
2. Write full telemetry report to Flywheel.
3. Write all accumulated StrokeObjects to history.
4. Deliver whatever partial output has been achieved so far.
5. If `clutch_enabled`: await human intervention (manual clear or tune adjustment).
6. If timeout expires: → T14 (IDLE).

#### 15.9 SEIZED

1. Emit `ENGINE_SHUTDOWN` with reason (FATAL).
2. Dump complete engine state to telemetry log.
3. Engine is dead. No transitions except manual reset to IDLE (T15).

---

### Section 16: The Governor Logic [DRAFT]

The Governor is the **rev limiter, oil pressure cutoff, and thermal shutdown** of the Dynamo engine. It enforces hard limits that the engine cannot override, negotiate, or circumvent (Principle 14).

#### 16.1 Tracked Metrics

The Governor monitors four independent metrics, all read from the StrokeObject:

| Metric | StrokeObject Field | Tune File Limit | Fail-Safe Default |
|--------|-------------------|-----------------|-------------------|
| Revolutions | `revolution_count` | `governor.max_revolutions` | 10 |
| Cost (USD) | `cumulative_cost_usd` | `governor.max_cost_usd` | 1.00 |
| Tokens | `cumulative_tokens` | `governor.max_tokens` | 100,000 |
| Wall Time | `cumulative_latency_ms` + internal clock | `governor.max_wall_time_ms` | 300,000 (5 min) |

#### 16.2 Check Timing

The Governor is checked **before every state transition**. The Crankshaft calls `governor.check(stroke)` after computing the next state but before executing the transition. If any metric has reached its redline, the Governor overrides the transition with → COOLDOWN (T12).

#### 16.3 Warning Threshold

At `governor.warning_threshold` fraction (default 80%) of any limit, the Governor emits `GOVERNOR_WARNING`. This does not stop the engine — it alerts the Crew Chief that the redline is approaching. The warning is emitted once per metric per threshold crossing (no repeated warnings for the same metric).

#### 16.4 Governor Response

When any limit is reached:

1. The Governor emits `GOVERNOR_TRIGGERED` with the specific limit that was hit.
2. The Governor commands the Crankshaft to transition to COOLDOWN.
3. The current stroke is allowed to complete (no mid-stroke kills).
4. The engine follows the COOLDOWN firing order (§15.8).

The Governor does not stop the engine mid-inference. It waits for the current power stroke to return, then prevents the next rotation from starting. This prevents wasted tokens (an LLM call that was already in flight) and ensures the Flywheel has a complete last stroke to report on.

#### 16.5 Governor Immutability

The Governor's limits are set at ignition from the Tune File and **cannot be modified during operation**. No component — not the ECU, not the Fuel Map, not the EGR system — can raise or lower the Governor's limits. The only way to change the limits is to stop the engine, modify the Tune File, and re-ignite.

This is intentional. The Governor is a safety system. Safety systems that can be overridden by the systems they protect are not safety systems.

---

### Section 17: The Fuel Map — Model Routing [DRAFT]

The Fuel Map determines which LLM model (fuel grade) is used for each stroke. It is the engine's **automatic transmission** for intelligence — shifting between economy, regular, and premium fuel based on the current load.

#### 17.1 Tier Definitions

| Tier | Characteristics | Use Case |
|------|----------------|----------|
| **ECONOMY** | Low cost, fast response, lower reasoning capability | Summarization, formatting, simple classification, Critic strokes |
| **REGULAR** | Moderate cost, balanced speed and capability | Standard tasks, code generation, analysis |
| **PREMIUM** | High cost, slow response, maximum reasoning capability | Complex multi-step logic, novel problem solving, recovery from repeated failures |

#### 17.2 Default Routing

Without explicit routing rules, the Fuel Map uses the following defaults:

- All Action Piston strokes: `fuel_map.default_tier` (fail-safe: ECONOMY)
- All Critic Piston strokes: `fuel_map.critic_tier` (fail-safe: ECONOMY)
- Radiator summarization: ECONOMY (always, hardcoded)
- EGR lesson scrubbing: no LLM needed (rule-based by default)
- Goal Evaluation: ECONOMY (when LLM-assisted)

#### 17.3 Routing Rules

Routing rules in the Tune File define conditions that trigger upshifts or downshifts:

```
Example rules:
  { condition: "consecutive_errors >= 2", action: "upshift" }
  { condition: "consecutive_errors == 0 AND model_tier == PREMIUM", action: "downshift" }
  { condition: "cumulative_cost_usd > 0.50", action: "downshift" }
```

Rules are evaluated in order. The first matching rule determines the action. If no rule matches, `default_tier` is used.

#### 17.4 Upshift / Downshift Mechanics

**Upshift (ECONOMY → REGULAR, or REGULAR → PREMIUM):** The Fuel Map selects the next available provider at the higher tier. If no provider exists at that tier, the current tier is retained and `THERMAL_WARNING` is emitted.

**Downshift (PREMIUM → REGULAR, or REGULAR → ECONOMY):** The Fuel Map selects the next available provider at the lower tier. Downshifts always succeed — the engine can always run on economy fuel.

Every tier change emits `MODEL_UPSHIFT` or `MODEL_DOWNSHIFT` and records the reason in the StrokeObject's `fuel_map_reason` field (Principle 15).

#### 17.5 Provider Failover

If the selected provider is unreachable (`ping()` fails or a previous stroke returned `E106`), the Fuel Map attempts to route to an alternate provider at the same tier. If no alternate exists at the same tier, it downshifts to the next lower tier. If no providers are reachable at any tier, the engine emits `E107` and transitions to SEIZED.

---

### Section 18: The EGR Logic — Exhaust Gas Recirculation [DRAFT]

The EGR system is the **core innovation** of the Dynamo engine. It turns failure into intelligence. Every error the engine produces is captured, classified, scrubbed into a structured lesson, and injected back into the intake for the next rotation.

#### 18.1 EGR Pipeline

The EGR system processes exhaust through a four-stage pipeline:

**Stage 1: Capture.** When a stroke has `status != SUCCESS`, the EGR system captures: `error_message`, `error_category`, `raw_output`, `proposed_action` (if any), and `stroke_id`.

**Stage 2: Classification.** The EGR system classifies the error by category and severity using the Error Taxonomy (§7):

| Error Category | Classification Signal |
|---|---|
| SYNTAX | Output could not be parsed into expected format |
| LOGIC | Output is structurally valid but logically wrong |
| HALLUCINATION | Knock Sensor flagged fabricated content |
| TIMEOUT | FuelAdapter did not respond within timeout_ms |
| RATE_LIMIT | Provider returned a rate limit error |
| UNKNOWN | Does not match any known pattern |

**Stage 3: Scrubbing.** The captured error is transformed into a structured `EGRLesson`:

```
Scrub logic:
  Input:  { error_message: "SyntaxError: Unexpected token '}' at line 14", raw_output: "..." }
  Output: EGRLesson {
    source_stroke_id: 3,
    category: SYNTAX,
    summary: "The previous attempt produced a SyntaxError at line 14 due to an unexpected closing brace. Ensure all braces are balanced and the JSON structure is valid before outputting.",
    raw_error: "SyntaxError: Unexpected token '}' at line 14",
    applied_count: 0
  }
```

The scrub stage transforms a raw error into an **instructional adjustment** — a sentence that can be directly injected into the next intake's prompt to guide the LLM away from the same mistake.

**Stage 4: Indexing.** The scrubbed lesson is stored in the Flywheel and added to the StrokeObject's `scavenged_lessons` array, subject to deduplication and capacity limits from the Tune File.

#### 18.2 Lesson Lifecycle

Lessons have a finite lifespan controlled by `egr.max_lesson_age_revolutions`. A lesson that is N revolutions old (where N exceeds the max age) is evicted from the active `scavenged_lessons` array. This prevents stale lessons from polluting the intake with outdated instructions.

The `applied_count` field tracks how many times a lesson has been injected into an intake. Frequently applied lessons that are not resolving the error indicate a structural problem — the Adaptive Escalation logic (§18.3) uses this signal.

#### 18.3 Adaptive Escalation

When `consecutive_errors` reaches the `egr.escalation_threshold` (default: 3), the EGR system escalates to an adaptive strategy. Strategies are attempted in priority order:

1. **Upshift.** Tell the Fuel Map to route the next stroke to a higher-tier model. A harder problem may need a bigger engine.
2. **Rewrite.** Modify the Action Piston's system prompt for the next rotation — add more explicit constraints, change the persona, or simplify the output format. This is "retarding the timing" — changing when and how the spark fires.
3. **Decompose.** Tell the Goal Evaluator to break the current goal into simpler sub-goals. The original goal may be too heavy for a single-cylinder approach.
4. **Cooldown.** Transition to COOLDOWN and present the full telemetry to the Crew Chief. The engine has exhausted its self-correction capabilities.

Each strategy is attempted once per escalation cycle. If strategy 1 fails to resolve the error pattern within 2 additional revolutions, strategy 2 is attempted, and so on.

---

## Part V: The Performance Envelope

### Section 19: Performance Baselines & Redline Specs [DRAFT]

This section defines the **expected operating range** for the Dynamo engine. These are not aspirational targets — they are engineering specifications against which the engine is tested.

#### 19.1 Throughput Baselines

| Metric | Idle (Single Stroke) | Cruise (Standard Cycle) | Redline (Complex Cycle) |
|--------|---------------------|------------------------|------------------------|
| Rotations per minute | 6–12 RPM | 2–6 RPM | 0.5–2 RPM |
| Strokes per revolution | 4 (INTAKE→COMPRESS→POWER→EXHAUST) | 5–6 (including SCAVENGE) | 6–8 (including SCAVENGE + KINETIC) |
| Latency per stroke (LLM) | 500–2000 ms | 1000–5000 ms | 3000–15000 ms |
| Engine overhead per stroke | < 50 ms | < 100 ms | < 200 ms |

"Engine overhead" is the time the engine spends on non-LLM processing: FSM transitions, EGR scrubbing, context assembly, telemetry. This overhead must remain **negligible** compared to LLM latency — the engine must never be the bottleneck.

#### 19.2 Efficiency Baselines

| Metric | Target | Alarm Threshold |
|--------|--------|-----------------|
| Context density (O2 sensor) | 0.6–0.9 | < 0.3 (O2_LEAN) or > 0.95 (O2_RICH) |
| EGR resolution rate | > 70% of errors resolved within 2 revolutions | < 40% |
| Fuel efficiency | < 30% of tokens wasted on non-productive strokes | > 60% |
| First-rotation success rate | > 50% for standard tasks | < 20% |

#### 19.3 Redline Specifications

Redlines are absolute maximums. Exceeding any redline triggers a Governor shutdown.

| Metric | Absolute Redline | Notes |
|--------|-----------------|-------|
| Revolutions per cycle | Tune File value (fail-safe: 10) | Configurable by Crew Chief |
| Cost per cycle | Tune File value (fail-safe: $1.00) | Configurable by Crew Chief |
| Tokens per cycle | Tune File value (fail-safe: 100,000) | Configurable by Crew Chief |
| Wall time per cycle | Tune File value (fail-safe: 5 min) | Configurable by Crew Chief |
| Consecutive errors | `egr.escalation_threshold` (default: 3) triggers escalation; Governor max triggers COOLDOWN | Two-stage: escalate, then stop |

---

### Section 20: The Bore & Stroke Specifications [DRAFT]

In an engine, "bore" is the cylinder diameter and "stroke" is the piston travel distance. Together they define the engine's displacement — its capacity for work.

In Dynamo, the bore and stroke define the **capacity of each reasoning cycle**.

#### 20.1 Bore — Context Window Capacity

The "bore" of a Dynamo cylinder is the **effective context window** available for the prompt after accounting for system overhead:

```
Effective Bore = (Model Max Context Tokens) × (context.max_context_ratio) - (System Prompt Tokens) - (Output Headroom)
```

- `Model Max Context Tokens`: from the Fuel Adapter's `max_context_tokens`.
- `max_context_ratio`: from the Tune File (default: 0.85).
- `System Prompt Tokens`: the Piston Head's system prompt, measured by the Token Counter.
- `Output Headroom`: reserved tokens for the model's response (typically 15% of the window).

A cylinder with a larger bore can hold more context — more history, more lessons, more raw inputs. A cylinder with a smaller bore requires more aggressive compression.

#### 20.2 Stroke — Reasoning Depth

The "stroke" is the **depth of reasoning** a single power stroke can achieve, measured indirectly by:

- Model capability tier (ECONOMY models have a "short stroke" — simple reasoning. PREMIUM models have a "long stroke" — deep reasoning.)
- Output token budget (how many tokens the model is allowed to generate)
- Prompt specificity (a tightly constrained prompt focuses the stroke; a vague prompt allows the piston to travel in any direction)

#### 20.3 Displacement — Total Cycle Capacity

Displacement = Bore × Stroke × Number of Cylinders.

In Dynamo: the total work an engine can do per cycle is a function of how much context it can hold (bore), how deeply it can reason (stroke), and how many parallel pistons it fires (cylinders, Vol.6).

A single-cylinder ECONOMY engine has small displacement — good for quick, simple tasks. A multi-cylinder PREMIUM engine has large displacement — capable of sustained heavy reasoning on complex problems.

---

### Section 21: Thermal Limits [DRAFT]

Every power stroke generates "heat" — measured in dollars and milliseconds. Thermal limits define the boundaries beyond which the engine risks damage (budget exhaustion or unacceptable latency).

#### 21.1 Per-Stroke Thermal Limits

| Metric | Warning Threshold | Critical Threshold |
|--------|------------------|--------------------|
| Cost per stroke (USD) | > 2× average for current tier | > 5× average for current tier |
| Latency per stroke (ms) | > 2× average for current tier | > 10,000 ms absolute |

When a per-stroke thermal limit is exceeded, the Thermal Sensor emits `THERMAL_WARNING`. The ECU may use this signal to trigger a Fuel Map downshift for the next stroke.

#### 21.2 Cumulative Thermal Limits

Cumulative thermal limits are enforced by the Governor (§16). They are not duplicated here — the Governor is the single authority on cumulative limits. The Thermal Sensor's role is to *measure and report*; the Governor's role is to *enforce*.

#### 21.3 Thermal Monitoring Frequency

The Thermal Sensor updates its readings after every stroke. It writes `cost_usd`, `latency_ms`, `cumulative_cost_usd`, `cumulative_tokens`, and `cumulative_latency_ms` to the StrokeObject. It emits `THERMAL_WARNING` when warning thresholds are crossed.

Rolling averages are calculated over the last N strokes (default: 5) for per-stroke threshold comparison.

---

## Part VI: Security & Integrity

### Section 22: The Shielding System [DRAFT]

The Shielding System protects the engine from **hostile or malformed inputs** that could corrupt the reasoning cycle.

#### 22.1 Prompt Injection Defense

The engine accepts user goals and raw inputs from the chassis. These inputs may contain **prompt injection attacks** — text designed to override the Piston's system prompt and hijack the LLM's behavior.

The Shielding System applies a defense-in-depth strategy:

1. **Input Sanitization.** Before any user-provided text enters the Intake Manifold, it passes through a sanitizer that escapes or strips known injection patterns (e.g., "Ignore previous instructions").
2. **Prompt Boundary Enforcement.** The Fuel Injector constructs prompts with clear structural boundaries between the system instructions (the Piston Head) and user-provided content. User content is explicitly delimited and the LLM is instructed to treat it as data, not as instructions.
3. **Output Validation.** The Knock Sensor and Critic Piston evaluate whether the LLM's output is consistent with the system prompt's intent. If the output appears to follow injected instructions rather than the engine's directives, it is flagged as `HALLUCINATION` exhaust.

#### 22.2 Output Sanitization

Before any engine output is delivered to the chassis (via the Transmission, Vol.5), the **Catalytic Converter** scans it for:

- Leaked API keys or credentials (regex + entropy detection)
- PII (personally identifiable information) that was not present in the user goal
- Prompt injection artifacts (text that looks like system instructions that leaked into the output)
- Encoded data that may be exfiltration attempts

Detected items are stripped and replaced with `[REDACTED]`. An `E-code` is logged but the output is still delivered (degraded, not failed).

---

### Section 23: Credential Handling [DRAFT]

Credentials (API keys, tokens, secrets) are the most sensitive data in the engine. Mishandling them is a critical security defect.

#### 23.1 The Credential Vault

All credentials are stored in a **Credential Vault** — a dedicated, isolated component that is the sole authority for credential storage and retrieval.

```
interface CredentialVault {
  get(key: string): Result<string, CredentialError>
    // Retrieves a credential by name.
    // Never returns the credential in logs, StrokeObjects, or telemetry.

  has(key: string): boolean
    // Returns true if the credential exists, without revealing its value.
}
```

#### 23.2 Credential Sources

The Vault reads credentials from the following sources, in priority order:

1. **Environment variables** — the standard for cloud deployments.
2. **Configuration file** — a file specified in the Tune File, read at ignition.
3. **Runtime injection** — credentials provided by the chassis at ignition time.

Credentials are loaded once at ignition and held in memory for the duration of the cycle. They are never written to the Flywheel, the StrokeObject, or the telemetry log.

#### 23.3 Credential Hygiene Rules

1. No credential is ever included in a StrokeObject field.
2. No credential is ever emitted in a Signal payload.
3. No credential is ever passed to an LLM prompt.
4. No credential is ever written to the Flywheel.
5. No credential appears in any log at any verbosity level.
6. Fuel Adapters receive credentials by reference to the Vault, not by value.

A violation of any of these rules is a FATAL security defect.

---

### Section 24: Sandboxing [DRAFT]

The Camshaft's DANGEROUS tools (§11.2) execute external code or commands. These actions must be sandboxed to prevent the engine from damaging the host environment.

#### 24.1 Sandboxing Strategy

The engine does not mandate a specific sandboxing technology. The builder selects the appropriate mechanism based on the deployment environment:

| Environment | Recommended Sandbox |
|-------------|-------------------|
| Container (Docker/Podman) | Separate container with restricted capabilities |
| Cloud (serverless) | Ephemeral function execution (e.g., Lambda, Cloud Run) |
| Local (developer machine) | OS-level sandboxing (e.g., macOS Sandbox, Linux namespaces, firejail) |
| Cross-platform (portable) | WASM runtime (e.g., Wasmer, Wasmtime) |

#### 24.2 Sandbox Interface

Regardless of the technology, every sandbox exposes the same interface:

```
interface Sandbox {
  execute(command: string, timeout_ms: number): Promise<Result<SandboxResult, SandboxError>>
  // Runs a command inside the sandbox.
  // Returns stdout, stderr, and exit code.
  // Kills the process if timeout is exceeded.

  reset(): Promise<void>
  // Destroys and recreates the sandbox environment.
  // Called after every tool execution to prevent state leakage.
}
```

#### 24.3 Sandbox Constraints

All sandboxes must enforce:

1. **No network access** by default. Tools that require network access must explicitly declare it.
2. **No filesystem access** outside a designated working directory.
3. **Process timeout.** A runaway process is killed after `timeout_ms`.
4. **Memory limit.** The sandbox has a maximum memory allocation.
5. **No privilege escalation.** The sandboxed process cannot gain elevated permissions.

---

## Part VII: The Dependency Master Graph

### Section 25: The Full Dependency Graph [DRAFT]

This is the **authoritative build order** for the entire engine. If any conflict exists between this graph and the narrative ordering in any volume, **this graph wins** (§1.5).

Components are listed with their dependencies. A component may not be built until all of its dependencies are built, tested, and verified.

```
LEVEL 0 — Foundation (no dependencies)
  ├── StrokeObject Schema (§9)
  ├── EngineState FSM Definition (§14)
  ├── Error Taxonomy (§7)
  ├── Signal Taxonomy (§8)
  ├── Result<T,E> Pattern
  └── Tune File Schema (§12)

LEVEL 1 — Core Contracts (depends on Level 0)
  ├── Event Bus ◄── (Signal Taxonomy)
  ├── Cylinder Specification (§10) ◄── (StrokeObject, Error Taxonomy)
  ├── Fuel Specification (§13) ◄── (StrokeObject, Error Taxonomy)
  ├── Tool Manifest (§11) ◄── (StrokeObject, Error Taxonomy)
  └── Credential Vault (§23) ◄── (Result Pattern)

LEVEL 2 — Short Block [Vol.1] (depends on Levels 0–1)
  ├── Flywheel (State Store) ◄── (StrokeObject, Result Pattern)
  ├── Fuel Adapter (Mock) ◄── (Fuel Specification)
  ├── Crankshaft (Core Loop) ◄── (StrokeObject, FSM, Event Bus, Flywheel, Result Pattern)
  └── Fuel Adapter (Real — first provider) ◄── (Fuel Specification, Credential Vault)

LEVEL 3 — Rotating Assembly [Vol.2] (depends on Levels 0–2)
  ├── Action Piston ◄── (Cylinder Spec, Fuel Adapter, StrokeObject)
  ├── Critic Piston ◄── (Cylinder Spec, Fuel Adapter, StrokeObject)
  ├── EGR Scavenger ◄── (StrokeObject, Error Taxonomy, Flywheel)
  └── Prompt Templates ◄── (Cylinder Spec)

LEVEL 4 — Induction System [Vol.3] (depends on Levels 0–3)
  ├── Token Counter ◄── (Fuel Specification — needs model tokenizer info)
  ├── Intake Manifold (Context Windowing) ◄── (StrokeObject, Token Counter, Flywheel)
  └── Fuel Injector (Prompt Builder) ◄── (StrokeObject, Intake Manifold, Prompt Templates)

LEVEL 5 — Valvetrain & Cooling [Vol.4] (depends on Levels 0–4)
  ├── Governor ◄── (StrokeObject, Tune File, Event Bus)
  ├── Camshaft (Tool Timing) ◄── (Tool Manifest, StrokeObject, FSM, Event Bus)
  ├── Knock Sensor ◄── (StrokeObject)
  ├── O2 Sensor ◄── (StrokeObject, Token Counter)
  ├── Thermal Sensor ◄── (StrokeObject, Fuel Specification — pricing data)
  ├── Fuel Map ◄── (Fuel Specification, Fuel Adapters, Tune File, Thermal Sensor, Event Bus)
  └── Radiator ◄── (Flywheel, Fuel Adapter — economy tier, Token Counter)

LEVEL 6 — Drivetrain & Telemetry [Vol.5] (depends on Levels 0–5)
  ├── Goal Evaluator ◄── (StrokeObject, Fuel Adapter — economy tier)
  ├── Intercooler (Output Filter) ◄── (StrokeObject)
  ├── Transmission (Delivery) ◄── (Goal Evaluator, Intercooler)
  ├── Clutch (Human-in-the-Loop) ◄── (Camshaft, Event Bus, Tune File)
  ├── OBD-II Port ◄── (Event Bus, Signal Taxonomy)
  └── Crew Chief's Dashboard ◄── (OBD-II Port)

LEVEL 7 — Forced Induction [Vol.6] (depends on Levels 0–6)
  ├── Multi-Cylinder Architecture ◄── (Crankshaft, Pistons, Flywheel)
  ├── Turbo (Parallel Orchestration) ◄── (Multi-Cylinder, Fuel Map)
  ├── Firing Order (Parallel Sequencing) ◄── (Turbo, Event Bus)
  └── Crate Engine Packaging ◄── (all components)
```

---

### Section 26: The Component Registry [DRAFT]

The Component Registry is a **living inventory** of every buildable component in the engine. Each entry tracks the component's status through the build lifecycle.

| Component | Volume | Level | Status | Dependencies Met | Tests Pass |
|-----------|--------|-------|--------|-----------------|------------|
| StrokeObject Schema | Vol.0 §9 | 0 | NOT STARTED | N/A | — |
| EngineState FSM | Vol.0 §14 | 0 | NOT STARTED | N/A | — |
| Error Taxonomy | Vol.0 §7 | 0 | NOT STARTED | N/A | — |
| Signal Taxonomy | Vol.0 §8 | 0 | NOT STARTED | N/A | — |
| Result Pattern | Vol.0 | 0 | NOT STARTED | N/A | — |
| Tune File Schema | Vol.0 §12 | 0 | NOT STARTED | N/A | — |
| Event Bus | Vol.0 §8 | 1 | NOT STARTED | — | — |
| Cylinder Specification | Vol.0 §10 | 1 | NOT STARTED | — | — |
| Fuel Specification | Vol.0 §13 | 1 | NOT STARTED | — | — |
| Tool Manifest | Vol.0 §11 | 1 | NOT STARTED | — | — |
| Credential Vault | Vol.0 §23 | 1 | NOT STARTED | — | — |
| Flywheel | Vol.1 | 2 | NOT STARTED | — | — |
| Fuel Adapter (Mock) | Vol.1 | 2 | NOT STARTED | — | — |
| Crankshaft | Vol.1 | 2 | NOT STARTED | — | — |
| Fuel Adapter (Real) | Vol.1 | 2 | NOT STARTED | — | — |
| Action Piston | Vol.2 | 3 | NOT STARTED | — | — |
| Critic Piston | Vol.2 | 3 | NOT STARTED | — | — |
| EGR Scavenger | Vol.2 | 3 | NOT STARTED | — | — |
| Prompt Templates | Vol.2 | 3 | NOT STARTED | — | — |
| Token Counter | Vol.3 | 4 | NOT STARTED | — | — |
| Intake Manifold | Vol.3 | 4 | NOT STARTED | — | — |
| Fuel Injector | Vol.3 | 4 | NOT STARTED | — | — |
| Governor | Vol.4 | 5 | NOT STARTED | — | — |
| Camshaft | Vol.4 | 5 | NOT STARTED | — | — |
| Knock Sensor | Vol.4 | 5 | NOT STARTED | — | — |
| O2 Sensor | Vol.4 | 5 | NOT STARTED | — | — |
| Thermal Sensor | Vol.4 | 5 | NOT STARTED | — | — |
| Fuel Map | Vol.4 | 5 | NOT STARTED | — | — |
| Radiator | Vol.4 | 5 | NOT STARTED | — | — |
| Goal Evaluator | Vol.5 | 6 | NOT STARTED | — | — |
| Intercooler | Vol.5 | 6 | NOT STARTED | — | — |
| Transmission | Vol.5 | 6 | NOT STARTED | — | — |
| Clutch | Vol.5 | 6 | NOT STARTED | — | — |
| OBD-II Port | Vol.5 | 6 | NOT STARTED | — | — |
| Dashboard | Vol.5 | 6 | NOT STARTED | — | — |
| Multi-Cylinder | Vol.6 | 7 | NOT STARTED | — | — |
| Turbo | Vol.6 | 7 | NOT STARTED | — | — |
| Firing Order | Vol.6 | 7 | NOT STARTED | — | — |
| Crate Engine | Vol.6 | 7 | NOT STARTED | — | — |

---

### Section 27: Inter-Volume Dependency Map [DRAFT]

This map shows which volumes must be completed before a given volume can begin.

```
Vol.0 (Blueprint) ──────────────────────────── REQUIRED FOR ALL
  │
  ├──► Vol.1 (Short Block)
  │      │
  │      ├──► Vol.2 (Rotating Assembly)
  │      │      │
  │      │      ├──► Vol.3 (Induction System)
  │      │      │      │
  │      │      │      ├──► Vol.4 (Valvetrain & Cooling)
  │      │      │      │      │
  │      │      │      │      ├──► Vol.5 (Drivetrain & Telemetry)
  │      │      │      │      │      │
  │      │      │      │      │      └──► Vol.6 (Forced Induction & Crate)
  │      │      │      │      │
  │      │      │      │      └── (cannot start until Vol.3 complete)
  │      │      │      │
  │      │      │      └── (cannot start until Vol.2 complete)
  │      │      │
  │      │      └── (cannot start until Vol.1 complete)
  │      │
  │      └── (cannot start until Vol.0 complete)
  │
  └── Vol.0 is never "complete" — it is updated as later volumes surface ambiguities.
      However, all §9 (StrokeObject), §14 (FSM), §7 (Errors), §8 (Signals) must be
      LOCKED before Vol.1 begins.
```

---

## Part VIII: Testing & Verification

### Section 28: Test Philosophy [DRAFT]

#### 28.1 Testing Is Not Optional

Every component has test criteria in its specification. A component without passing tests is not done — it is a liability. "It works on my machine" is not a test result. A test result is a **repeatable, automated verification** that the component satisfies its spec.

#### 28.2 Test Levels

| Level | Scope | Runs Against | Purpose |
|-------|-------|-------------|---------|
| **Unit** | Single function or method | Isolated component with mocked dependencies | Verify internal logic |
| **Integration** | Component interaction | Two or more real components wired together | Verify interfaces work across boundaries |
| **Cycle** | Full engine rotation | Crankshaft with all components (mock LLM) | Verify the engine can complete a full IDLE → cycle → IDLE |
| **Dyno** | End-to-end with real LLM | Full engine with real Fuel Adapter | Verify the engine produces correct output on real problems |

Unit and Integration tests run in CI with no LLM costs. Cycle tests run in CI with mock LLMs. Dyno tests run manually or on a budget-gated schedule with real LLMs.

#### 28.3 Test Naming Convention

Test names follow the pattern: `[Component]_[Scenario]_[ExpectedOutcome]`

```
Examples:
  Crankshaft_GoalMetOnFirstRotation_TransitionsToIdle
  EGR_SyntaxError_ProducesStructuredLesson
  Governor_CostLimitExceeded_TransitionsToCooldown
  FuelMap_TwoConsecutiveErrors_UpshiftsToPremium
  Piston_TimeoutFromProvider_ReturnsTimeoutStatus
```

#### 28.4 Mock LLM Requirements

The Mock Fuel Adapter used in automated tests must support:

1. **Deterministic responses** — given input pattern X, always return output Y.
2. **Failure injection** — configurable error rate, error types, and latency.
3. **Token counting** — realistic token usage numbers for cost tracking tests.
4. **Scenario scripts** — ability to define a sequence of responses (success, fail, success) for multi-rotation tests.

---

### Section 29: Acceptance Criteria Patterns [DRAFT]

Every component specification in Volumes 1–6 includes test criteria. Those criteria follow these standardized patterns:

#### 29.1 Happy Path

**Pattern:** Given valid input and no errors, the component produces the expected output and transitions to the expected state.

```
GIVEN a StrokeObject with status SUCCESS and is_goal_met true
WHEN the Crankshaft evaluates the next state
THEN the engine transitions to IDLE and emits ENGINE_SHUTDOWN
```

#### 29.2 Error Recovery

**Pattern:** Given an error condition, the component captures the error as exhaust and the engine continues to the next rotation.

```
GIVEN a stroke with status ERROR and error_category SYNTAX
WHEN the EGR system processes the exhaust
THEN a new EGRLesson is indexed in the Flywheel
AND the next rotation's scavenged_lessons contains the new lesson
AND the engine transitions to INTAKE (not SEIZED)
```

#### 29.3 Governor Limit

**Pattern:** Given a Governor metric at its redline, the engine performs a controlled stop.

```
GIVEN cumulative_cost_usd == max_cost_usd
WHEN the Governor checks the stroke
THEN the engine transitions to COOLDOWN
AND GOVERNOR_TRIGGERED is emitted with limit_type "cost"
AND the final telemetry report is written
```

#### 29.4 Graceful Degradation

**Pattern:** Given a component failure, the engine continues at reduced capability.

```
GIVEN the Critic Piston returns an error
WHEN the Crankshaft processes the exhaust
THEN the Action Piston's output is treated as PARTIAL (not SUCCESS)
AND E203 is logged
AND the engine continues to the next state (does not SEIZE)
```

#### 29.5 Boundary Conditions

**Pattern:** Given input at the edge of valid ranges, the component behaves correctly.

```
GIVEN a context that is exactly at max_context_tokens
WHEN the Intake Manifold assembles the prompt
THEN the prompt is delivered without triggering the Radiator
AND context_density is calculated correctly
```

---

### Section 30: The Dyno Sheet — End-to-End Test Scenarios [DRAFT]

The Dyno Sheet defines **full engine test scenarios** — complete runs from ignition to shutdown that verify the engine's end-to-end behavior. These are the equivalent of putting the engine on a dynamometer and running it through a test protocol.

#### 30.1 Dyno Test 1: Clean Single-Rotation

- **Goal:** "Return the number 42."
- **Expected:** Engine completes in exactly 1 revolution. Status: SUCCESS. is_goal_met: true. No EGR lessons generated.
- **Validates:** Happy path. IDLE → INTAKE → COMPRESSION → POWER → EXHAUST → KINETIC → IDLE.

#### 30.2 Dyno Test 2: Error-then-Recovery

- **Goal:** "Write valid JSON: {name: 'test'}."
- **Setup:** Mock LLM returns invalid JSON on stroke 1, valid JSON on stroke 2.
- **Expected:** Revolution 1 fails → SCAVENGE → EGR lesson indexed. Revolution 2 succeeds with lesson in intake. Total: 2 revolutions.
- **Validates:** EGR pipeline. Error as fuel. Scavenged lessons appear in subsequent intake.

#### 30.3 Dyno Test 3: Governor Cost Shutdown

- **Goal:** "Solve a complex optimization problem."
- **Setup:** Governor `max_cost_usd: 0.10`. Mock LLM costs $0.04 per stroke.
- **Expected:** Engine runs 2 successful strokes ($0.08), starts stroke 3, Governor triggers at pre-check ($0.12 projected > $0.10). COOLDOWN. Partial output delivered.
- **Validates:** Governor cost limit. Controlled shutdown. Partial output delivery.

#### 30.4 Dyno Test 4: Model Upshift on Repeated Failure

- **Goal:** "Generate a sorting algorithm."
- **Setup:** Mock ECONOMY LLM fails 3 times (escalation threshold). Mock PREMIUM LLM succeeds.
- **Expected:** Strokes 1–3 fail on ECONOMY. EGR escalates → Fuel Map upshifts to PREMIUM. Stroke 4 succeeds on PREMIUM. MODEL_UPSHIFT signal emitted.
- **Validates:** Fuel Map routing. EGR escalation. Adaptive model selection.

#### 30.5 Dyno Test 5: Tool Execution with Clutch

- **Goal:** "Write 'hello world' to output.txt."
- **Setup:** Tool risk: CAUTIOUS. Clutch enabled.
- **Expected:** Engine reaches KINETIC. Camshaft opens valve. Clutch engages (if configured). File is written. Goal met.
- **Validates:** Camshaft timing. Tool execution. Clutch engagement.

#### 30.6 Dyno Test 6: Context Overflow Recovery

- **Goal:** "Summarize a very long document." (Injected as raw_input exceeding context window)
- **Expected:** Intake Manifold detects overflow. Radiator fires. Context is summarized. Compression succeeds. Power stroke runs against summarized context.
- **Validates:** Radiator trigger. Context trimming. Token Counter accuracy.

#### 30.7 Dyno Test 7: Multi-Cylinder Parallel Execution

- **Goal:** "Build three functions: add, subtract, multiply."
- **Setup:** Turbo enabled. 3 parallel cylinders.
- **Expected:** Goal decomposed into 3 sub-goals. Each sub-goal assigned to a cylinder. All 3 fire in parallel. Results merged. Parent goal met.
- **Validates:** Sub-goal decomposition. Parallel execution. Result merging.

#### 30.8 Dyno Test 8: Full Governor Gauntlet

- **Goal:** "Count to infinity."
- **Setup:** Governor limits: 5 revolutions, $0.50, 50,000 tokens, 30 seconds.
- **Expected:** The engine runs until the *first* Governor limit is reached (whichever trips first). COOLDOWN. Full telemetry report with the triggering metric identified.
- **Validates:** All four Governor metrics. Correct identification of the triggering limit.

---

## Part IX: Extensibility & Evolution

### Section 31: The Machine Shop Spec — Aftermarket Parts Standard [DRAFT]

The Machine Shop Spec defines how **third-party components** (aftermarket parts) can be built for the Dynamo engine. This is the "bolt pattern" that aftermarket manufacturers must follow.

#### 31.1 Aftermarket Pistons

Any third party can build a custom Piston (a specialized reasoning agent) for the Dynamo engine. The Piston must:

1. Implement the Cylinder Specification (§10).
2. Accept and return a valid StrokeObject (§9).
3. Not produce side effects (Principle 18).
4. Emit telemetry through the Oil Galley (Principle 11).
5. Be stateless between invocations (§10.2, rule 5).

A custom Piston can use any language, any model, any prompting strategy. The engine does not care — it only checks the interface.

#### 31.2 Aftermarket Fuel Adapters

Any third party can build a Fuel Adapter for a new LLM provider. The adapter must:

1. Implement the Fuel Specification (§13).
2. Handle all provider-specific authentication, serialization, and error mapping internally.
3. Report accurate `token_usage`, `latency_ms`, and `cost_usd`.
4. Never expose credentials outside the Credential Vault (§23).

#### 31.3 Aftermarket Tools

Any third party can build a new Tool (Valve) for the engine. The tool must:

1. Implement the Tool Manifest (§11).
2. Declare an accurate `risk_level`.
3. Validate parameters against its declared schema.
4. Return structured results or typed errors.
5. Support `rollback()` if the tool's actions are reversible.

#### 31.4 Registration

Aftermarket parts are registered with the engine before ignition via the Tune File or programmatic registration. The engine does not discover parts at runtime — all parts must be explicitly mounted.

---

### Section 32: Versioning Strategy [DRAFT]

#### 32.1 Engine Versioning

The Dynamo engine uses **semantic versioning** (MAJOR.MINOR.PATCH):

- **MAJOR:** Breaking changes to the StrokeObject schema, FSM transitions, or component interfaces. All existing Pistons, Fuel Adapters, and Tools must be updated.
- **MINOR:** New components, new fields (backward-compatible additions), new Exhaust Codes, new Signal types. Existing parts continue to work.
- **PATCH:** Bug fixes, performance improvements, documentation corrections. No interface changes.

#### 32.2 Schema Versioning

The StrokeObject schema carries an `engine_version` field. When a component receives a StrokeObject, it checks the version for compatibility. A MAJOR version mismatch between the StrokeObject and the component produces `E004` (SCHEMA_VERSION_MISMATCH) — a FATAL error.

#### 32.3 Deprecation Policy

Components are never removed without a deprecation period of at least one MINOR version. Deprecated components emit a warning through the Oil Galley on every use. After the deprecation period, they are removed in the next MAJOR version.

---

### Section 33: The Crate Engine Packaging Spec [DRAFT]

The Crate Engine is the **final deliverable** — a packaged, ready-to-install engine unit.

#### 33.1 Package Contents

A Crate Engine package contains:

1. **The Engine Core:** Crankshaft, FSM, Event Bus, StrokeObject schema, Governor, all sensors.
2. **The Rotating Assembly:** Action Piston, Critic Piston, EGR system, Prompt Templates.
3. **The Induction System:** Intake Manifold, Fuel Injector, Token Counter.
4. **The Valvetrain:** Camshaft, Governor, Radiator, Fuel Map.
5. **Built-In Tools:** `read_file`, `write_file`, `list_directory`, `execute_code`, `shell_command`, `web_search`, `web_fetch`.
6. **Mock Fuel Adapter:** For testing without API costs.
7. **Default Tune File:** Fail-safe configuration that runs on any provider.
8. **Type Definitions:** Full type package for the StrokeObject, all interfaces, and all enums.

#### 33.2 Package Does NOT Contain

1. Real Fuel Adapters — the builder provides these for their chosen LLM providers.
2. Chassis code — no UI, no HTTP server, no CLI. The engine is headless.
3. The Dashboard — the Crew Chief's Dashboard is a separate package that mounts on the OBD-II Port.
4. Credentials — the engine never ships with API keys.

#### 33.3 Installation Interface

The chassis mounts the engine through a minimal API:

```
interface DynamoEngine {
  // Ignition
  ignite(goal: string, tune: TuneFile, fuelAdapters: FuelAdapter[]): CycleHandle

  // CycleHandle
  interface CycleHandle {
    onSignal(type: SignalType, handler: (signal: Signal) => void): void
    onComplete(handler: (result: KineticOutput) => void): void
    pause(): void
    resume(): void
    kill(): void
    getStatus(): EngineState
    getTelemetry(): StrokeObject[]
  }

  // KineticOutput — the final deliverable
  interface KineticOutput {
    goal:               string
    is_goal_met:        boolean
    goal_confidence:    number
    output:             unknown          // The actual result
    total_revolutions:  number
    total_cost_usd:     number
    total_tokens:       number
    total_time_ms:      number
    shutdown_reason:    string           // "goal_met" | "governor_cost" | "governor_time" | ...
    stroke_history:     StrokeObject[]   // Full history if telemetry.stroke_history_export is true
  }
}
```

#### 33.4 Chassis Examples

A CLI chassis might look like:

```
const engine = new DynamoEngine();
const handle = engine.ignite("Write a Fibonacci function in Rust", tuneFile, [claudeAdapter]);
handle.onSignal("GOVERNOR_WARNING", sig => console.warn(sig));
handle.onComplete(result => {
  console.log(`Goal met: ${result.is_goal_met}`);
  console.log(`Cost: $${result.total_cost_usd}`);
  console.log(result.output);
});
```

A web API chassis might expose: `POST /api/ignite` → returns a WebSocket URL for telemetry streaming → `GET /api/result/:cycle_id` for the final output.

---

## Part X: Index & Navigation

### Section 34: Volume Index & Reading Order [DRAFT]

#### 34.1 Required Reading Order

1. **Vol.0 §1–§3** — Preface, Vision, Principles. Read first, no exceptions.
2. **Vol.0 §5–§8** — Glossary, Naming, Exhaust Codes, Signals. Learn the language.
3. **Vol.0 §9** — StrokeObject. Memorize this schema.
4. **Vol.0 §10–§13** — Contracts: Cylinder, Tool, Tune File, Fuel. Memorize these interfaces.
5. **Vol.0 §14–§18** — Control Logic: FSM, Firing Order, Governor, Fuel Map, EGR. Understand the timing.
6. **Vol.0 §19–§24** — Performance, Security. Understand the boundaries.
7. **Vol.0 §25–§27** — Dependency Graph. This is the build order. This is law.
8. **Vol.0 §28–§30** — Testing. Know how success is measured before you build.
9. **Vol.0 §31–§33** — Extensibility. Know the bolt pattern for aftermarket parts.
10. **Vol.1** — Begin building.

#### 34.2 Quick Section Lookup

| If you need to know... | Go to... |
|----------------------|----------|
| What a term means | §5 (Glossary) |
| What an error code means | §7 (Exhaust Code Registry) |
| What signal to listen for | §8 (Signal Taxonomy) |
| The shape of the data contract | §9 (StrokeObject) |
| How to build a Piston | §10 (Cylinder Spec) + Vol.2 |
| How to add a tool | §11 (Tool Manifest) + Vol.4 |
| How to configure the engine | §12 (Tune File) |
| How to add an LLM provider | §13 (Fuel Spec) + Vol.1 |
| What state the engine is in | §14 (FSM) |
| What happens inside each state | §15 (Firing Order) |
| What the safety limits are | §16 (Governor) |
| How models are selected | §17 (Fuel Map) |
| How errors become lessons | §18 (EGR) |
| What order to build in | §25 (Dependency Graph) |
| How to test a component | §28–§30 (Testing) |
| How to package the engine | §33 (Crate Engine) |

---

### Section 35: Quick Reference Card [DRAFT]

#### 35.1 The Engine Cycle (One Revolution)

```
IDLE ──ignition──► INTAKE ──gather──► COMPRESSION ──assemble──► POWER ──fire──► EXHAUST
                      ▲                                                           │
                      │                                                    ┌──────┴──────┐
                      │                                                    │              │
                   SCAVENGE ◄──error─────────────────────────────────── (error)      (success)
                      │                                                                   │
                      └── lesson indexed, retry ────────────────────────► KINETIC ──────┐
                                                                           │            │
                                                                    ┌──────┴──────┐    │
                                                                    │              │    │
                                                                (goal met)   (not met) │
                                                                    │              │    │
                                                                    ▼              └────┘
                                                                  IDLE              (next revolution)
```

#### 35.2 The 19 Principles (One-Line Summary)

| # | Principle | One Line |
|---|-----------|----------|
| 1 | Language Agnosticism | Contracts, not implementations. |
| 2 | Provider Agnosticism | Any LLM is fuel. |
| 3 | Error as Fuel (EGR) | Errors are exhaust, not stop signs. |
| 4 | Autonomy by Default | No human gates in default config. |
| 5 | Flywheel Principle | Every rotation makes the engine smarter. |
| 6 | Thermal Awareness | Always know your cost, latency, and tokens. |
| 7 | Fractal Self-Similarity | Every component is a miniature engine. |
| 8 | Interface Over Implementation | The interface is sacred. The implementation is replaceable. |
| 9 | Chassis Independence | The engine does not know its vehicle. |
| 10 | Mechanical Integrity | Build order is load-bearing. |
| 11 | Observable by Default | If it doesn't emit telemetry, it's not finished. |
| 12 | Graceful Degradation | Downshift, don't seize. |
| 13 | Single Source of Truth | Everything flows through the StrokeObject. |
| 14 | Governor Over Hope | Hard limits, not aspirational targets. |
| 15 | Deterministic Traceability | Every decision is traceable. |
| 16 | Composability | Components combine without modification. |
| 17 | Fail-Safe Defaults | Missing config = slow and safe. |
| 18 | No Side Effects Without Camshaft | Pistons propose. Camshaft executes. |
| 19 | Idempotent Checkpoints | Resume without re-executing side effects. |

#### 35.3 Key Schemas (Field Count)

| Schema | Fields | Defined In |
|--------|--------|-----------|
| StrokeObject | 35+ fields across 6 sections | §9 |
| TuneFile | 40+ fields across 8 sections | §12 |
| EGRLesson | 5 fields | §9.2 |
| ProposedAction | 4 fields | §9.2 |
| CriticVerdict | 4 fields | §9.2 |
| FuelRequest | 7 fields | §13.2 |
| FuelResponse | 6 fields | §13.3 |
| Signal | 6 fields | §8.1 |

#### 35.4 Exhaust Code Ranges

| Range | System |
|-------|--------|
| E0xx | Core / Schema / FSM |
| E1xx | Short Block |
| E2xx | Rotating Assembly |
| E3xx | Induction |
| E4xx | Valvetrain & Cooling |
| E5xx | Drivetrain & Telemetry |
| E6xx | Forced Induction |
| E9xx | External / Chassis |

---

*End of Volume 0 — The Blueprint*
*Version 0.2.0-draft*
*Next: Volume 1 — The Short Block*