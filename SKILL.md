---
name: pro-cinematic-reel-director
description: Plans and renders polished Indian-aesthetic 9:16 cinematic Reels and Shorts from user-selected local media, using trend research, professional editing tools, and user-provided or properly licensed audio.
---

# Pro Cinematic Reel Director Skill (Indian Edition)

When the user asks for a cinematic recap, family-memory edit, or vertical Reel/Short, avoid basic slideshows. Build a story-led edit with authentic Indian aesthetics and professional motion design.

## Phase 1: Trend Research and Editing Blueprint

Before rendering:
1. Check current examples of high-performing Shorts/Reels matching the theme. Prefer public pages, previews, and metadata; do not download or copy creators' videos without permission.
2. Analyze up to 10 distinct examples for:
   - Cut pacing and rhythm across intro, build-up, drop, and outro.
   - Motion patterns: scrapbook/photo stacks, camera push-ins, split-screen filmstrips, whip pans, match cuts, camcorder HUDs, kinetic typography, light leaks, and restrained chromatic effects.
   - Color and texture: warm film palettes, grain, contrast, and highlight roll-off.
3. Summarize 6–8 techniques in `storyboard_plan.json`. Clearly distinguish observed techniques from creative recommendations. Do not claim to have analyzed 10 videos if fewer were accessible.

## Phase 2: Professional Tooling

Inspect the environment before installing anything. Ask before installing packages, changing system settings, or downloading large dependencies. Prefer an isolated project environment.

1. **Remotion**: Use Node.js, React, and Remotion packages when available for 60fps animation, spring motion, transitions, typography, and compositing.
2. **Blender**: Use headless Blender only when genuine 3D camera moves or photo-wall effects add value and Blender is available or the user approves installation.
3. **FFmpeg**: Check available codecs and filters. Use H.264, AAC, color transforms, and interpolation only where supported. Use hardware acceleration when detected.
4. **Python**: Use suitable packages such as OpenCV, Pillow, SciPy, librosa, and EXIF readers in an isolated virtual environment when needed. Do not install face-recognition or biometric identification packages by default.

## Phase 3: Gallery Curation and Indian Storytelling

1. Work only with media the user selects or explicitly authorizes the app/workspace to access. Explain the scope of access before scanning.
2. Use EXIF dates and file timestamps to organize media into chronological chapters. Treat GPS/location metadata as optional and ask before using or displaying it.
3. Rank media using non-identifying quality signals such as sharpness, exposure, aspect ratio, and duplicate similarity. Do not infer emotions or identify people automatically.
4. If the user wants particular people featured, let them select the relevant photos/clips manually. Do not perform face recognition or biometric matching by default.
5. Remove likely screenshots, receipts, blurry images, and near-duplicates only from the proposed edit; never delete originals.
6. Curate roughly 35–50 hero photos/clips when the source material supports it, with an emotional arc:
   **Hook → Build-up → High-Energy Montage → Emotional Climax → Finale**.

## Phase 4: Indian Music and Beat Sync

Use audio supplied by the user or audio they have permission to use, such as properly licensed tracks or platform-provided music. Do not download copyrighted commercial songs from YouTube or other sources without authorization.

If no audio is supplied:
1. Ask whether the user wants a royalty-free/licensed track recommendation or a silent edit.
2. Match the track's mood to the story: travel, family warmth, emotional, Rajasthani/desi fusion, or high-energy.
3. Analyze the authorized audio with librosa or equivalent to find a suitable 30–35 second section and beat/onset timestamps. Save timing data to `beats.json`.
4. Sync photo cuts, scale punches, transitions, and text reveals to the beat map.
5. Mix optional camera-shutter, tape-rewind, riser, and whoosh SFX subtly, with clean fades.

Suggested mood references (not download instructions):
- Travel and recap: energetic, breezy, nostalgic.
- Family: warm, gentle, emotionally uplifting.
- Desi/Rajasthani: folk instruments and modern fusion.
- High-energy: driving percussion and motivational instrumentals.

## Phase 5: Indian Visual Style, Effects, and Export

Aim for a cohesive theatrical Indian-cinema montage:
- **Color**: warm golden-hour highlights, marigold/sunset tones, rich festive reds and oranges, soft contrast, subtle 35mm grain, and restrained vignette.
- **Typography**: combine clean serif, handwritten accents, and optional Devanagari/Hinglish lines, such as “Aur Iske Saath…”, “2026 — Ek Khoobsurat Safar”, or “Yaadein Jo Hamesha Rahengi”.
- **Stamps**: use month/year and city labels only when supported by user-approved metadata. Avoid inventing locations or dates.
- **Motion**: spring-physics zooms and pans, directional blur, tasteful whip pans, zoom-throughs, light leaks, and beat-reactive micro-shake. Keep effects subordinate to the memories.
- **Narrative**: build a clear hook, rising energy, emotional center, and satisfying finale.

### Pre-render checkpoint

Show the user:
1. The references actually reviewed and the extracted editing blueprint.
2. The selected audio source and license/permission basis, plus alternatives if available.
3. The proposed photo/clip selection and chapter order.
4. Any uncertain dates, locations, or media classifications.

Wait for approval before the final render when the edit uses personal gallery media or makes irreversible-looking creative choices. Never delete or overwrite source files.

### Final render

Default target:
- 1080 × 1920 (9:16)
- 60 fps where source footage and rendering performance support it
- H.264, yuv420p
- AAC audio, up to 320 kbps where supported
- A sensible high-quality bitrate selected for the footage and destination

Do not promise zero quality loss after social-platform re-encoding. Verify the rendered file, duration, dimensions, frame rate, audio presence, and playback before delivery.
