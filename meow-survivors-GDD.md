# 🐱 Meow Survivors — Game Design Document

## Overview

| | |
|---|---|
| **Game Name** | Meow Survivors |
| **Genre** | Top-down survival |
| **Platform** | Web (single HTML file, no frameworks) |
| **Tech Stack** | HTML, CSS, vanilla JavaScript |
| **Target Session Length** | ~5 minutes |
| **Inspiration** | Library Survivors (the-librarian-game.vercel.app) |

**One-line pitch:**  
You're a cat owner trying to survive the night. Your cat keeps knocking things off surfaces. Pick them up before the chaos takes over.

---

## Core Loop

```
Cat knocks item off surface
→ Item appears on floor
→ Chaos Bar increases
→ Player walks to item (auto-pickup on overlap)
→ Player walks to shelf (auto-place on overlap)
→ Chaos Bar decreases
→ Repeat until 5 minutes pass (win) or Chaos Bar hits 100% (lose)
```

---

## Game World

### Map
- Single room: **The Apartment**
- Top-down view, fixed camera (no scrolling)
- Size: 800 x 600px canvas
- Background: dark apartment at night, lofi vibe

### Map Elements

| Element | Type | Description |
|---|---|---|
| **Floor** | Walkable | Player and cat move freely here |
| **Shelf / Table** | Surface + Drop Zone | Items sit here initially; player returns items here |
| **Walls** | Collidable | Player and cat bounce off edges |

### Surfaces (item spawn points & return zones)
- 1x bookshelf (left side)
- 1x kitchen counter (top)
- 1x coffee table (center-right)

Each surface is both where items start AND where the player returns them (same zone = drop zone).

---

## Characters

### Player — "The Human"

| Property | Value |
|---|---|
| Shape (MVP) | Rectangle, ~24x32px |
| Color (MVP) | Light blue |
| Speed | 200px/s |
| Controls | WASD |
| Pickup | Automatic on overlap with floor item |
| Drop | Automatic on overlap with correct surface while carrying item |
| Carry limit | 1 item at a time |

**States:**
- `idle` — standing still
- `moving` — walking
- `carrying` — holding an item (visual indicator: item sprite above player)

---

### Cat — "The Menace"

| Property | Value |
|---|---|
| Shape (MVP) | Rectangle, ~20x20px |
| Color (MVP) | Orange |
| Speed | 120px/s (increases over time) |
| Behavior | Autonomous roaming |

**Cat AI (simple):**
1. Pick a random target position on the map
2. Move toward it
3. On arrival, pick a new random target
4. If cat overlaps with a surface that has an item → knock the item off (item moves to floor)
5. After knocking, brief pause (0.5s) then resume roaming

**Difficulty scaling:**
- 0–2 min: cat speed x1.0
- 2–4 min: cat speed x1.3
- 4–5 min: cat speed x1.6

---

## Items

### Item Types (MVP: all behave identically, only sprite differs)

| Item | Sprite (MVP) | Rests On |
|---|---|---|
| Water Glass | Cyan rectangle | Kitchen counter |
| Book | Brown rectangle | Bookshelf |
| Phone | Dark rectangle | Coffee table |

### Item States
- `on_surface` — sitting on its surface, not contributing to chaos
- `on_floor` — knocked off, contributing to chaos
- `carried` — held by player, not contributing to chaos

### Item Rules
- Each surface holds 1 item (MVP)
- When knocked off, item appears just below/beside its surface
- Player can only carry 1 item at a time
- Player must return item to **its original surface** (wrong surface = nothing happens)

---

## Chaos Bar

| Property | Value |
|---|---|
| Position | Top of screen, full width |
| Min | 0% |
| Max | 100% |
| Color | Gradient: green → yellow → red |
| Label | "CHAOS" with a 🐾 icon |

**Chaos calculation:**
```
Chaos % = (number of items on floor / total items) * 100
```
- 3 items total (MVP)
- 1 item on floor = 33% chaos
- 2 items on floor = 66% chaos  
- 3 items on floor = 100% → Game Over

> Note: Chaos bar updates in real time, not gradually. It reflects current floor state instantly.

---

## Timer

| Property | Value |
|---|---|
| Position | Top right corner |
| Duration | 5:00 minutes |
| Direction | Counts down |
| Format | `MM:SS` |

Timer starts immediately when game loads. No countdown intro for MVP.

---

## Game States

### 1. Playing
- Timer counting down
- Cat roaming
- Player moving
- Chaos bar updating

### 2. Game Over — Cat Wins
- Triggered when: Chaos Bar = 100%
- Screen: dark overlay
- Text: **"Cat wins. As always."**
- Subtext: "Press R to try again"
- Cat sprite does a little spin (stretch goal)

### 3. Win — You Survived
- Triggered when: Timer reaches 0:00
- Screen: warm overlay
- Text: **"You survived the night."**
- Subtext: "5 minutes of chaos. Impressive. Press R to play again"

### 4. Restart
- Press `R` on either end screen
- Resets: timer, chaos bar, all items to surfaces, cat position, player position

---

## UI Layout

```
┌─────────────────────────────────────────┐
│  🐾 CHAOS [████████░░░░░░░░░░]    04:23 │  ← HUD bar
├─────────────────────────────────────────┤
│                                         │
│   [BOOKSHELF]          [COUNTER]        │
│                                         │
│         · book on floor                 │
│                                         │
│              [PLAYER]                   │
│                        [CAT]            │
│                                         │
│         [COFFEE TABLE]                  │
│                                         │
└─────────────────────────────────────────┘
```

---

## Visual Style

- **Art style:** Simple geometric shapes for MVP, pixel art as stretch goal
- **Color palette:** Dark/muted apartment background, colorful items for visibility
- **Font:** Monospace or pixel font for HUD
- **Mood:** Cozy but chaotic. 3AM apartment energy.

### MVP Color Reference
| Element | Color |
|---|---|
| Background | `#1a1a2e` (dark navy) |
| Floor | `#16213e` |
| Surfaces | `#e94560` (warm red) |
| Player | `#0f9b8e` (teal) |
| Cat | `#f5a623` (orange) |
| Water Glass | `#7ec8e3` (light blue) |
| Book | `#8b6553` (brown) |
| Phone | `#444` (dark gray) |
| Chaos Bar fill | `#ff4444` → `#ffaa00` → `#44ff44` (inverted) |

---

## Audio (Stretch Goal — not MVP)

| Sound | Trigger |
|---|---|
| Soft thud | Item knocked off surface |
| Pick up chime | Player picks up item |
| Place chime | Player places item back |
| Meow | Cat knocks something off |
| Ambient | Lo-fi loop in background |

---

## Development Phases

### Phase 1 — MVP (start here)
- [ ] HTML canvas setup, game loop (requestAnimationFrame)
- [ ] Player movement (WASD + boundary collision)
- [ ] Cat random roaming + boundary collision
- [ ] 1 surface + 1 item (knock off + return mechanic)
- [ ] Chaos bar (reflects item on floor state)
- [ ] Timer (5 min countdown)
- [ ] Game over screen
- [ ] Win screen
- [ ] Restart (R key)

### Phase 2 — Polish
- [ ] 3 surfaces + 3 items
- [ ] Cat speed scaling over time
- [ ] Carrying visual (item floats above player)
- [ ] Color + basic visual polish
- [ ] "Wrong surface" feedback

### Phase 3 — Stretch Goals
- [ ] Pixel art sprites
- [ ] Second cat (harder mode)
- [ ] Sound effects
- [ ] Mobile touch controls
- [ ] itch.io deploy

---

## Claude Code Prompt — Phase 1 Kickoff

Use this as your first prompt in Claude Code:

```
I want to build a top-down web game called "Meow Survivors". 
Please create a single index.html file with vanilla JavaScript and no external libraries.

Phase 1 requirements:
- 800x600 HTML canvas
- Player (teal rectangle 24x32) moves with WASD, stays within canvas bounds
- Cat (orange rectangle 20x20) roams randomly: picks a random point, moves to it at 120px/s, picks a new point on arrival
- 1 surface (red rectangle, top-left area) with 1 item (brown rectangle = book) sitting on it
- When cat overlaps the surface, the item gets knocked to the floor (random position near surface)
- Player auto-picks up item on overlap (if not already carrying something)
- Player auto-places item back on surface on overlap (if carrying item)
- Chaos bar at top: 0% when item is on surface, 100% when item is on floor
- If chaos hits 100% for more than 3 seconds → game over screen: "Cat wins. As always."
- 5:00 countdown timer top-right. Reaches 0 → win screen: "You survived the night."
- Press R to restart

Use requestAnimationFrame for the game loop. Track delta time for frame-rate independent movement.
```
