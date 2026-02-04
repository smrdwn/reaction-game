# Reaction Timer — State-Driven Demo (Three.js)

A portfolio-grade **reaction timer game** built as a single-page web app with **explicit game states**, **high-resolution timing** (`performance.now()`), and **Three.js 3D visuals** that reflect each state (wait / go / error / result).  
The project also tracks **Attempts**, **Best Time**, and **Average Time** for the current session.

---

## Features

- **Accurate timing**  
  Measures reaction time in milliseconds using `performance.now()`.

- **Explicit state machine**  
  `idle → waiting → active → result` (or `error`) with valid transitions only.

- **Randomized delay (2–5s)**  
  Each round waits a hidden random time before showing **GO**.

- **Early click detection**  
  Clicking or pressing a key during `waiting` triggers **Too soon!** and resets cleanly.

- **Consistent inputs**  
  Click/tap the main card, or press **Space** / **Enter**.

- **Session statistics**  
  Tracks:
  - Attempts
  - Best Time
  - Average Time

- **Three.js visual feedback**  
  Lightweight 3D scene where color, lighting, and motion reflect the current game state:
  - Red = waiting
  - Green = active (GO)
  - Orange = error
  - Blue = result
  - Neutral = idle

- **Reduced motion support**  
  Respects `prefers-reduced-motion`.

- **WebGL fallback**  
  If WebGL fails to initialize, the game still functions with a clear fallback message.

---

## How to Run

### Option A: Open directly
1. Download or clone the project.
2. Ensure `index.html` is present.
3. Double-click `index.html` to open it in your browser.

### Option B: Use a local server (recommended)
Because Three.js is loaded as an ES module, a local server is the most reliable option.

Examples:
- **VS Code**: Install *Live Server* → right-click `index.html` → *Open with Live Server*
- **Node**:  
  ```bash
  npx serve
