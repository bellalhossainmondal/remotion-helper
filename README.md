# 🎬 Remotion Helper (Claude Plugin)

Universal AI Video Pipeline Assistant for Remotion comparison videos (**Scopanify • Spashtify • Tulanify • Janonify**).

---

## 📦 What is this Plugin?
This plugin empowers Claude to act as a **Lead Remotion Motion Graphics Architect & Video Pipeline Engineer**. When you provide:
1. **Video Script** (Bengali / Assamese / Hindi / English)
2. **Audio Duration / Details** (e.g., `voiceover.mp3`, duration in seconds)
3. **Subtitles** (`.srt` or timestamped JSON)

Claude automatically generates copy-paste ready code for:
- `src/templateConfig.ts` (with standardized 7-key keyPoints, card metadata, and dynamic audio sources)
- `src/transcriptData.ts` (with 2-6 words per line, sentence boundaries, natural breath pause splits, and exact script text/casing — no Title Case forced)
- `src/components/TopicMotionGraphics.tsx` (with unrestricted procedural 3D SVG animations for every visual explanation concept, zero black shadows, zero pill text, centered at `551x441` stage at `topPos = 1225px`)

---

## 🚀 How to Install in Claude

### Option A: Add GitHub Marketplace (Recommended)
1. In Claude Desktop / Claude Code, open **Plugins → Add marketplace**.
2. Enter `bellalhossainmondal/remotion-helper` and click **Sync**.
3. Or run in Claude Code:
   ```bash
   /plugin install remotion-helper --marketplace bellalhossainmondal/remotion-helper
   ```

### Option B: Upload ZIP
1. In Claude Desktop / Web, open **Settings → Plugins** (or click **Upload a plugin**).
2. Drag and drop `remotion-helper.zip` into the upload box.
3. Click **Upload**.

### Option C: Upload SKILL.md
1. In the plugin upload dialog, browse and select `SKILL.md` (or `remotion-helper.skill`).
2. Click **Upload**.

---

## ⚡ Usage
Once enabled, simply paste your comparison script, audio duration, and SRT into Claude chat or invoke `/remotion-helper`!
