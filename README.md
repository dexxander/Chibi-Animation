# Chibi Walk + Idle Animation (Free For Use)

No install, no build step — this is plain HTML/CSS/JS with local image files.

## Run it (pick either)

1. **Fastest:** just double-click `index.html` (or right-click it in VS Code's
   file explorer and choose **"Reveal in File Explorer/Finder"** then open it)
   — it opens directly in your default browser and works immediately, since
   everything uses relative local file paths.

2. **From VS Code:** open this folder in VS Code, right-click `index.html`
   in the sidebar, and choose **"Open with Live Server"** (if you have the
   *Live Server* extension — VS Code will prompt you to install it
   automatically, since it's listed in `.vscode/extensions.json`).

## Files

- `index.html` — the page + all animation logic (inline `<script>`)
- `assets/walk.png` — 5x5 walk-cycle sprite sheet (22 frames used)
- `assets/idle.png` — 5x5 idle-cycle sprite sheet (25 frames used)

## Tweak it

All the knobs are at the top of the `<script>` block in `index.html`:

- `SPEED` — walking speed (px/sec)
- `WALK_MIN_MS` / `WALK_MAX_MS` — how long the character walks before idling
- `IDLE_MIN_MS` / `IDLE_MAX_MS` — how long an idle pause lasts
- `frameMs` per sheet — animation playback speed
- `--display-size` (in the `<style>` block) — how big the character renders
