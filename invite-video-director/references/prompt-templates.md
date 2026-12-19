# Prompt templates

Replace everything in [BRACKETS]. Keep the structure: it encodes what has worked. Write outfits, props and settings out in full; do not assume the tool remembers anything from a previous image unless it is attached.

## Contents
1. Scene card
2. Character sheet
3. Still (new image)
4. Still (edit an existing image)
5. Video clip (first frame only)
6. Video clip fallback
7. Transition clip (first + last frame)
8. Overlay on black (for Screen blend)
8b. Overlay on green (opaque objects, chroma key)
9. Dark version of a lit frame
10. Prompt-pack file layout

## 1. Scene card (planning, not a prompt)
```
EVENT: [name] — [ritual/moment shown]
ARC POSITION: [why here, what it builds on]
SETTING + LIGHT: [place, time of day, palette]
CHARACTERS + OUTFITS: [who, what they wear]
MAIN ACTION (one only): [what moves]
CAMERA: [locked / very gentle follow]
TEXT AREA: [where, what is there naturally]
LENGTH: [seconds]
TRANSITION IN: [from what, how]    TRANSITION OUT: [to what, how]
RISKS + FALLBACK: [what could break, safer version]
```

## 2. Character sheet (image tool)
> Create a character reference sheet in a [STYLE LINE, e.g. "stylised 3D animated-film look, smooth skin, large expressive eyes, not photorealistic"] for [the main characters: e.g. a couple, a birthday child, a family]. Show each of them full body from the front and in a three-quarter view, on a plain soft [cream] background, with their names as small labels. [CHARACTER A: age, hair, skin tone, build, outfit]. [CHARACTER B: age, hair, beard if any, skin tone, build, outfit]. [More characters as needed.] Consistent proportions and faces across views. No other text, no watermark.

Ask for extra rows per outfit if outfits change by event, or regenerate the sheet per outfit.

## 3. Still (new image)
Attach: the character sheet only (or whatever the user decided).
> Using the attached character sheet only for the characters' faces, body types, hair and the [STYLE LINE], create a vertical 9:16 image of [EVENT/MOMENT] [TIME OF DAY / LIGHT]. [CHARACTER ACTION AND POSITION, with size in frame, e.g. "the couple fill about 55% of the frame height"]. [CHARACTER A] wears [full outfit]; [CHARACTER B] wears [full outfit]. [OTHER PEOPLE: number, outfits, positions, what they are doing, "hands down, not touching anything"]. [KEY PROPS with positions]. Background with real structure: [architecture, decor]. [RELATIVE SCALE: "the gateway is about three times the height of a person"]. The [TOP/AREA] of the frame is naturally calm [sky/wall] so text can be read over it, with no flat colour band. [PALETTE / things to avoid]. No text, no watermark.

## 4. Still (edit an existing image)
Attach the image to change.
> Edit this exact image and keep everything the same (list what must not change) except these changes: 1. [change]. 2. [change]. [Another change.] No text, no watermark.

Use edits for small fixes (age of a character, object position, time of day, removing people). Regenerating from scratch changes everything.

## 5. Video clip (first frame only)
First frame = the approved still. [4–8] seconds.
> Cinematic [slow motion] in [light]. The camera is completely static, locked on a tripod: no zoom, no pan, no tilt. The entire background is a fixed photograph; nothing is added, removed or changed. [0–2s: ...]. [2–6s: THE ONE MAIN ACTION, with direction, speed and what stays still]. [Other people: what they do in the background]. [Ambience: sparkles, flickering flames, breeze]. [STYLE LINE].
> Negative: camera movement, [the specific failure for this scene], extra limbs or hands, new people appearing, the background changing, faces changing, text.
> Audio: none (silent).

## 6. Fallback (same still, smaller motion)
> Cinematic [slow motion]. Locked camera, fixed background. [Subject] [a small, simple version of the action, e.g. "makes small slow movements"]. [Background people sway gently or stay still]. [STYLE LINE].
> Negative: camera movement, [failure], [other negatives].
> Audio: none.

## 7. Transition clip (first + last frame)
First frame = last frame of clip A. Last frame = the still of scene B. 5–6 seconds.
> A [6]-second cinematic transition. 0–1.5s: [scene A holds, brief]. 1.5–3.5s: [the bridge: fabric sweeps across the lens / light grows and floods the screen / drapes part and the view pulls back through / petals swirl / an oil drop ripples out]. 3.5–5s: [the bridge resolves into scene B, lighting changes if time of day changes]. 5–[6]s: [scene B settles to stillness, with who is where].
> Negative: text, faces changing, extra characters.
> Audio: none.

Name the shared element that links A and B (a colour, a fabric, a flame, a shape) and keep it in the prompt.

## 8. Overlay on black (for Screen blend in the editor)
Text-to-video, [5–6] s, 9:16.
> A pure solid black background (#000000), no floor, no environment, no horizon. 0–1s: [a few sparks]. 1–2.5s: [the effect builds from the edges]. 2.5–3.5s: the peak, where the whole screen is filled with a dense, bright, luminous [effect], almost white. 3.5–5.5s: it thins and clears until everything is black again. Locked camera.
> Negative: text, people, scenery, any non-black background, grey haze in the background.
> Audio: [whoosh/none].

Editor: place on a track above the video, set blend mode to Screen, line the peak up with the cut. Remove the video tool's watermark first, because on black it shows brightly. For solid opaque objects use the green-screen template below instead.

## 8b. Overlay on green (opaque objects, chroma-keyed in the editor)
Text-to-video, [6–8] s, 9:16. Use for balloons, lanterns, birds, confetti ribbons, garlands (see `transitions.md` 9b).
> Pure flat chroma-key green screen background (#00FF00), evenly lit, no gradient, no shadows, no floor, no horizon, no vignette, made for visual-effects compositing. The camera is completely static, locked on a tripod. [OBJECTS: shapes, finish, colours that are NOT green, e.g. "large glossy pastel balloons in blush pink, lavender, butter yellow, peach, ivory and sky blue, with thin trailing strings, and no green balloons"]. 0–1s: empty green screen. 1–3.5s: [the objects enter from the edge and build up in the natural direction of motion] until they fill the entire frame edge to edge with no green visible. 3.5–4.5s: the dense wall keeps moving. 4.5–[7.5]s: [the objects leave through the opposite edge] until the screen is empty green again. Smooth, slow, soft front lighting on the objects only, minimal reflections. [STYLE LINE].
> Negative: [key colour] objects, [key colour] reflections or tint on the objects, shadows on the background, camera movement, text, characters, objects popping, a floor or sky.
> Audio: none.

Editor (CapCut): overlay track above the main track; the clip's Remove BG tab → Chroma key: colour-pick the green, raise Intensity until it is gone, add a little Shadow to clean the edges (if edges stay green, try the auto Remove BG on that clip). Put the cut between outgoing and incoming scene at the full-screen moment; add a 0.2 s crossfade only if gaps show. Fade any text out before the overlay arrives. Remove the video watermark first.
Fallbacks: if the green is uneven or the wall never covers the screen, generate two clips (enter: empty to full wall; exit: full wall to empty) and join them at the full wall; if keying stays dirty, switch to a blue screen or a flash plus dissolve.

## 9. Dark version of a lit frame
Attach the lit frame.
> Edit this exact image without changing composition, characters or any objects: turn off ALL lights. Make the scene a nearly black night room: [list light sources off]. Only a very faint cool moonlight-blue ambient glow so the subject's silhouette and the surfaces are barely visible. Keep everything else identical.

If the result is too bright, darken it with a multiplicative exposure in ffmpeg instead of re-prompting.

## 10. Prompt-pack file layout (when you have file access)
```
# [EVENT] — shot pack
Decisions / defaults assumed
Rules for this scene
STEP 0 reference still (if needed)
SHOT n: still prompt, video prompt, fallback
TRANSITION IN / OUT
Editor order
```
