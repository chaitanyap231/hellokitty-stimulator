# Product Requirements Document (PRD)
**Project:** Hello Kitty Cozy Café & Room Simulator  
**Version:** 1.0  
**Status:** Complete  

## 1. Product Overview
Hello Kitty Cozy Café & Room Simulator is a browser-based, cozy life-simulation and café management mini-game. Players care for Kitty, customize her outfits and café decor, bake pastries through a multi-step mini-game, serve visiting animal friends, and capture Polaroid snapshots—all inside a single, zero-dependency HTML5 web application.

## 2. Target Audience
- **Casual & Cozy Gamers:** Players who enjoy low-stress, pastel-themed room decorators, virtual pets, and café simulators.
- **Web & Mobile Users:** Players looking for instant-load browser games that work seamlessly on both desktop (mouse) and mobile/tablet (touch) without installations.

## 3. Core User Stories
- **Virtual Pet Care:** As a player, I want to pet or rub Kitty's head and feed her treats so I can increase our Friendship XP and see cute animated reactions.
- **Café Order Fulfillment:** As a player, I want visiting animal friends (Bunny, Bear, Puppy, Frog) to request specific treats that I can drag-and-drop (or tap) to serve in exchange for Coins.
- **Baking Mini-Game:** As a player, I want to bake fresh treats through an interactive 3-step process (mix, frost, garnish) so I can restock my bakery counter and earn bonus rewards.
- **Customization & Dress-Up:** As a player, I want to swap Kitty's bows, outfits, and accessories, and switch between 4 room color themes (*Strawberry Milk*, *Matcha Mint*, *Lavender Dream*, *Sakura Tea House*).
- **Interactive Environment & Photo Mode:** As a player, I want to cycle day/sunset/night lighting through the window, water and harvest a windowsill strawberry plant, toggle cozy music-box audio, and download a Polaroid PNG of my setup.

## 4. Functional Requirements
| ID | Requirement | Description |
| :--- | :--- | :--- |
| **FR-1** | **Character Interaction** | Pointer down/move events over Kitty's SVG head trigger headpat particle effects (hearts/sparkles), happy facial expressions, and Friendship XP increments. |
| **FR-2** | **Guest Queue & Serving** | Animal guests spawn periodically with a requested treat bubble; dragging or tapping a matching inventory item fulfills the order and awards Coins. |
| **FR-3** | **3-Step Baking Loop** | Players complete three sequential interactive stages (Batter Mixing, Frosting Swirl, Topping Placement) to generate new bakery stock. |
| **FR-4** | **Live Wardrobe & Themes** | Selecting a bow, outfit, accessory, or room theme updates the SVG layers and CSS theme variables immediately without page reload. |
| **FR-5** | **Environment Props** | Clicking the window toggles time-of-day sky gradients; clicking the strawberry pot progresses plant growth stages until harvestable. |
| **FR-6** | **Polaroid Export** | Clicking the camera button composites the current room and character state onto an HTML5 Canvas and triggers a `.png` file download. |

## 5. Non-Functional Requirements
- **Zero External Dependencies:** Runs natively in modern browsers with embedded CSS, SVG, and Vanilla JavaScript (no external asset CDNs required).
- **Cross-Device Input Support:** Supports unified mouse and touch interactions for rubbing, drag-and-drop serving, and mini-game controls.
- **Performance:** Maintains smooth 60 FPS CSS/SVG keyframe animations and responsive audio feedback via the Web Audio API.