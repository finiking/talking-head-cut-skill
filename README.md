# AI Editing Room Director Skills

Open-source Agent Skills by **Fini (`@FiniYang`)** for turning raw smartphone footage into publish-ready 1080P videos inside an AI editing room (tested end-to-end with **Renoise Cutting Room**).

## Included Skills

| Skill | Use Case | Target Output |
| :--- | :--- | :--- |
| [`skills/viral-ad-clone-director/SKILL.md`](skills/viral-ad-clone-director/SKILL.md) | **Messy desk/phone product clips → 1080P commercial ad** (Before/After split screen, dual-side packaging reference lock, in-room 1080P shot fill-in, 129 BPM beat sync, mobile export) | `23.5s` `16:9` `1080P` H.264 |
| [`skills/talking-head-cut-director/SKILL.md`](skills/talking-head-cut-director/SKILL.md) | Talking-head & avatar rough-cut tightening, silence trimming, B-roll rhythm, subtitle safe-zone QA | `30–60s` `9:16` `1080P` H.264 |

## Quick Start

1. Clone this repository or copy the skill folder you need into your local agent skills directory (`~/.gemini/config/skills/` or `~/.codex/skills/`):

```bash
git clone https://github.com/finiking/talking-head-cut-skill.git
cp -r talking-head-cut-skill/skills/viral-ad-clone-director ~/.codex/skills/
```

2. Shoot 2 short raw smartphone clips (5–8s each) of your product in real everyday clutter + a clean 180-degree rotation.
3. Follow `skills/viral-ad-clone-director/SKILL.md` to crop dual-side product references, generate 2 fill-in 1080P hero/macro shots, and run the 6-segment Cutting Room directive.

## License

MIT
