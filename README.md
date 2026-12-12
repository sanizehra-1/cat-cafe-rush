# Cat Cafe Rush — Deluxe Edition

![Cat Cafe Rush Gameplay](assets/gameplay.png)

A single-file, pixel-art cozy café simulation game built in HTML5 Canvas, vanilla JavaScript, and Web Audio.

**[Play Live Demo]([https://sanizehra-1.github.io/cat-cafe-rush/](https://sanizehra-1.github.io/cat-cafe-rush/](https://sanizehra-1.github.io/cat-cafe-rush/))**

## Origin & Vibe (CBTL Karachi)
This project started during a coding session at **The Coffee Bean & Tea Leaf (CBTL) in Karachi**—with handwritten notes, an iced drink on the table, and a lot of vibecoding. The warm lighting, layered wood/stone counter feel, menu boards, and cozy café rhythm all borrow from that real-world atmosphere, mixed with pixel-art cat breeds and arcade mini-games.

![Vibecoding session at CBTL Karachi](assets/cbtl-session.jpeg)

## Features
- **Layered Pixel Engine (`320x176` locked canvas):** Pre-baked background, counter, and frame layers with crisp integer scaling, custom 3×5 bitmap font, lamp flicker, day-to-dusk lighting, and optional rain.
- **One-Button Mini-Games:**
  - **Espresso / Doppio:** Timing-based pressure needle (2 shots on doppio orders).
  - **Latte Art:** Hold-and-release pouring with cup sizes and art payoffs.
  - **Pastry Grab:** Conveyor-belt tongs timing game.
  - **Boba Shaker:** Tap-to-bounce mixing meter with spill penalties.
- **Cat Customers & Peekaboo Kittens:** Regulars, VIPs, sleepy cats (boop to wake), critics, combo orders, **Purr Time** multipliers, and peeking kittens hidden around the café.
- **Procedural Audio:** Web Audio API sound effects plus a looping lo-fi chiptune track (toggleable with `M`).
- **Progression & Persistence:** Multi-day runs, tip goals, star ratings, end-of-day upgrades, and `localStorage` best-run saving.

## Controls
- **Space / Click / Action button:** Interact, boop sleepy cats, trigger mini-game actions
- **Hold:** Pour latte art
- **Click peeking kittens:** Bonus tips, patience boost, and purr meter progress
- **P / Esc:** Pause · **M:** Toggle music · **1–3:** Buy upgrades on summary screen
