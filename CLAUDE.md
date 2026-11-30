# Street Brawl Arcade

Single-file HTML5 canvas fighter. All code is in `index.html` (about 700 KB). Licensed GPL-3.0.

## Look and feel
- Neon retro vector style, like Geometry Dash: glowing strokes, dark gradients, skewed Impact type. No pixel art.
- Draw new visuals in canvas code. Use reference images only for ideas, never embed them.
- Music should be lofi retro hip hop. Never add orchestral or chiptune dungeon tracks.
- Gear sprites use material colours. Rarity colour is only the item's border or frame.
- Mobile first: tap targets at least 44px, and UI must work by touch, keys and gamepad.

## Editing
- The file is huge, so patch it with small Python scripts in the scratchpad using an exact-match helper:
  `r(a,b)`, which asserts `s.count(a)==1` and then replaces.
- Bash heredocs break on quotes and backslashes in JS. Write the patch script with the Write tool instead.
- Git Bash rewrites `/paths` in arguments; set `MSYS_NO_PATHCONV=1` for git sparse-checkout and similar.
- Sounds are base64 mp3 entries in `SMP` and play through `aud.sfx(id)`; unknown ids fall back to synth tones.

## Testing (Node only, never the browser)
- `hl.js` runs the game in a stubbed VM: `node hl.js <index.html> <test.js>`.
- `hlr.js` and `hlr2.js` render with a real `@napi-rs/canvas` and save PNGs with `SNAP('x.png')`. `hlr2.js` also provides a real `Image` and `LATER()`.
- `tch.js` is a jsdom test of the touch overlay.
- Main suite: t11 to t17, `fuzz`, `modes`, `t2`, `monkey` (env `N`, `SEED`).
- The harnesses live in an old session scratchpad that a reboot may clear. If they are gone, rebuild them; don't skip testing.
- Render changed screens to PNG and look at them before shipping. Layout bugs only show up visually.

## Releasing (every change)
1. Add an entry at the front of the `CLOG` array in `index.html`, then update `CHANGELOG.md` and the version in `README.md`.
2. No versioned copies: `404.html` redirects old `street-brawl-arcade-vNN.html` links to the game.
3. Stage those files by name, commit and push to main. No branches.
4. When editing a file in Python, read it before opening it for write (`open(p,'w').write(open(p).read()...)` truncates first and wipes the file).

## Assets
- `glp3assets/sprites/` is the gitignored dump of GPL3 game assets (about 66k files). Search it for sounds or for reference.
- List every third-party asset you embed in `CREDITS.md`.
- Skip assets with doubtful provenance (Mario, Minecraft, ripped YouTube audio).

## Mobile
- iPhone has no fullscreen API. `fs()` shows a "Add to Home Screen" tip there instead.
- Canvas taps arrive as synthesized mouse events, but finger drags need their own touch handlers (see the story map drag code).
