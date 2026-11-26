# Low-Level Design (LLD)
**Project:** Hello Kitty Cozy Café & Room Simulator  

## 1. Data Model (`gameState`)
The application maintains a single source of truth in memory to drive UI updates, inventory counts, and customization layers:

    const gameState = {
      coins: 50,
      friendship: 0,
      level: 1,
      theme: 'strawberry',          // 'strawberry' | 'matcha' | 'lavender' | 'sakura'
      timeOfDay: 'morning',         // 'morning' | 'sunset' | 'night'
      outfit: {
        bow: 'classic-red',
        dress: 'pink-overalls',
        accessory: 'none'
      },
      inventory: {
        shortcake: 2,
        macaron: 2,
        latte: 2,
        donut: 1
      },
      guest: {
        active: true,
        type: 'bunny',              // 'bunny' | 'bear' | 'puppy' | 'frog'
        requestedTreat: 'shortcake'
      },
      plant: {
        stage: 0,                   // 0: seed, 1: sprout, 2: bloom, 3: ripe
        watered: false
      },
      baking: {
        step: 0,                    // 0: inactive, 1: mix, 2: frost, 3: garnish
        progress: 0,
        targetTreat: 'shortcake'
      },
      audioEnabled: false
    };

## 2. Module & Function Specifications

### A. Character & Petting Module
- `handlePetMove(event)`: Tracks pointer movement across `#kitty-head`. Throttles particle spawning (`spawnFloatingParticle('❤️')`), increments `gameState.friendship`, triggers the happy eye SVG group (`#eyes-happy`), and plays a high-pitched chime.
- `setKittyExpression(state)`: Toggles visibility between `#eyes-normal`, `#eyes-happy`, and `#eyes-sleepy`, and manages idle breathing/ear-wiggle CSS animation classes.

### B. Café Order & Drag-and-Drop Module
- `spawnGuest()`: Selects a random animal archetype and a treat from the menu, renders the guest SVG at the café counter, and displays the order speech bubble.
- `handleTreatDrop(target, treatId)`:
  - If `target === 'guest'` and `treatId === gameState.guest.requestedTreat`: decrements `inventory[treatId]`, adds `+15` Coins and `+10` Friendship, triggers celebration particles, and schedules the next guest.
  - If `target === 'kitty'`: feeds Kitty directly for `+15` Friendship XP and a chewing/happy animation.

### C. 3-Step Baking Mini-Game State Machine
- `startBaking(treatId)`: Opens the baking overlay modal and initializes `step = 1` (Mixing).
- `advanceBakingStep()`:
  - **Step 1 (Mix):** Requires repeated clicks/stirs until `progress >= 100%`.
  - **Step 2 (Frost):** Swirls pastel cream onto the base pastry.
  - **Step 3 (Garnish):** Places final strawberry/sparkle topping, increments `inventory[targetTreat] += 2`, awards `+10` Coins, and resets modal state.

### D. Environment & Wardrobe Controllers
- `applyTheme(themeName)`: Updates `data-theme` on `document.documentElement` to swap CSS custom properties.
- `equipItem(category, itemId)`: Shows the matching `<g>` layer inside `#kitty-svg` while hiding sibling layers in that category.
- `interactPlant()`: Advances `plant.stage` when watered; at `stage === 3`, harvests strawberries for `+20` Coins and resets to `stage = 0`.

## 3. Audio & Canvas Export Pipelines
- **Web Audio Sequencer (`playNote(freq, duration, type)`):** Instantiates a short-lived `OscillatorNode` (`sine`/`triangle`) routed through an exponential decay `GainNode` to prevent audio clipping during rapid interactions.
- **Polaroid Generator (`capturePolaroid()`):**
  1. Draws a warm cream card background (`400x480px`) onto an offscreen `<canvas>`.
  2. Serializes `#kitty-svg` via `XMLSerializer` into a Base64 SVG `Image` and draws it centered inside the frame.
  3. Renders decorative stickers, current level/friendship caption text, and triggers `canvas.toDataURL('image/png')` download.