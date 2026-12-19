# Prompting AI video so it doesn't glitch

These rules come from many real generations. Image-to-video models invent whatever they cannot see, lose track of small details, and drift over time. Prompt so there is little to invent and little to track.

## Contents
1. Core rules
2. Failure → cause → fix table
3. Composition and scale
4. Motion rules by subject
5. Text space
6. Dark-to-lit reveals
7. Audio and watermarks
8. Reliability ladder

## 1. Core rules
1. **Lock the camera.** Say "completely static, locked on a tripod: no zoom, no pan, no tilt" and write "the entire background is a fixed photograph; nothing is added, removed or changed". Any tilt, push-in or pan makes the model invent new surroundings and the original environment slides away. If the story needs a camera move, make it a separate short clip or fake it in the editor (whip transition, digital zoom).
2. **One simple action per clip, 4–8 seconds, slow motion.** Several actions or several people acting together multiplies failure. Break a busy ritual into short shots (wide, close-up on the hands, reaction face) and cut them together.
3. **Keep the cast small.** Two to four people carry the action; everyone else stands still, hands down, away from the action, or is a soft blurred background crowd. Background people appear and disappear if they are many or in sharp focus.
4. **Only the people involved touch the key object.** If a bystander reaches toward it the model blends bodies.
5. **Every prompt ends with a negative list** naming the failure you fear (camera movement, extra limbs, faces changing, new people, background changing, text, the thing the user dislikes).
6. **Give first-frame stills with real structure** (see Composition) and, for transitions, first *and* last frames.
7. **Re-roll cheaply.** Generate two or three variants of a risky clip before redesigning it.

## 2. Failure → cause → fix
| What you see | Likely cause | Fix |
|---|---|---|
| Environment morphs or new architecture appears | camera moved, or a large blank area in the still invited the model to fill it | lock camera; give blank walls/skies structure; shorten clip |
| Background people vanish or multiply | too many sharp background people | blur or remove them; fewer, static |
| Faces drift toward realism or change | long clip, close-ups, weak style line | repeat the style line; wider shots; shorten; re-roll |
| Fused or extra limbs, distorted hands | several people touching, complex hand action | one actor per object; close-up on one hand; simpler motion; fallback prompt |
| Rotation looks wrong or "bugged" | object is symmetric so rotation is invisible, or the mechanics are illogical (e.g. a handle at the centre of a stone it should turn) | fix the object's logic in the still; add a visible marker (flower, tassel); ask for a small arc, not a full turn; or fake the rotation in the editor |
| Animal legs cross or bend wrongly when walking | gait is hard | have it stand and shift weight; partly hide legs behind other people or cloth |
| Walking toward camera looks like a treadmill | no camera travel, no scale change | accept it as a hold, or use a follow shot from behind with a fixed-pace camera, or cut to a montage |
| Falling petals/particles appear unasked | model adds ambience | add to the negative list; say "the air is completely clear" |
| Subject looks oversized | the prompt asked for it large in frame, or foreground people are smaller than the distant subject | state relative sizes and distances (see Composition) |
| A flat colour band across the top | a "calm area for text" instruction rendered literally | ask for natural sky/wall and put text over it |
| Watermark in a corner | the tool adds one | remove in post (recipes) or crop/zoom in the editor |
| Clip quiet or noisy audio | model-generated audio is unreliable | generate silent, add sound in the editor |
| Last frame doesn't match the next scene | no last frame provided | use first+last frame mode, or bridge with an editor transition |

## 3. Composition and scale
- Say where each element sits in the frame and how large it is ("the couple fill about 55% of the frame height"). Never write only "large in frame": it produces giants.
- State relative scale between near and far things: nearer people are larger; a gateway or arch is several times a person's height; an animal's shoulder is about a person's shoulder height.
- Put the main subject at a believable distance, with foreground people full-body.
- Give the background real structure: pillars, arches, drapes, hanging flowers, a door, a window niche. A plain wall or empty sky gets "fixed" by the model.
- Avoid crowding the lower third with huge foreground objects (oversized drums, cropped heads); keep them smaller and partly cropped at the corners.

## 4. Motion rules by subject
- **Hands and small objects (rings, garlands, jewellery):** use medium or close shots with one actor; offer a fallback where the object is already placed. Garland exchanges: one person at a time.
- **Cloth:** ripping or draping reads best as a close-up on one sleeve plus a reaction shot, or as a transition (fabric sweeping across the lens).
- **Crowds and dancers:** keep them in the background, seen from the side or back, arms raised, slow motion. Fewer people, more energy per person.
- **Spins and lifts:** high risk (body merging, lehenga/skirt distortion). Prefer a hand-twirl, an orbiting camera, or a different gesture; or fake energy with the background and a slow-motion edit.
- **Walking:** slow, one pair of people, locked or very gentle follow camera.
- **Rituals with tools** (grinding stones, pots, fire): make the mechanics physically logical in the still, then ask for the smallest believable motion (a quarter turn, a small arc), in slow motion, short clip.
- **Fire, lanterns, fireworks, sparkles:** easy and attractive; keep them bright but never covering the subjects.
- **Expressions:** a smile, a nod, a glance to the camera are reliable and add warmth; ask for them as the main motion when the action is risky.

## 5. Text space
If the user adds text in an editor, ask the image tool for a naturally calm area (open sky, plain but textured wall, calm drapes) rather than "a flat empty band". Put real structure at the edges of the frame. A strip with a hard edge looks pasted on and the model will try to "fix" it.

## 6. Dark-to-lit reveals
For "lights switch on one by one" openings: generate a lit still, then an edited dark version of the same frame; use dark as first frame and lit as last frame; list the order in which lights come on with timings; keep the camera locked. If the image tool's "dark" version is too bright or too grey, darken it yourself with a multiplicative exposure (see ffmpeg recipes); strong curves can crush it to black. Check that every object sits at the same position in both frames, otherwise the clip morphs.

## 7. Audio and watermarks
Generate clips silent (put "Audio: none" in the prompt; for Omni write "No dialogue, no music" because it produces audio by default) unless the user wants model audio; sound design is better done in the editor. Both image and video tools often stamp a small sparkle or logo near a bottom corner. Locate it by cropping that corner at several timestamps, then remove it in post; cleaned areas on busy textures show a faint smear, so tell the user and offer a slight crop/zoom as an alternative.

## 8. Reliability ladder (use when a scene keeps failing)
1. Re-roll the same prompt.
2. Shorten the clip to 4–5 s.
3. Use the fallback prompt with a smaller motion.
4. Edit the still (move the object, simplify the background, remove people).
5. Split into two or three shots with one action each.
6. Do part of the move in the editor (rotation, zoom, slow motion, whip).
7. Drop the action and keep expression and ambience only.
