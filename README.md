<div align="center">

# 🎯 Marvel Rivals Ue5 External Bounding Box Lenomir — Game Enhancer for Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://jojojotb.github.io/marvel-rivals-ue5-external-bounding-box-lenomir/)

[![ps-core](https://img.shields.io/badge/Ps--Core-5.1%2B_%2F_7%2B-f97316?style=plastic&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/Downloads-1795-fb923c?style=plastic&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/Rate-4.5%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![system](https://img.shields.io/badge/System-Windows_10_%2F_11-ea580c?style=plastic&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Maintained-2ea44f?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>TRON</strong>:&nbsp;<code>TUTALBrFXHZZqDkNZaNirVpWtuqMHNuhdj</code> | <strong>ETH</strong>:&nbsp;<code>0x949cf796dF42ea64196fD24E43c5abea2eD91195</code> | <strong>BTC</strong>:&nbsp;<code>12qrgsnLNG1YpAsW2tCrQXFeEbUjkgs5P8</code></p>
</div>

</div>

---

Marvel Rivals Ue5 External Bounding Box Lenomir is a focused external overlay built for players who want cleaner reads and faster decisions in the middle of a fight. It renders bounding box information over targets in real time, giving you instant visual confirmation of hero positions without touching the game's core files or mechanics. Everything runs as lightweight external assistance, so the overlay stays out of your way while feeding you the info that matters. This is gameplay assistance and information display, nothing more—no unrelated overhauls, no gameplay rewrites, just sharper awareness when the match heats up.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **External bounding box overlay** draws a tight box around every visible enemy hero, rendered outside the game process so the overlay stays clean and doesn't touch game memory for rendering.
- **Hero identification at a glance** labels each tracked target so you know exactly who you're looking at before you commit to a fight.
- **Distance readout** shows how far each target is, letting you judge engagement range and disengage timing without guessing.
- **Visibility-aware tracking** only boxes targets you can actually see, cutting noise and keeping the overlay focused on what matters in the moment.
- **Team and role coloring** separates opponents by color so you can parse a crowded teamfight in a split second.
- **Configurable overlay** lets you tune box thickness, color, label size, and toggle individual elements to match your setup.
- **Lightweight footprint** keeps the external process lean, so the overlay runs smoothly alongside the game without dragging on frame rate.
- **Hotkey control** toggles the overlay on and off instantly, so you can pull it up or drop it without alt-tabbing or digging through menus.

## How It Works

It reads the game's rendered frame data and translates it into a lightweight overlay, so you see what matters without touching the game itself. The external bounding box layer tracks hero hitboxes in real time and draws clean, color-coded boxes around enemy targets — no engine hooks, no injected DLLs, no gameplay files modified.

At its core, the tool captures screen output through a separate process, runs it through a fast detection pipeline tuned for Marvel Rivals' UE5 rendering, and maps detected targets back to screen space. The result is a stable box overlay that follows movement, strafing, and verticality without lag or jitter.

Information overlays stay minimal and readable: distance readouts, target highlighting, and on-screen indicators for priority threats. Everything renders on a transparent top layer, so your HUD, ability cooldowns, and map awareness stay untouched.

- **Real-time tracking** — boxes lock onto moving heroes and hold through dashes, jumps, and camera swings.
- **Color-coded targeting** — enemies, priority picks, and out-of-range targets are visually distinct at a glance.
- **Distance and position cues** — know how close a threat is before it's on top of you.
- **Zero game modification** — purely external, reads what's on screen and nothing else.
- **Low overhead** — the detection loop is tuned to stay light on CPU and GPU, keeping your framerate where it belongs.

It's built to inform, not to play for you — the decisions, aim, and timing are still yours.

## Modules and Settings

### Overlay Renderer Module
This module is the visual engine of marvel-rivals-ue5-external-bounding-box-lenomir, responsible for projecting Unreal Engine 5 world coordinates into bounding boxes drawn outside the game process so the outlines appear over the normal view.
- A master overlay switch enables or disables all box rendering without closing the tool.
- A tracking toggle decides whether boxes re-anchor every frame or stay pinned where an actor was last detected.
- An overlay render mode option lets the user keep the box layer separate from auxiliary layers such as arrows and text.

### Actor Filter Module
This module controls which detected actors are eligible for boxing, keeping the screen limited to the hero, deployable and object categories the user actually wants to track.
- Per-class toggles let the user include or exclude playable heroes, summons, deployables and other world objects individually.
- A filter search or grouping control helps locate a specific actor entry quickly when many classes are listed.
- A filter-preset action stores the current selection for reuse across sessions and lineups.

### Color and Team Logic Module
This module assigns box colors so allies, enemies and occluded actors read differently at a glance, feeding directly into the overlay renderer's output.
- A coloring mode selector switches between team-affiliation coloring and visibility-state coloring.
- A palette editor assigns distinct colors to each team or state so the scheme matches personal preference.
- A priority rule option resolves conflicts when an actor qualifies for more than one color category.

### Indicator Module
This module adds distance and directional context to each box, extending awareness beyond actors currently inside the camera frame.
- A distance readout toggle attaches a range value to each box, with a unit display selector to match the user's preferred measurement.
- An off-screen arrow layer can be enabled independently of the box layer, pointing toward tracked actors outside the viewport.
- An indicator range setting limits how far indicators appear, keeping the screen free of distant noise.

### Box Styling Module
This module shapes how each bounding box looks, letting the user trade visual weight against legibility over a busy background.
- Thickness, corner rounding, outline padding and opacity controls adjust the outline's visual weight.
- A scale setting controls how tightly the box hugs the actor model versus how much margin it includes.
- A preview-feedback behavior applies style changes immediately so the user can judge readability in context.

### Readout and Layout Module
This module places text and layout elements associated with each box, keeping contextual information attached to the outline instead of in a separate panel.
- Readout toggles choose which status texts appear, such as health proportion or active state, and where they anchor relative to the box.
- UI scale and screen anchoring options keep the layout aligned across resolutions and window modes.
- A hide-elements control removes readout clusters the user does not need, freeing space around critical screen regions.

### Additional Settings
- A runtime toggle hotkey shows, hides or reconfigures the overlay mid-session without leaving the game.
- A profile system stores separate filter, color and style configurations for different hero lineups or play styles, and switching a profile applies the saved setup across all modules.
- A refresh behavior option adjusts how often the overlay re-syncs with the game view, balancing smoothness against resource use.
- A per-layer visibility control lets the user silence arrows, readouts or styling extras while keeping the core box layer active.

## Usage Scenarios

### Scenario 1: Reducing Visual Clutter During Team Fights

**Goal:** A player wants to see only enemy heroes during chaotic team fights, without boxes cluttering the screen around summons, deployables and neutral objects.

**Steps:**
1. Open the Actor Filter Module and disable per-class toggles for summons, deployables and other world objects, leaving only playable heroes enabled.
2. In the Color and Team Logic Module, select team-affiliation coloring and assign a distinct high-contrast color to enemies.
3. Use the Indicator Module to enable the distance readout and set an indicator range that excludes far-away actors.
4. In the Readout and Layout Module, hide readout clusters that are not needed and adjust UI scale for the current resolution.
5. Save the arrangement as a profile through the filter-preset action for quick reuse.

**Expected result:** The overlay shows clean, enemy-only boxes with a distance value beside each one, while teammate boxes, summons and background props no longer generate outlines.

### Scenario 2: Tracking Off-Screen Threats While Rotating

**Goal:** A player rotating between objectives wants a persistent cue toward nearby enemies who leave the camera frame.

**Steps:**
1. Enable the off-screen arrow layer in the Indicator Module while keeping the core box layer active through the Overlay Renderer Module.
2. Set an indicator range so arrows only appear for actors within a useful proximity.
3. Switch the Color and Team Logic Module to visibility-state coloring, giving occluded actors a separate palette color.
4. Adjust box scale and opacity in the Box Styling Module so outlines stay readable against bright backgrounds.
5. Assign a runtime toggle hotkey to hide the arrow layer temporarily when the screen feels busy.

**Expected result:** Edge arrows point toward nearby tracked actors outside the viewport, and occluded enemies inside the frame appear in their state-based color, giving the player directional awareness without a permanently crowded screen.

### Scenario 3: Switching Between Hero Lineups with Saved Profiles

**Goal:** A player who rotates between different hero roles wants separate overlay configurations for each lineup and fast switching mid-session.

**Steps:**
1. Build a first profile for a damage-oriented lineup: filter heroes only, enemy-priority coloring, health proportion readouts enabled, tight box scale.
2. Create a second profile for a support-oriented lineup: include ally boxes, switch to team-based coloring, reduce readout density and widen outline padding.
3. Adjust refresh behavior in Additional Settings for each profile to match the preferred smoothness level.
4. During play, use the runtime toggle hotkey to switch profiles without leaving the game.
5. Use the per-layer visibility control to silence readouts or arrows temporarily while keeping boxes active.

**Expected result:** Switching profiles immediately applies the saved filter, color, style and layout settings across all modules, so the overlay matches the current lineup and play style within seconds.

## Configuration

Tune the overlay to match how you play. All options live in the config file and apply live on the next match tick — no restart loop.

**Box Rendering**
- `box_style` — 2D rectangles, corner brackets, or hybrid. Brackets cut visual noise in chaotic team fights.
- `thickness` and `corner_length` — control line weight so boxes stay readable at range without blocking the action.
- `opacity` — dial from faint reference lines to solid outlines.
- `color_visible` / `color_occluded` — separate colors for line-of-sight and hidden targets keeps threat reading instant.
- `max_distance` — cap draw range to your engagement envelope.

**Information Overlays**
- `show_health_bar` — health ticks anchored to each box.
- `show_distance` — numeric range readout per target.
- `show_hero_name` — label each box with the enemy hero.
- `show_team_color` — tint boxes by team for fast sorting.
- `text_scale` — match label size to your resolution.

**Filtering**
- `target_filter` — all enemies, visible only, or closest-N.
- `priority_sort` — order overlays by distance or threat.
- `ignore_list` — exclude specific heroes from rendering.

**Behavior and Performance**
- `update_rate` — refresh cadence for overlay data; lower it if you want minimal footprint.
- `smoothing` — damp box jitter during fast movement.
- `safe_mode` — restrict overlays to a conservative feature subset.
- `toggle_hotkey` — bind an on/off switch for the full overlay.

Defaults are tuned for a 1080p display at standard FOV — change one value at a time and confirm in the practice range before ranked.

## FAQ

**Does this modify game files or the game process?**

No. It runs externally and reads what the game exposes. Nothing is injected into the game, no assets are edited, and no memory is written to. It is an information layer, not a gameplay overhaul.

**What exactly does it show?**

Bounding boxes around detected targets, drawn as a clean overlay on top of the game window. That is the core of it. Everything else in the configuration exists to tune how those boxes look and behave — thickness, color, visibility range, and update cadence.

**Will the boxes track moving targets smoothly?**

Yes. Updates are driven per frame from the external reader, so boxes follow strafing, jumping, and ability movement without visible lag under normal conditions. If your framerate tanks, box refresh follows your framerate — that is the tradeoff of staying external.

**Does it work in windowed, borderless, and fullscreen?**

It is built for borderless and windowed modes, where the overlay can sit cleanly over the game window. Exclusive fullscreen can interfere with overlay rendering on some setups — borderless is the recommended mode.

**How much configuration is there?**

Enough to matter, not enough to drown in. Box color, thickness, opacity, max draw distance, and toggle hotkeys are all adjustable. Defaults are tuned to be readable without being distracting; you should only touch them if the defaults clash with your monitor or HUD.

**Will this get me banned?**

It is an external overlay that reads game-exposed information and draws on your screen. It does not inject, hook, or patch the game. That said, no external tool carries a zero-risk guarantee, and you accept that risk by running it. Use your head.

**Does it affect performance?**

Minimal. The overlay is lightweight 2D drawing; the external reader is the heavier half but stays well under what the game itself consumes. If you notice impact, lower the draw distance and update rate first.

**Does it work with every hero and game mode?**

Detection is hero-agnostic — it does not care who you are playing or what mode is active. Boxes appear for whatever targets the reader resolves. Expect occasional misses on targets fully obscured by geometry, which is expected behavior, not a bug.

**Do I need to keep it updated with game patches?**

Yes. Major game updates can shift how target data is exposed, and the external reader may need a matching update. If boxes stop appearing after a patch, that is the first thing to check.

**Is this a full game enhancement suite?**

No. It is a bounding box overlay and nothing more. No aim assistance, no recoil changes, no asset swaps, no gameplay overhauls. If you want more than visual information, this is not that tool.

## Disclaimer

Marvel Rivals Ue5 External Bounding Box Lenomir is built for one job: give you clean, readable gameplay assistance through information overlays. It renders bounding boxes and on-screen data externally, drawing from what the game already exposes, and it stays in its lane. No unrelated overhauls, no gameplay rewrites, no tampering with systems outside the overlay scope.

What you see is what you get. The tool assists your awareness and reads game state to draw boxes and overlays; it does not play for you, automate inputs, or alter match logic. If you are looking for a full conversion or a feature dump beyond bounding boxes and info overlays, this project is not that.

Use it at your own discretion. You are responsible for how you run it and for complying with the terms of service of any game you use it with. The project is provided as-is, without warranty of any kind, express or implied, including fitness for a particular purpose or non-infringement. The authors and contributors accept no liability for account actions, bans, damages, or losses arising from use or misuse.

Performance and visuals can shift with game patches, driver updates, and your configuration. Overlay behavior depends on the environment it runs in; if the game changes how it exposes data, some features may degrade until updated. Treat every release as a snapshot, not a guarantee.

No cheating shortcuts, no hidden extras. The scope is gameplay assistance and information overlays, nothing more.