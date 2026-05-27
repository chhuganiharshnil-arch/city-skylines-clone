<div align="center">
  <h1>🏙️ Cursor City: Precision Dark</h1>
  <p><strong>The ultimate browser-based isometric urban simulation engine.</strong></p>
  <p>
    <i>Build, manage, and expand a bustling megalopolis from the ground up, right in your browser. With a bespoke vanilla JavaScript rendering engine, dynamic economy, and real-time citizen simulation, Cursor City pushes the boundaries of what's possible in a single HTML file.</i>
  </p>
</div>

---

## 🌟 Overview

Welcome to **Cursor City**, a high-fidelity, zero-dependency city-building game heavily inspired by classics like *SimCity* and *Cities: Skylines*. Encapsulated entirely within a single HTML file, it features a custom isometric rendering engine, deep economic simulation, dynamic weather, day/night cycles, and a responsive UI that works flawlessly on both desktop and mobile devices.

## 🏗️ Architecture & Core Systems

Cursor City is built entirely in vanilla HTML, CSS, and JavaScript. To achieve 60FPS isometric rendering and complex simulation without a framework, the codebase relies on several highly optimized core systems.

### 🗺️ Grid Management

The world of Cursor City is built on a robust, dynamic 2D grid system mapped to an isometric projection.

*   **Data Structures:** The city state is maintained primarily through two 2D arrays: `grid` (storing building metadata) and `lvls` (storing building upgrade levels).
*   **Isometric Math:** The engine uses affine transformations to convert Cartesian grid coordinates `(c, r)` to screen space `(x, y)`. The projection is defined by Tile Width (`TW`) and Tile Height (`TH`), which dynamically scale based on the selected camera angle (Classic ISO, Flat, Steep, or Top-down).
*   **Multi-tile Entities:** Buildings range from 1x1 houses to massive 4x4 stadiums and asymmetric wonders. When a multi-tile structure is placed, it claims multiple cells in the `grid` array. However, the root logic and level data are anchored to the top-left coordinate `(rc, rr)`, ensuring rendering order and upgrade logic remain consistent.
*   **Dynamic Expansion:** The grid is not static. Through the "Buy Land" mechanic, the `expandGrid` system dynamically reallocates the 2D arrays, padding rows and columns while smoothly offsetting the camera and existing citizen coordinates to create a seamless expansion of the buildable area.
*   **Z-Sorting & Rendering:** To draw the isometric world correctly, the rendering loop flattens the grid and sorts all tiles by depth (`c + r`). This guarantees that tall buildings correctly occlude structures behind them without needing a complex Z-buffer.

### ⏱️ The Simulation Loop

At the heart of the game is a meticulously tuned `requestAnimationFrame` loop that drives both the visual engine and the underlying simulation logic.

*   **Delta-Time Smoothing:** The loop calculates a clamped `dt` (delta time) to ensure that physics and economy updates remain stable regardless of monitor refresh rates or lag spikes.
*   **Time Dilation:** The simulation respects a `gameSpeed` multiplier (1x, 2x, 4x, 8x), which globally accelerates income generation, building leveling, citizen movement, and the day/night cycle.
*   **Tick-Based Mechanics:** Instead of evaluating everything every frame, expensive operations are staggered using a modulo of the `tick` counter:
    *   **Leveling System:** Periodically, buildings check if they can level up (up to Level 5). Higher-level buildings visually change (taller skyscrapers, more lights) and contribute exponentially more to the economy.
    *   **Entity Spawning:** Citizens are spawned in batches around residential and commercial zones based on population density.
*   **Real-time Ambiance:** The `worldTime` variable drives a 24-hour cycle. As it transitions through dawn, day, dusk, and night, the rendering engine dynamically updates the sky gradient, celestial bodies, building window lights, and street lamps.

### 📊 State Management & Reconciliation

Rather than using a heavy reactive framework, Cursor City employs a deterministic "recalculation" pattern to manage the complex web of city statistics.

*   **The `recalc()` Engine:** Whenever the grid state changes (building placed, building destroyed, building levels up, land purchased), the `recalc()` function is triggered.
*   **Derived State:** `recalc()` iterates over the entire grid, tracking unique buildings using a `Set`. It tallies base values from the `TD` (Tool Dictionary) configuration, multiplying them by the building's current level. It aggregates:
    *   Total Population
    *   Raw Income per second
    *   Happiness (driven by Parks/Hospitals, penalized by Factories/Nuclear plants)
    *   Tourist capacity
    *   Wonder Multipliers (e.g., placing the Eiffel Tower applies a global multiplier to all income).
*   **DOM Synchronization:** Once the new state is derived, `recalc()` manually updates the text content and styling of the relevant DOM elements in both the desktop HUD and mobile overlay. This ensures the UI is always perfectly in sync with the underlying data model without the overhead of Virtual DOM diffing.
*   **Difficulty Scaling:** State initialization is routed through an `applyDifficulty` function. Hard mode deeply mutates the `TD` dictionary, modifying base costs, income rates, and land prices to drastically shift the economic balance and challenge the player.

## 🎨 Visuals & Rendering Tricks

*   **Canvas Compositing:** Backgrounds, UI, and the main isometric view are separated. A dedicated transparent `weather-canvas` overlays the city to handle rain particles and fog independently of the main city render.
*   **Procedural Planet:** The main menu features a procedurally generated, rotating Earth using layered trigonometric noise functions, custom palette mapping, and simulated atmospheric scattering—all rendered pixel-by-pixel on a `<canvas>`.
*   **Dynamic Lighting:** At night, rendering paths switch colors. The engine darkens base textures and draws semi-transparent additive rectangles over windows, synchronized with sine waves offset by the building's row and column to create a twinkling, living city effect.

---
*Welcome to Cursor City. May your roads be efficient and your treasury full.*