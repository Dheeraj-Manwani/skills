# ffmpeg recipes for reviewing and fixing clips

Use these only when you have a shell. They were tested on Windows with PowerShell and with a POSIX shell; syntax notes are marked. Always write outputs to a scratch folder or a `refs/` folder, never over the user's originals.

## Contents
1. Probe a clip
2. Contact sheets (watch a clip without video)
3. Frames at exact times; the last frame
4. Find and remove a watermark
5. Darken or lighten a frame or clip
6. Slow motion, trims and joins with a transition
7. Digital zoom on a still or the end of a clip
8. Pitfalls

## 1. Probe a clip
```
ffprobe -v error -show_entries format=duration:stream=width,height,codec_type,r_frame_rate -of csv=p=0 clip.mp4
```
Report duration, size, whether there is an audio stream. An audio stream does not mean there is sound: check loudness with
```
ffmpeg -hide_banner -i clip.mp4 -af volumedetect -vn -f null - 2>&1 | grep -E "mean_volume|max_volume"
```
(PowerShell: pipe to `Select-String "mean_volume|max_volume"`). Mean below about −50 dB is effectively silent; around −30 dB is audible.

## 2. Contact sheets
Extract frames at a steady rate with an explicit size (a missing size can squash the sheet and make people look wide), then tile them in rows of 6–8 and look at the images.
```
ffmpeg -v error -i clip.mp4 -vf "fps=2,scale=300:533" frames/k_%03d.jpg
ffmpeg -v error -y -start_number 1 -framerate 2 -i frames/k_%03d.jpg -frames:v 7 -vf "tile=7x1" frames/row0.jpg
```
Repeat with `-start_number 8, 15, ...` for later rows. For 9:16 clips use `scale=300:533`; for fine detail use a higher rate (3 fps) on the interesting second. View each row; note the second where something changes.

## 3. Frames at exact times; the last frame
```
ffmpeg -v error -y -ss 4 -i clip.mp4 -frames:v 1 -vf "format=yuvj420p" -q:v 2 out.jpg
```
- Add `format=yuvj420p` when writing JPEGs, otherwise the encoder may refuse ("Non full-range YUV").
- For the last frame, seek to just before the end: `-ss <duration-0.1>`. `-sseof` sometimes yields no frame; if so, compute the time from ffprobe.
- Use `-update 1` when writing a single image from a `-sseof` seek if ffmpeg complains about the output pattern.

## 4. Find and remove a watermark
Locate it first: crop the bottom-right (and other) corners at 3–4 timestamps and look.
```
ffmpeg -v error -y -ss 3 -i clip.mp4 -frames:v 1 -vf "crop=200:200:520:1080,scale=400:400,format=yuvj420p" -q:v 2 wm.jpg
```
Typical positions (verify on every new file): image-tool sparkle near the bottom right (about 83–90% across, 90–94% down); video-tool sparkle on a 720×1280 clip around x=572–628, y=1132–1188. Then blur it out with `delogo`:
```
ffmpeg -v error -y -i clip.mp4 -vf "delogo=x=572:y=1132:w=56:h=56,format=yuv420p" -c:v libx264 -crf 14 -preset slow -c:a copy clean.mp4
ffmpeg -v error -y -i still.webp -vf "delogo=x=640:y=1246:w=66:h=66" still_clean.png
```
- **Only while it is present:** the mark sometimes fades out partway. Use a split + overlay with `enable`:
  `-filter_complex "[0:v]split[a][b];[a]delogo=x=572:y=1132:w=56:h=56[c];[b][c]overlay=enable='lt(t,4.75)':format=auto"`
- On busy textures (embroidery, floral prints) delogo leaves a small smear: say so, and offer a slight crop/zoom in the editor as an alternative.
- On a black-background overlay, paint a black box instead (`drawbox=x=...:y=...:w=...:h=...:color=black:t=fill`).
- Check the result with the same crop before reporting success.

## 5. Darken or lighten
A multiplicative exposure is gentle and keeps colour:
```
ffmpeg -v error -y -i frame.jpg -vf "lutrgb=r='val*0.55':g='val*0.5':b='val*0.5',eq=saturation=1.5:contrast=1.05" dark.jpg
```
Strong `curves` or `eq=brightness` combined with gamma can crush the image to black; step down gradually and look at each result.

## 6. Slow motion, trims and joins with a transition
Slow to 50%: `-vf "setpts=2.0*PTS"` (video only; interpolate in the editor for smoothness, e.g. optical flow).
Trim a range and join two ranges with an upward slide, hiding a bad middle section:
```
ffmpeg -y -i in.mp4 -filter_complex "[0:v]trim=0:3.8,setpts=PTS-STARTPTS[a];[0:v]trim=6.3:10.0,setpts=PTS-STARTPTS[b];[a][b]xfade=transition=smoothup:duration=0.5:offset=3.3,format=yuv420p[v]" -map "[v]" -c:v libx264 -crf 14 -r 24 out.mp4
```
`offset` is the end of the first part minus the transition duration. Other useful `xfade` names: `fade`, `smoothleft`, `slideup`, `wipeup`, `fadewhite`.
Concatenate clips that both have audio: `-filter_complex "[0:v][0:a][1:v][1:a]concat=n=2:v=1:a=1[v][a]"`. If a clip has no real audio, drop it with `-an` or add silence with `anullsrc`.

## 7. Digital zoom (for example to make a card fill the screen)
Upscale first to avoid jitter, then `zoompan`, centred on the target, with an eased curve:
```
ffmpeg -y -loop 1 -framerate 24 -t 1.6 -i last.png -filter_complex "[0:v]scale=2880:5120:flags=lanczos,zoompan=z='1+0.32*(1-cos(PI*on/38))/2':x='iw*0.488-iw/zoom/2':y='ih*0.5-ih/zoom/2':d=38:s=720x1280:fps=24,format=yuv420p[v]" -map "[v]" -c:v libx264 -crf 14 zoom.mp4
```
Adjust the zoom amount (0.32) and the centre (0.488, 0.5) until the target fills the frame; check the last frame.

## 8. Pitfalls
- PowerShell: don't use `2>&1` on ffmpeg inside the tool (it marks success as failure); quote paths with spaces; remember `&&` is not available in Windows PowerShell 5.
- `fps=N` before `scale`; set both width and height explicitly for contact sheets.
- Keep the user's downloads untouched; write cleaned copies with clear names (`clip_clean.mp4`).
- After any edit, look at one frame of the result before claiming it worked.
