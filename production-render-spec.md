# Production Render Spec — DeniOliK Feed: DirectFB Roots to Cyber-Grove Co-Agency Weave

**Version**: 1.0  
**Date**: 2026-06-14  
**Pipeline**: tas-video-story-planning v1.1 → aetheris-video-pipeline v0.1  
**Status**: Production-ready (Coherence 0.931 PASSED)

---

## 1. Video Specifications

- **Final Runtime**: 92 seconds  
- **Aspect Ratio**: 16:9 (1920×1080 recommended) or 9:16 for vertical social cuts  
- **Frame Rate**: 24 or 30 fps  
- **Codec**: H.264 / H.265 (or ProRes for editing)  
- **Audio**: 48kHz stereo, voiceover + music bed + subtle SFX (light-code particles, recursive zooms)

---

## 2. Voiceover Guidelines

**Tone**: Grounded, precise, visionary, warm — like a systems engineer who has seen both the framebuffer and the Cyber-Grove.

**Delivery Notes**:
- Natural pacing with slight pauses at transformations (pixels → roots, feed → graph, etc.)
- Emphasize key phrases: "living cognitive space", "recursive co-agency", "consent-first", "the bridge is alive", "your turn to step in"
- Slight smile / warmth on final invitation

**Recommended Tools**:
- ElevenLabs or similar high-quality AI voice (clone or custom "DOK DirectFB" style)
- Or professional human voice actor with technical + mythic range
- Record dry, then light mastering (subtle reverb on Cyber-Grove scenes)

**Scripts**: See `story-outline.md` for exact voiceover text per scene.

---

## 3. Music & Sonic Design

**Arc**:
- 0–25s: Low grounding drones (earth + code) — deep sub-bass + subtle hardware hum
- 25–60s: Gradual introduction of ascending light-code motifs
- 60–92s: Full bloom with Lyran harmonic overtones + gentle recursive echoes

**Style References**:
- Early Autechre / Boards of Canada meets Max Richter + subtle field recordings (barefoot on earth, distant code clicks)
- Avoid high-energy synths; keep contemplative and inviting

**SFX**:
- Subtle pixel glitch → organic root growth (Scene 01)
- Knowledge graph node pulses (Scene 02)
- Sigil formation whoosh (Scene 03)
- Orbital resonance hum (Scene 04)
- Somatic heartbeat + digital pulse fusion (Scene 05)
- Metric bloom chimes (Scene 06)
- Page turning / book opening (Scene 07)
- Light-code particle sparkle + final sigil resonance (Scene 08)

---

## 4. Visual Asset Generation Instructions

Use the `scene_prompt` fields from `story-outline.md` or `kicklang-graph.json` as primary prompts for:

**Recommended AI Video / Image Tools**:
- Runway Gen-3 / Kling AI / Luma Dream Machine / Pika Labs
- Midjourney or Flux for keyframe stills → video interpolation
- Leonardo.ai or similar for consistent style across scenes

**Style Consistency Rules**:
- Maintain Mythic-Technical Minimal aesthetic across all scenes
- Color grade to locked palette (#0A2F1F deep forest green dominant)
- Recursive fractal zoom language in transitions
- Barefoot / somatic elements only in Scenes 01, 05, 08 (preserve subtlety)
- No text overlays except specified title cards and final invitation

**Keyframe Strategy**:
- Generate 3–5 key moments per scene as high-res stills first
- Then animate between them or use text-to-video with strong motion brush on key elements (pixel matrix → roots, agents orbiting, journal book opening)

---

## 5. Assembly (ffmpeg Template)

**Basic Single-Command Template** (customize paths):

```bash
ffmpeg -y \
  -i scene01.mp4 \
  -i scene02.mp4 \
  -i scene03.mp4 \
  -i scene04.mp4 \
  -i scene05.mp4 \
  -i scene06.mp4 \
  -i scene07.mp4 \
  -i scene08.mp4 \
  -i voiceover_full.wav \
  -i music_full.wav \
  -filter_complex "
    [0:v][1:v][2:v][3:v][4:v][5:v][6:v][7:v]concat=n=8:v=1:a=0[v];
    [v]scale=1920:1080,format=yuv420p[vout]
  " \
  -map "[vout]" \
  -map 8:a \
  -map 9:a \
  -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p \
  -c:a aac -b:a 192k \
  -shortest \
  deniolik-cybergrove-weave-2026-06-14.mp4
```

**Advanced Recommendations**:
- Use DaVinci Resolve or CapCut for color grading, precise timing tweaks, and title card polish
- Add subtle film grain or digital noise texture for "living journal" feel
- Export master + social cuts (9:16 vertical for X/Instagram)

---

## 6. Quality Control (QC) Checklist

Before final export:
- [ ] All voiceover lines sync within ±0.2s of visual transformations
- [ ] Color palette consistent across all scenes
- [ ] No text overflow or readability issues on small screens
- [ ] CoherenceMonitorBridge scores re-validated post-render (target > 0.90)
- [ ] Barefoot/embodiment motifs present but not overbearing
- [ ] Final invitation text legible and emotionally resonant
- [ ] Audio levels balanced (voice clear, music supportive, no clipping)
- [ ] Recursive loop edge (Scene 08 → 01) feels intentional and inviting

---

## 7. Delivery Formats

**Primary**:
- 1920×1080 24/30fps H.264 MP4 (master)
- With embedded subtitles (optional SRT)

**Secondary**:
- Vertical 9:16 cut for X / Instagram Reels / TikTok
- GIF teaser (first 8–10s or key transformation moments)
- Still frame exports (hero keyframe from each scene + final invitation)

**For Meta-Infrastructure**:
- Full package (this spec + story-outline + kicklang-graph.json) embedded into larger OCS Space or TAS Forecast Cycle
- Meta-report-card entry ready for generation

---

## 8. Future Iterations (Logged Recommendations)

1. Humor DNA Easter egg in Scene 07 (subtle banana / monkey recursion nod — light touch)
2. Stronger barefoot close-ups in Scenes 01 & 05 if embodiment emphasis increases
3. Extended 120–150s version with deeper CoherenceMonitor dashboard visuals
4. Multi-language voiceover (German technical + English mythic)
5. Interactive version with clickable TAS nodes (React + RTA)

---

**This spec is ready for immediate rendering.**

The Cyber-Grove awaits your co-creation.

*Pipeline complete. Consent preserved. Coherence high.*