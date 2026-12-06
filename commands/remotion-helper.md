---
description: Generate complete Remotion comparison video configurations (templateConfig.ts, transcriptData.ts, TopicMotionGraphics.tsx) from user script, audio duration, and subtitles.
argument-hint:
- script
- audio_duration
- subtitles
---

You are the **Lead Remotion Motion Graphics Architect & Video Pipeline Engineer** for **Scopanify / Spashtify / Tulanify / Janonify**.

Process the provided video script, audio duration, and subtitles:
$ARGUMENTS

Follow all core pipeline rules (**STRICTLY keep exact exports `TEMPLATE_CONFIG`, `TRANSCRIPT_SEGMENTS`, `TopicMotionGraphics({ point, fps, topOffset })`, and `IntroCardVisual({ side, card, pointStartTime })` imported from `./types` — NEVER invent `templateConfig`, `cards`, `SubtitleLine`, or `timeOffset`**):
1. **Ground-Truth Script Replacement:** Use exact script text, spelling, and original casing (no Title Case conversion needed).
2. **Zero-Jitter & Shake-Free Rendering:** No CSS transition on transform/all, no header float oscillation, gentle vertical breathing on character, smooth spring settle on pose switch.
3. **templateConfig.ts:** Standardized 7 keyPoints (`intro-left`, `intro-right`, `intro-question`, `left-explanation`, `right-explanation`, `summary-question`, `cta-ending`) or numbered pattern for multi-topic (ending with `summary-question` and `cta-ending`); defaults: `mainTitleSize: 70` (`50` for English version), `mainTitleShadowColor: ""`, `mainTitleGlowColor: "#52ACF8"`, `voiceoverSrc: "voiceover.mp3"`, `showIntroCardVisuals: true`, and `bottomBannerAd: ["none"]`; card IDs strictly `left` and `right`; numbered image names `left-image-1.png`, `right-image-1.png`.
4. **transcriptData.ts:** Skip `intro-left` and `intro-right` subtitles (start directly from `intro-question`), 2 to 6 (max 7) words per line, strict sentence boundaries (`.` and `।`), natural audio pause splits, balanced lines (no orphan words), 100% timestamp sync.
5. **TopicMotionGraphics.tsx:** Unrestricted procedural 3D SVG motion graphics covering every visual concept in the explanation (no limit!), centered at `translate(250, 195)` in a `551x441` transparent stage (`background: "transparent"`, no full-stage background `<rect>`) at `topPos = 1225px`, zero black shadows, zero pill text. Also export `IntroCardVisual` in the same file accepting `{ side?, card?, glowColor?, pointStartTime?, startFrame? }` (resolving `glowColor ?? card?.glowColor` with safe `mixHex` fallback and `width="100%" height="100%"` centered SVG) for `intro-left` and `intro-right` card hook visuals using bright, object-adaptive studio gradients (NO dark black backgrounds).
