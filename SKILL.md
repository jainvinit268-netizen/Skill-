---
name: pro-cinematic-reel-director
description: Autonomously researches 10 trending YouTube Shorts/Reels, auto-installs pro VFX/video engines (Remotion, Blender CLI, FFmpeg Full), auto-selects & downloads the best Indian song from a built-in curated library, and renders a studio-grade 60fps Indian-touch 9:16 video from a local gallery.
---

# Pro Cinematic Reel Director Skill (Indian Edition)

When the user asks to create a cinematic recap, family memory edit, or viral-style 9:16 Reel/Short from their gallery, DO NOT build basic slideshows. Execute this 5-phase autonomous pipeline using professional software, authentic Indian aesthetics, and automated Indian music curation.

## Phase 1: Autonomous Trend Research (Analyze 10 YouTube Videos)
Before writing any rendering code, reverse-engineer top-performing edits:
1. Auto-install `yt-dlp`, `ffmpeg`, and `scenedetect` (PySceneDetect) in a temporary workspace.
2. Search YouTube for **10 distinct high-performing Shorts/Reels** matching the user's theme (e.g., `"2026 year recap cinematic edit"`, `"indian family aesthetic reel edit"`, `"viral travel recap transition edit"`, `"bollywood beat drop recap edit"`).
3. Download low-res copies into `/tmp/ref_analysis/` and programmatically extract an **Editing Blueprint**:
   - **Cut Pacing & Rhythm**: Measure shot durations via `scenedetect` during intro, build-up, beat-drop, and outro (e.g., 0.18s micro-cuts on drops vs 1.5s emotional holds).
   - **Motion & VFX Patterns**: Identify top techniques across all 10 videos (3D Polaroid/scrapbook stack, 3D camera zoom-through, split-screen filmstrips, speed-ramped whip pans, match-cuts, vintage camcorder/Super-8 HUD, kinetic typography, light leaks, chromatic aberration hits).
   - **Color & Texture**: Sample warm film LUTs and grain intensity.
4. Synthesize the **top 6–8 strongest techniques** into `storyboard_plan.json` and clean up `/tmp/ref_analysis/`.

## Phase 2: Pro Software Auto-Installation (Mandatory)
Check the system and **automatically install** this professional creative stack without asking:
1. **Primary Motion Graphics Engine — Remotion (Node.js + React + Chromium)**:
   - Install Node.js (if missing) and initialize Remotion (`@remotion/cli`, `@remotion/transitions`, `@remotion/motion-blur`, `@remotion/noise`, `@remotion/google-fonts` including Devanagari & editorial fonts).
   - Use Remotion for After Effects-level 60fps spring physics, cubic-bezier easing, 3D perspective, kinetic typography, animated HUDs, and real motion blur.
2. **3D VFX & Camera Engine — Blender (Headless CLI)**:
   - Auto-install `blender` (when available) for 3D camera fly-throughs, realistic depth-of-field, or 3D floating photo walls driven via Python (`blender --background --python script.py`).
3. **Pro Color Grading, Optical Flow & Mastering — FFmpeg (Full Build)**:
   - Ensure full `ffmpeg` with `libx264`, `aac`, `lut3d`, `minterpolate` (optical flow speed ramps), and hardware acceleration (NVENC/VideoToolbox/VAAPI if available).
   - Generate/apply a warm cinematic `.cube` 3D LUT (Kodak 2383 / Golden Indian Film Look).
4. **AI Curation & Audio Intelligence (Python)**:
   - Auto-install `yt-dlp`, `librosa`, `scipy`, `opencv-python`, `pillow`, `exifread`, `geopy`, and `insightface` (or `face_recognition`) in a virtual environment.

## Phase 3: Intelligent Gallery Curation & Indian Storytelling
1. Scan the gallery for the target year/event using EXIF `DateTimeOriginal` and file timestamps.
2. Prioritize sharp, well-lit group shots and candid smiles featuring the requested family members (using reference faces if provided).
3. Automatically discard blurry shots (Laplacian variance), screenshots, receipts, and near-duplicates (perceptual hashing).
4. Extract GPS/EXIF dates & locations to cluster memories into **Chronological Chapters** (Road trips, city visits, family dinners, birthdays, Indian festivals like Diwali/Holi/Rakhi).
5. Curate 35–50 hero photos/clips with a clear emotional arc: **Hook -> Build-up -> High-Energy Montage -> Emotional Climax -> Finale**.

## Phase 4: Curated Indian Song Library, Auto-Download & Beat-Sync
If the user does not provide a local `.mp3` file, **automatically pick the best matching track** from this curated Indian Song Library based on the gallery's mood, download it via `yt-dlp`, and extract the best 30–35 second segment (hook + main beat drop):

### Built-in Indian Song Library
- **Category A: Family + Travel + Year Recap (Default Best Fit)**
  1. `Ilahi Yeh Jawaani Hai Deewani full audio` (Energetic travel & joy)
  2. `Safarnama Tamasha slowed reverb beat drop edit` (Nostalgic scenic journey)
  3. `Love You Zindagi Dear Zindagi full audio` (Warm, happy family moments)
  4. `Khwabon Ke Parindey ZNMD full audio` (Breezy road-trip & freedom vibe)
  5. `Dil Dhadakne Do ZNMD full audio` (Upbeat celebration & trips)
- **Category B: Emotional & Pure Family Bond**
  1. `Tera Yaar Hoon Main emotional slowed edit` (Deep bond & togetherness)
  2. `Kesariya instrumental beat drop lofi` (Warm aesthetic without heavy vocals)
  3. `Ranjha Shershaah instrumental beat drop` (Cinematic emotional climax)
  4. `Tu Hai Toh Mujhe Phir Aur Kya Chahiye slowed reverb` (Soft family warmth)
- **Category C: Desi / Rajasthani Cultural Fusion (Optional Royal Touch)**
  1. `Chaudhary Coke Studio Amit Trivedi` (Soulful Rajasthani-modern fusion)
  2. `Kesariya Balam lofi cinematic chill mix` (Royal heritage travel vibe)
- **Category D: High-Energy / Mass / Swag Montage**
  1. `Zinda Bhaag Milkha Bhaag full audio` (High-octane achievements & hustle)
  2. `Kar Har Maidaan Fateh Sanju full audio` (Inspiring year-end triumph)

### Auto-Download & Smart Audio Mastering Workflow
1. Download highest quality audio automatically:
   `yt-dlp -x --audio-format mp3 --audio-quality 0 -o "audio/track.%(ext)s" "ytsearch1:<SELECTED_SONG_QUERY>"`
2. Run `librosa` on `audio/track.mp3` to:
   - Detect the highest-energy chorus / beat-drop window (30–35 seconds long, starting 5–7 seconds *before* the drop for the intro build-up).
   - Export exact beat timestamps and onset peaks into `beats.json`.
3. Lock every photo cut, scale punch, camera shake, flash transition, and kinetic text reveal strictly to `beats.json`.
4. Layer subtle pro SFX (camera shutters, tape rewind, sub-bass riser before the drop, soft whip-pan whooshes) cleanly mixed under the Indian track with smooth fade-in/fade-out.

## Phase 5: Authentic Indian Touch, Pro Effects & Export
Every frame must look like a theatrical Indian cinema montage:
- **Indian Visual Aesthetic**: Warm golden-hour color grade (marigold/sunset highlights, rich festive reds & oranges, soft contrast, subtle 35mm film grain + vignette) so photos from different phones look like one cohesive movie.
- **Indian Editorial Typography & HUD**:
  - Mix clean serif + handwritten cursive + optional crisp Devanagari/Hinglish accents (e.g., *"Aur Iske Saath..."*, *"2026 — Ek Khoobsurat Safar"*, *"Yaadein Jo Hamesha Rahengi"*, *"Thank You 2026 ❤️ • Welcome 2027 ✨"*).
  - Animated day counter (`001/365` -> `365/365`) and subtle bottom-left month + Indian city location stamps (e.g., `MAR 2026 • BARMER`, `JUN 2026 • AHMEDABAD`).
- **Motion & Transitions**: Spring-physics zoom/pan, real directional motion blur (`@remotion/motion-blur`), optical-flow speed ramps on video clips, whip-pan blur, zoom-through, warm film-burn/light-leak flashes, and bass-reactive micro-shake.
- **Pre-Render Checkpoint**: Show the user a concise summary of:
  1. The 10 analyzed YouTube videos & extracted effects blueprint.
  2. The auto-selected & downloaded Indian song (plus 2 backup options from the library if they want to swap).
  3. The curated photo/clip list.
- **Final Render**: Export `1080x1920` (9:16), `60 FPS`, H.264 (`yuv420p`), `14–16 Mbps` video + `320 kbps` AAC audio, optimized for zero quality loss on Instagram Reels and WhatsApp Status.
