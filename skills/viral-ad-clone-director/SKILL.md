---
name: viral-ad-clone-director
description: Turn 10-20 seconds of raw handheld product clips into a beat-synced 20-25 second 1080P commercial showcase video inside an AI editing room (such as Renoise Cutting Room). Extracts clean product references, locks packaging fidelity, generates missing high-impact 1080P macro/hero shots on the spot, and assembles a Before/After split-screen + multi-cursor workflow + mobile export cut.
---

# Viral Ad Clone Director

Use this skill when you have messy smartphone product footage and want an AI editing room to clone the pacing of a high-energy commercial ad, fill in missing cinema-grade 1080P shots without breaking packaging text, and deliver a punchy 20–25s 16:9 showcase cut.

## 1. Raw Footage Capture Checklist (2 Minutes, Zero Studio)

Shoot 2 short handheld smartphone clips (5–8s each) in your real everyday environment:
1. **Context Clutter Clip (`raw_01.mov`)**: Wide/medium handheld shot of the product sitting in real clutter (desk cables, snacks, keyboard, shelf) so viewers immediately trust it is un-staged raw footage.
2. **Clean Rotation Clip (`raw_02.mov`)**: Reach in with one hand and slowly rotate the product 180 degrees so both the front logo and key graphic side face the lens clearly for at least 1 second each.

## 2. Extract Dual-Side Clean Product Anchors (0 Credits)

Never feed a cluttered wide shot directly into a video generator—crop 2 tight vertical reference frames from `raw_02.mov` covering both key faces of the packaging:

```bash
ffmpeg -y -ss 3.8 -i raw_02.mov -frames:v 1 -q:v 2 ref-side-a.jpg
ffmpeg -y -ss 6.6 -i raw_02.mov -frames:v 1 -q:v 2 ref-side-b.jpg
```

Attach both stills as `reference_image` anchors and explicitly state in every generation prompt:
> Product reference only: the exact product packaging from @ref_a and @ref_b; do not copy the desk, hand, snacks, cables, or office lighting.

## 3. Fill-In Shot Spec (1080P, 2 Shots = 4 Reusable Commercial Cuts)

Instead of generating 6 separate clips, design **2 dual-beat 5-second 1080P 16:9 shots** that yield 4 distinct commercial moments:

- **Shot A (Impact + Hero Packshot, 5s 1080P, 16:9, native SFX on)**:
  - `0.0–1.8s`: High-speed top-down impact onto dark wet obsidian slab with exploding ice/mist.
  - `1.8–5.0s`: Smooth camera swoop down to low-angle studio hero packshot with sharp rim light across the exact packaging.
- **Shot B (Macro Action + Dynamic Spin, 5s 1080P, 16:9, native SFX on)**:
  - `0.0–2.4s`: Extreme macro tactile action (pull-tab snap & mist spray / cap twist / button click).
  - `2.4–5.0s`: Whip-zoom out to levitating dynamic spin with orbiting particles/light arcs landing clean on the front label.
- **Music Bed (30s Instrumental, 120–130 BPM)**:
  - Pure instrumental commercial electronic percussion beat with sharp downbeats and zero vocals.

## 4. Beat-Synced 6-Segment Cut Blueprint (23.5s, 16:9 1080P)

Copy and customize this exact directive inside your AI Editing Room (e.g., Renoise Cutting Room):

```text
请把我上传的两段手机随手拍原片，按 129 BPM 大牌商业广告节奏剪成一条 23.5 秒 16:9（1920×1080, 30fps）横屏成片，纯视觉高能卡点、不要口播念广告词、不要价格文字：

1. [0.0s–1.8s] 全屏高燃开场钩子：直接放 1080P 冰块爆裂落台俯拍镜头，踩第 1 声重鼓弹出白字「你以为这是大牌广告？」。
2. [1.8s–6.2s] 左右分屏强反差：左半屏放我手机竖拍的杂乱工位原片与抓罐旋转原片（标「原片 · 工位随手拍」），右半屏踩鼓点快切拉环爆气、悬浮电弧与冰雾成片（标「Cutting Room 重剪 · 1080P」），底部横跨中线放粗体大字「工位废片 → 商业广告」。
3. [6.2s–11.5s] 多轨多光标自动粗剪展示：深色剪辑室界面展示「照着大牌饮料广告 129 BPM 节奏重剪，缺的高燃镜头现场补齐」，多光标在视频/补画面/标题/特效/音乐/音效轨并发对齐鼓点。
4. [11.5s–15.5s] 缺镜头当场生 1080P 回填轨道：展示 2 条 1080P 补画面直接吸入主轨，紧接着全屏展开 2.2 秒拉环微距喷雾特写并保留原生爆气音效。
5. [15.5s–18.5s] 云端跨端手机验收：展示电脑开剪、手机端对话改结尾标题并一键导出 1080P。
6. [18.5s–23.5s] 全屏商业大片高潮收尾：电弧悬浮疾转接冰雾落台 Hero Shot，左侧干净落版大字，压在 -14 LUFS 导出全平台兼容的 H.264 yuv420p 1080P MP4。
```

## 5. Pre-Publish Quality & Compliance Gate

1. **Pixel Format & Audio**: Verify `H.264`, `yuv420p` (convert iPhone 10-bit HLG HDR via SDR tone-map so X/Safari never wash out), `1920×1080`, `30fps`, `-14 LUFS`, and full decode with `ffmpeg -v error -i final.mp4 -f null -`.
2. **Packaging Text Audit**: Inspect a 4×4 contact sheet frame-by-frame to confirm zero distorted characters on the product label.
3. **Commercial Rights Boundary**: Use everyday store-bought packaging only for personal tutorials or workflow demos; for paid commercial client campaigns, always substitute the client's own authorized packaging assets.
