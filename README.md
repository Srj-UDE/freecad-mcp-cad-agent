# Agentic AI-to-CAD Integration via Model Context Protocol (MCP)

A local, deterministic AI-to-CAD integration pipeline connecting agentic LLM clients (**Google Antigravity** and **Claude desktop**) to **FreeCAD's Python B-Rep kernel (OpenCASCADE)** via the **Model Context Protocol (MCP)**.

Instead of generating static, uneditable 3D meshes, this workflow orchestrates stateful tool calls over a local RPC bridge (`127.0.0.1`) to construct true parametric solids (`.FCStd` / `.STEP`), execute multi-component assembly alignment, perform iterative interface refinements, and run automated geometric validation (`Shape.isValid()`, collision, and volume checks).

---

## System Architecture

```text
┌───────────────────────────┐      MCP (stdio / JSON-RPC)      ┌──────────────────────────┐
│   Agentic LLM Client      │ ───────────────────────────────► │     freecad-mcp          │
│ (Antigravity / Claude)    │ ◄─────────────────────────────── │   (uvx Python Bridge)    │
└───────────────────────────┘      Tool Schemas & Viewport     └────────────┬─────────────┘
              │                    Visual Feedback (PNG)                    │
              ▼                                                             │ Localhost RPC
┌───────────────────────────┐                                               │ (127.0.0.1:9875)
│  Governance & Guardrails  │                                               ▼
│ • GEMINI.md Rules         │                                  ┌──────────────────────────┐
│ • Eager Schema Loading    │                                  │   FreeCAD B-Rep Kernel   │
│ • HITL Execution Review   │                                  │ (OpenCASCADE / Python)   │
└───────────────────────────┘                                  └──────────────────────────┘

```
---

## Key AI Systems & Integration Patterns


- Stateful Multi-Stage Tool Chaining: Moves sequentially from parametric part generation (EV_CoolingPlate), to multi-component assembly (EV_Battery_Integration), to iterative interface refinement (attaching external coolant piping onto existing port bosses) while preserving prior solid states.

- Guardrails & Deterministic Execution: Uses workspace instruction rules (`config/GEMINI.md`), eager MCP tool-schema loading, and exact analytical coordinate constraints to prevent tool-selection drift and geometric hallucinations.

- Automated Output Verification: Enforces programmatic post-execution assertions (`Shape.isValid()`, zero-collision checks, and volume verification at ~2345.74 cm³) alongside visual isometric feedback.

- Human-in-the-Loop (HITL) & Local Sandboxing: Every generated Python geometry call requires explicit user approval before execution, and the RPC bridge binds strictly to `127.0.0.1` so proprietary CAD data remains local.

---

## Demo Walkthrough
(Drag and drop your .mp4 screen recording here directly in the GitHub web editor to embed an auto-playing video.)


- Stage 1: Parametric EV Battery Cooling Plate (EV_CoolingPlate)
```
Geometry & Specs: Real-scale 480.0 × 300.0 × 24.0 mm Aluminum 6061-T6 base plate with 4 corner mounting holes (Ø16.5 mm), 12 mm corner fillets, and coaxial Ø18.0 mm OD / Ø12.0 mm ID inlet and outlet bosses.

Fluid Circuit: Continuous 15-pass G1-smooth serpentine channel swept along the midplane (Z = 12.0 mm) and exposed via a centered 360.0 × 240.0 × 9.0 mm recessed battery contact pocket.
```
Prompt & Models: prompts/01_cooling_plate_prompt.md | models/EV_CoolingPlate.step

- Stage 2: 12-Cell Prismatic Battery Module Integration (EV_Battery_Integration)
```
Multi-Component Assembly: Queries and references EV_Cooling_Plate_t1 to construct both exploded and seated integration views, aligning the base cooling plate (Z = 0 mm), a translucent 2.0 mm dielectric thermal interface pad (Z_exploded = 55.0 mm), and a 12-cell prismatic battery module (Z_exploded = 90.0 mm) with alternating polarity terminals and 11 copper series busbars.
```
Prompt & Models: prompts/02_battery_integration_prompt.md | models/EV_Battery_Integration.step

- Stage 3: Iterative Interface Refinement (External Coolant Piping)
```
Multi-Turn Assembly Modification: Queries the assembled model state to attach external red inlet and outlet coolant piping directly onto the cooling plate port bosses (Ø18.0 mm OD) without disturbing the thermal pad or battery cell stack.
```
Prompt: prompts/03_coolant_pipe_integration_prompt.md

---
## Folder structure
```text
freecad-mcp-cad-agent/
├── assets/
│   ├── 01_cooling_plate_iso.png
│   └── 02_battery_integration_exploded.png
├── config/
│   ├── mcp_config.json                        # Sanitized MCP server configuration
│   └── GEMINI.md                              # Workspace & tool-calling guardrails
├── models/
│   ├── EV_CoolingPlate.FCStd              # Native FreeCAD parametric model (Stage 1)
│   ├── EV_CoolingPlate.step               # Exported B-Rep solid (STEP AP214)
│   ├── EV_Battery_Integration.FCStd        # Native FreeCAD assembly model (Stages 2–3)
│   └── EV_Battery_Integration.step         # Exported assembly B-Rep solid (STEP AP214)
├── prompts/
│   ├── 01_cooling_plate_prompt.md             # Stage 1 geometric specification prompt
│   ├── 02_battery_integration_prompt.md       # Stage 2 multi-component assembly prompt
│   └── 03_coolant_pipe_integration_prompt.md # Stage 3 iterative piping refinement prompt
└── README.md
```
---

## Quickstart (Reproducing Locally)

Prerequisites:

- Install FreeCAD 1.0+ and the freecad-mcp workbench addon.

- Install Python and uv (uvx is used to run freecad-mcp in an isolated environment).

- Configure Your MCP Client:

- Copy config/mcp_config.json into your MCP client configuration file (~/.gemini/config/mcp_config.json for Google Antigravity, or claude_desktop_config.json for Claude Desktop, omit "eager": true when using Claude Desktop).

- Start the Local RPC Server:

- Open FreeCAD, switch the workbench selector to MCP Addon, and click Start RPC Server (keep remote network access disabled so it listens only on `127.0.0.1`).

- Execute the Pipeline:

- Place `config/GEMINI.md` in your active project folder and run the prompts in prompts/ sequentially.
