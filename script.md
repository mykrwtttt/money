# ANIME SHORTS — START-TO-DRIVE PRODUCTION PLAYBOOK

This file is the compact execution checklist for `skill.md`.

## Trigger
User types: **start**

Default output: one polished 30–60s vertical anime Short, 9:16, 1080x1920 where source quality permits, H.264/AAC MP4, custom licensed font, word-by-word captions timed to milliseconds, saved to Google Drive.

## Pipeline

1. **Trend research**
   - Search current Shorts/Reels/TikTok trends and anime communities.
   - Record links, dates, observed engagement evidence, anime/character, episode, and scene.
   - Rank by hook clarity, emotional impact, visual readability, current trend evidence, and rights confidence.
   - Choose the strongest viable candidate automatically.

2. **Chrome automation**
   - Use Puppeteer to control Chrome for searching, navigating public pages, collecting visible information, and opening official/creator source pages.
   - Respect website terms, login boundaries, robots/access restrictions, and download permissions.
   - Do not use browser automation to evade restrictions.

3. **Footage retrieval**
   - Confirm user ownership or explicit reuse/download permission before retrieving.
   - Use `yt-dlp` or another downloader only for authorized content.
   - Never use downloader websites or tools to rip copyrighted anime uploads without permission; never bypass DRM, paywalls, or access controls.
   - If footage is not cleared, switch to a rights-cleared alternative.
   - Record source URL, owner/creator, license/permission, commercial use, modifications, attribution, and date checked.

4. **FFmpeg edit**
   - Use FFmpeg for cutting, scaling/cropping, compositing, transitions, audio mixing, subtitle burn-in, and final export.
   - Make a deliberate short-form edit with a strong first-second hook, tight pacing, readable action, and a satisfying payoff.
   - Use a licensed custom font; keep important action inside the vertical safe area.

5. **Word-level captions**
   - Transcribe with WhisperX, whisper.cpp word timestamps, stable-ts, or equivalent.
   - Use forced alignment when needed.
   - Export per-word start/end values with millisecond precision to JSON and/or ASS.
   - Render via FFmpeg/libass. One word at a time by default; use short phrases only when needed for readability.
   - Never distribute words evenly across a sentence as a substitute for alignment.
   - Proofread and manually fix timing errors.

6. **Quality assurance**
   - Inspect the full render, not just a thumbnail.
   - Verify caption sync, spelling, font rendering, crop, audio clarity, pacing, black/frozen frames, encoding, resolution, frame rate, and duration.
   - Correct problems and re-render.

7. **Google Drive delivery**
   - Upload final MP4 to configured Drive folder `Anime Shorts`.
   - Include transcript/timing data, edit manifest, and rights/attribution notes.
   - Use connected Drive integration or user-configured OAuth/API access. Never expose or commit credentials.
   - Confirm upload before returning the share link. If Drive is unavailable, report that plainly and retain the local output.

## FFmpeg export target
- Container: MP4
- Video: H.264, 1080x1920 where source permits, 30/60 fps matching source
- Audio: AAC, clear dialogue, no clipping
- Use quality-oriented CRF/bitrate and `yuv420p`; enable fast-start metadata.
- Preserve aspect ratio; never stretch source footage.

## Final response format
- Viral moment selected (anime + scene)
- Runtime and export specs
- Caption method: word-level, millisecond-aligned
- Rights status summary
- Google Drive link (only after verified upload)
- Mention any blocker briefly; no fake success claims.
