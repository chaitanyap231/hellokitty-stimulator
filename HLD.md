# High-Level Design (HLD)
**Project:** Hello Kitty Cozy Café & Room Simulator  

## 1. System Architecture Overview
The application follows a **client-side, single-page monolithic architecture** encapsulated in a single HTML5 file (`kitty_cozy_cafe.html` / `index.html`). All presentation, procedural vector graphics, synthesized audio, and game state logic execute directly in the browser's main thread without backend servers or external build pipelines.

## 2. Architectural Diagram

    +-------------------------------------------------------------------+
    |                        Browser Viewport (UI)                      |
    |  +-------------------+  +-------------------+  +---------------+  |
    |  |  Room & Window    |  |  Interactive SVG  |  | Bakery & HUD  |  |
    |  |  (CSS Variables)  |  |  Character & Pets |  | Controls      |  |
    |  +---------+---------+  +---------+---------+  +-------+-------+  |
    +------------|----------------------|--------------------|----------+
                 |                      |                    |
                 v                      v                    v
    +-------------------------------------------------------------------+
    |                   Core Game Engine (Vanilla JS)                   |
    |  +-------------------+  +-------------------+  +---------------+  |
    |  | Centralized State |  | Guest AI & Order  |  | 3-Step Baking |  |
    |  | Store (gameState) |  | Fulfillment Loop  |  | State Machine |  |
    |  +---------+---------+  +---------+---------+  +-------+-------+  |
    +------------|----------------------|--------------------|----------+
                 |                      |                    |
                 v                      v                    v
    +-------------------------------------------------------------------+
    |                     Browser Native Web APIs                       |
    |  +-------------------+  +-------------------+  +---------------+  |
    |  | Web Audio API     |  | Pointer & Drag    |  | HTML5 Canvas  |  |
    |  | (Music Box & SFX) |  | Event System      |  | (PNG Export)  |  |
    |  +-------------------+  +-------------------+  +---------------+  |
    +-------------------------------------------------------------------+

## 3. Core Subsystems
1. **Presentation & Theme Engine (CSS3 + SVG):**
   - Uses CSS custom properties (`--bg-wall`, `--accent`, `--trim`) to switch instantaneously between four aesthetic themes (*Strawberry Milk*, *Matcha Mint*, *Lavender Dream*, *Sakura Tea House*).
   - Renders Kitty, visiting guests, and room props using layered inline `<svg>` elements so clothing, accessories, and facial expressions toggle cleanly via DOM classes/attributes.
2. **Simulation & Mini-Game Controller (JavaScript):**
   - Manages game progression metrics (`coins`, `friendship`, `level`), bakery treat inventory, guest arrival timers, plant growth stages, and the 3-step baking modal workflow.
3. **Unified Input & Drag-and-Drop Subsystem:**
   - Handles both HTML5 Drag-and-Drop / Pointer events and click-to-select fallback interactions so players on touchscreens or trackpads can serve treats and rub Kitty effortlessly.
4. **Procedural Audio Synthesizer (Web Audio API):**
   - Generates chime effects (petting, serving, harvesting, coin collection) and a looping music-box lullaby using `OscillatorNode` and `GainNode` envelopes—eliminating external `.mp3`/`.wav` dependencies.
5. **Polaroid Snapshot Pipeline (HTML5 Canvas):**
   - Serializes the active SVG character and room palette into a rasterized `<canvas>` frame with a decorative Polaroid border and triggers a client-side Blob download.

## 4. Key Design Decisions
- **Inline SVG over Raster Sprites:** Guarantees crisp scaling on Retina/4K displays and enables real-time recoloring and outfit layering without sprite-sheet bloat.
- **Synthesized Audio over Audio Files:** Prevents broken asset links when hosted on static platforms like GitHub Pages and keeps total bundle size minimal.