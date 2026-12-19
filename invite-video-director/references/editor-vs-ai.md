# Split the work: AI model vs editor

The most reliable invite videos are **hybrids**. Ask the video model only for what it does well, and do the rest in a normal editor (CapCut or similar). A free editor is often enough. This makes results more predictable, saves generation credits, and lets the user fix things without re-rolling.

## Contents
1. The principle
2. What to give to the model, what to give to the editor
3. Editor techniques that replace risky AI requests
4. Check what the user's editor includes
5. Fallbacks if a feature is missing
6. Planning with this split

## 1. The principle
For every scene, ask: *does this need the model to invent new motion, light or atmosphere, or can a simple editing operation do it?* If the editor can do it, do it there. Models are unpredictable with exact timing, text, camera moves, rotation, repetition and speed; editors are exact at all of those.

## 2. What to give to the model, what to give to the editor
| Task | Model | Editor |
|---|---|---|
| New motion: expressions, breathing, dancing, fabric, fire, water, lanterns, sparkles | yes | |
| Lighting changes, lights switching on, a time-of-day shift | yes | a flash or cross-dissolve can help |
| A fabric/light/particle bridge between two scenes | yes (first+last frame) | or an overlay on black |
| **Text** (names, dates, venue, blessing) | never | always |
| **Zoom or push-in toward a flat object** | risky | digital zoom with keyframes |
| **Tilt, pan or whip between shots** | risky (the environment drifts) | slide/whip transition between two good segments |
| **Rotation of an object** (wheel, disc, stone) | unreliable | cut the object out as a layer and keyframe a slow rotation |
| **Slow motion, speed ramps** | unreliable | speed settings, with smooth or optical-flow interpolation if the editor has it |
| **Holding a calm frame for text (6+ s)** | wasteful | freeze the last frame, or slow the clip, or loop a calm section |
| **Fixing a glitch in the middle of a clip** | re-roll | trim the bad section; cover the cut with a whip or dissolve |
| **Removing a watermark** | no | crop or zoom slightly, or a patch/blur (or the ffmpeg recipe) |
| **Colour matching between clips** | no | colour adjustments |
| **Sound** | unreliable | music, effects and ambience added in the editor |
| **Crossfades, dissolves, flashes, light leaks, particle overlays** | possible | easy and exact |
| **Joining clips and pacing** | no | the timeline |

## 3. Editor techniques that replace risky AI requests
(Feature names differ by editor; the idea is what matters.)
- **Keyframes on position, scale, rotation and opacity:** fake a camera push-in, a slow pan across a still, a layer rotating, a card scaling up to fill the screen.
- **Speed control with smooth slow motion:** turn a jittery 5 s clip into a dreamy slow-motion clip; combine with a freeze at the end for text time.
- **Blend modes (Screen, Lighten, Add) with overlays on a black background:** powder bursts, golden sparkles, light streaks, flares and petals on top of any scene; the peak of the effect hides a cut. Generate the effect on black with the model or use library overlays.
- **Chroma key or masks:** for overlays on a blue/green background or to reveal a scene through a shape (a window opening); use black plus Screen blend when the effect is smoke or light. **Green-screen AI clips + chroma key** are the best way to add solid, opaque moving objects (balloons, lanterns, birds, confetti, garlands) over your real clips: generate the objects alone on flat green, key the green out in the editor, and hide the scene cut under the moment they fill the screen. This keeps your real scenes untouched and lets the model do only the simple thing it is good at. Keep object colours away from the key colour. See `transitions.md` 9b and `prompt-templates.md` 8b.
- **Whip, slide and dissolve transitions:** hide the join between two good segments instead of asking the model to tilt.
- **Freeze frame and extend:** hold the last frame for the closing message; add a slow zoom so it doesn't feel dead.
- **Crop and zoom:** crop a corner watermark out; reframe a shot.
- **Text and stickers:** all invitation text, with the calm area planned in the still.
- **Audio:** add sound effects for lights switching on, a whoosh on a transition, soft music underneath.
- **Trim and reorder:** use only the good seconds of every clip; an 8 s generation often yields a 4 s keeper.

## 4. Check what the user's editor includes
Free and paid tiers change over time and sources disagree on exactly where features sit (for example speed curves, optical-flow slow motion, advanced keyframes, masks, blend modes and export resolution may be free in one version and paid in another). Do not assume. In the first turn about assembly:
1. Ask which editor and whether it is the free version.
2. Ask the user to check these in their app: keyframes (scale, position, rotation), speed/slow motion with smoothing, an overlay track with a blend mode (Screen/Lighten/Add), chroma key or masks, freeze frame, export resolution.
3. Design the plan around what they have, and keep each risky AI request paired with a free editor fallback.

## 5. Fallbacks if a feature is missing
- No chroma key → try the editor's auto background removal on the overlay clip, or switch to an overlay on black with Screen (only for light/glow effects), or a flash plus dissolve.
- No blend mode → use the effect on green/blue and chroma key it, or place the effect with an opacity fade, or skip it and use a flash plus dissolve.
- No smooth slow motion → ask the model for a short slow-motion clip, or use ffmpeg `setpts` with frame interpolation (see ffmpeg-recipes), or use a normal-speed shorter clip.
- No keyframes for rotation → do a digital zoom only, or render the rotation with ffmpeg, or drop the rotation and rely on a still plus ambience.
- Another free editor or command-line ffmpeg can cover individual steps (for example joins, watermark patches and speed changes).

## 6. Planning with this split
When writing scene cards, add a line **AI vs editor**: what the model produces, and what is finished in the editor (text, zoom, speed, transition, overlay, sound). Prefer short, locked, simple clips from the model (4–6 s) and add energy in the edit: cuts, zooms, speed, overlays. Tell the user early that this is the plan: it reassures them that a glitchy middle section or a missing camera move is solvable without another round of credits.
