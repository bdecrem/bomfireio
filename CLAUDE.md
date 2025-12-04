# BOMFIRE

**Turn ideas into atoms.**

BOMFIRE is an AI-powered service that lets users describe what they want to build in plain English, then generates manufacturable specs, beautiful renders, and everything needed to actually make it real.

## The Concept

User describes what they want → AI translates to buildable specs → Beautiful render → CAD/BOM output → (eventually) Buy button

```
"I want a nervous little robot that hides when I get Slack messages"
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  AI + Vendor Constraints Layer                                  │
│  "PCBWay can do: SLA prints up to 200mm, these materials..."   │
│  → Translates dream into BUILDABLE                              │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Beautiful Render (Midjourney / DALL-E / Flux)                  │
│  "Here's what your robot would look like"                       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Actual Specs / CAD                                             │
│  → STL files for shell                                          │
│  → BOM for electronics                                          │
│  → Gerber for PCB (if needed)                                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
                    [ BUY BUTTON ] ← v0.1 stops before this
```

## Manufacturing Partner: PCBWay

We're building against PCBWay's capabilities as our constraint layer:

| Capability        | What we can spec              |
|-------------------|-------------------------------|
| 3D printing       | SLA, SLS, MJF — upload STL    |
| CNC               | Aluminum, steel — upload STEP |
| PCB               | Upload Gerber + BOM           |
| PCB assembly      | They solder it                |
| Sheet metal       | Upload DXF                    |
| Laser cutting     | Acrylic, wood, metal          |
| Injection molding | For later, at scale           |

Spec reference: https://www.pcbway.com/rapid-prototyping/

## Example Products (The Range)

1. **Desk Creature** — 3D printed shell + custom PCB + motors + behavior firmware
2. **Kinetic Sculpture** — CNC brass gears + 3D printed frame, no electronics
3. **LED Art Panel** — Custom-shaped PCB with LEDs + laser-cut diffuser + WiFi
4. **Precision Tool** — CNC machined aluminum bracket, anodized, functional
5. **Smart Wearable** — Tiny shaped PCB + BLE + 3D printed enclosure

## The Hard Part: CAD Generation

Renders are easy (image models). CAD is harder. Options for v0.1:

| Approach                          | Reliability | Flexibility   |
|-----------------------------------|-------------|---------------|
| Parametric templates (recommended)| High        | Medium        |
| OpenSCAD code generation          | Medium      | Medium-High   |
| AI-native CAD (Zoo.dev, etc.)     | Experimental| High          |
| 2D profiles → extrude             | High        | Medium        |

**v0.1 approach:** Parametric templates
- Design 5-10 base creature/object shells in Fusion360/Blender
- Expose parameters (body_width, head_size, ear_style, tail_length...)
- AI picks template + sets parameters based on user prompt
- Output is guaranteed-valid STL

## v0.1 Proof of Concept Scope

1. **Constraint doc** — ingest PCBWay's specs into structured format
2. **3-5 parametric shell templates** — base objects with tunable params
3. **Prompt → params mapping** — AI translates user input to template + values
4. **Render generation** — integrate image model for beauty shots
5. **Output page** — shows render + specs + fake "Buy" button (or real Stripe)

## What We Learn (Without Manufacturing Risk)

- What do people actually want to build?
- Can AI generate manufacturable specs?
- Does the render → reality gap feel acceptable?
- What's the conversion rate?

We can manually fulfill 5-10 orders to test the full loop, then automate.

## Tech Stack (TBD)

- Frontend: Landing page (done), chat interface
- AI Layer: Claude for prompt interpretation, template selection, param generation
- Render: Midjourney/Flux/DALL-E for beauty shots
- CAD: Parametric models with exposed params
- Output: STL, BOM, potentially Gerber files

## Domain

**bomfire.io**
