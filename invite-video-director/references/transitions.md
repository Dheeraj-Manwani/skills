# Transition library

A transition works when the two scenes share something: a fabric, a light source, a shape, a colour, an object, a pose. Pick the shared element first, then the effect. Generate transitions as separate 5–6 s clips with first frame = last frame of the outgoing clip and last frame = the incoming scene's still, unless noted.

## Contents
1. Fabric sweep
2. Light bloom
3. Petal or particle swirl
4. Curtain or drapes part
5. Page/paper opens into the next scene
6. Match cut on a pose or object
7. Sky or tilt whip
8. Object morph (flame → lantern, drop → ripple)
9. Overlay on black (editor)
9b. Green-screen overlay (opaque objects, keyed)
10. Time-of-day shift
11. When the tool can't do first/last frame
12. Choosing

## 1. Fabric sweep
A scarf, veil, drape, ribbon or curtain that is already in the scene lifts in a breeze and sweeps across the lens, filling the screen with translucent fabric; the fabric changes colour to match the next scene, then falls away to reveal it. Very reliable because the fabric hides the cut. Use when the outgoing scene has visible fabric.

## 2. Light bloom
A warm glow grows from a light source in the scene (gateway, flame, window, sun), floods the screen to soft gold, then fades into the next scene. Ideal for time-of-day changes and "grand reveal" moments. In the editor it can be a flash with a short cross-dissolve.

## 3. Petal or particle swirl
Petals, torn cloth or confetti swirl up, fill the frame, then clear to the next scene. Good to link a playful scene to a calm one (e.g. torn cloth shreds becoming silk ribbons). Add "no falling petals" in the negatives of other clips so only this one has them.

## 4. Curtain or drapes part
Hanging flowers or drapes blow apart and the view pulls back or glides through the opening. Use when the outgoing scene has drapes or hanging flowers; the pull-back works because the last frame constrains what appears.

## 5. Page/paper opens
When a card or paper fills the screen, a glow in its centre opens it like a window or tears it open, revealing the scene inside, and the frame expands to full screen. Do this as one clip with first frame = full-screen paper, last frame = the scene. A digital zoom added in the editor can make a small card fill the screen before the transition (it softens the image slightly, which does not matter on a flat card).

## 6. Match cut
End on a pose or object that the next scene starts with (two people facing each other, hands joined, a diya). The next clip begins on the same composition in a different setting; a short dissolve or light bloom hides the swap of outfits and background.

## 7. Sky or tilt whip
Do not ask the model to tilt up to the sky: the original environment slides away and the model invents what replaces it. Instead use the good first seconds of clip A, the sky segment of clip B, and an upward whip or slide transition in the editor between them. Build it with ffmpeg's `xfade` (smoothup) if you want a draft.

## 8. Object morph
A flame becomes a floating lantern that rises into a night sky; an oil drop falls and its ripple expands into the next scene; golden sparkle becomes falling wheat. Poetic, but riskier: have a plain fallback (dissolve through a warm flash).

## 9. Overlay on black (editor)
Generate an effect on a pure black background (colour powder burst, golden sparkles, light streaks, petals) and place it above the cut with Screen blend. Make the peak almost white so it hides the cut. See the template in `prompt-templates.md`. Remove any watermark first.

## 9b. Green-screen overlay (opaque objects, keyed in the editor)
Use when the bridge is made of solid, opaque things that travel across the screen: balloons, lanterns, kites, confetti ribbons, flower garlands, a flock of birds, a hanging curtain of beads. Black plus Screen blend washes out opaque objects and makes dark ones see-through, so key them instead.
How it works: generate the objects alone on a flat chroma-green background with the video model, place the clip on an overlay track above the main track, and key the green out with the editor's chroma key. The outgoing and incoming scenes are your real clips or stills, untouched, so the model never has to morph one scene into the other. The cut between them sits under the moment the overlay fills the screen.
Rules that make it work:
- Choose the motion that is natural for the object (balloons, lanterns and birds rise; petals and confetti fall) and generate it that way; reverse direction only if the story needs it.
- Keep the objects' colours away from the key colour (no green or mint balloons on a green screen; no blue ones on blue). If the palette needs green, use blue.
- Make the middle of the clip a dense, gap-free wall so the cut is never visible through gaps; start and end on empty green so the objects enter and leave cleanly.
- Ask for flat even green, no shadows, no floor, no gradient, soft front light on the objects, minimal reflections (glossy objects pick up green spill).
- Remove the model's watermark first. Check the key on a dark and a light background before relying on it.
Pair it with a plain fallback: a quick flash or dissolve at the full-screen moment. Exact prompt and editor steps: `prompt-templates.md` template 8b.

## 10. Time-of-day shift
Combine a light bloom with a gradual change of sky colour and lights switching on; do the outfit change inside the bloom or the fabric sweep, never in plain view.

## 11. When the tool can't do first/last frame
Use editor transitions: cross-dissolve through a bloom, whip, fabric overlay, or a masked reveal. Keep clip A's last frame and clip B's first frame composed similarly (subject in the same part of the frame) so the cut feels intentional.

## 12. Choosing
| Situation | Try first |
|---|---|
| Day to night, or a grand reveal | light bloom |
| Scene has fabric or drapes in frame | fabric sweep / curtain part |
| Playful to calm | particle swirl with a colour link |
| Card or paper in frame | paper opens |
| Two very different scenes, or the model keeps morphing the join | green-screen overlay (balloons, lanterns, birds) over a plain cut |
| Smoke, light, sparkles, powder | overlay on black + Screen |
| Need to hide an outfit change | fabric sweep or light bloom |
| Tool lacks first/last-frame | editor whip or dissolve |
