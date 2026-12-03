# UI Motion Director

**Static Screenshots. Cinematic Stories.**

[简体中文](README_zh.md)

UI Motion Director is an AI-powered product-video direction Skill. Give an AI coding agent a set of product screenshots and a short description. It analyzes the visible interface, plans a concise story, designs camera movement and motion graphics, then builds and renders a polished video with Remotion.

## Why UI Motion Director?

This is not simply an image slideshow maker. It treats screenshots as visual source material and applies product-video direction:

- **AI-directed storytelling** — Understands the product brief and visible UI, then arranges screenshots into a coherent story.
- **Cinematic UI camera** — Uses controlled zoom-ins, pans, close-ups, and returns to full-screen views to guide attention.
- **Purposeful motion design** — Adds restrained transitions, titles, labels, highlights, and layered compositions.
- **Screenshot-first workflow** — Starts with screenshots and a short brief; no timeline editing or formal storyboard file required.
- **Local Remotion rendering** — Builds the video with Remotion instead of requiring a cloud video-generation API or dedicated GPU.

## What You Need

- An AI coding agent that can read/write workspace files and run terminal commands.
- Node.js and npm.
- Internet access for initial npm package installation.
- A Remotion-compatible rendering environment. Some Linux environments may need additional system packages.

No Python environment, AI API key, database, fixed local path, or separate specialist Skill is required.

## Quick Start

Install the Skill using your agent's supported Skill installation workflow. The Skill entry point is:

```text
skills/ui-motion-director/SKILL.md
```

Then provide screenshots and a short prompt, for example:

```text
Use UI Motion Director to create a 40-second vertical product video.

These screenshots show my AI finance intelligence platform. It collects
financial news, highlights important information, and creates daily briefs.

Use a premium dark visual style, smooth zoom-ins, close-ups, and elegant
transitions. Output 9:16 MP4. No voiceover or music.
```

Upload screenshots directly in the agent conversation, or provide a local folder path. Add a short description of the product and the desired video style. No storyboard or JSON configuration is needed.

## Default Output

| Setting | Default |
|---|---|
| Aspect ratio | 9:16 vertical |
| Resolution | 1080 × 1920 |
| Frame rate | 30 fps |
| Duration | 30–45 seconds |
| Format | MP4 (H.264) |
| Audio | Silent by default |
| Style | Clean, modern product showcase |

Use 16:9 for desktop presentations, YouTube, or website videos when appropriate. The user can override any default.

## Repository Layout

```text
ui-motion-director/
├── README.md
├── README_zh.md
├── skills/
│   └── ui-motion-director/
│       ├── SKILL.md
│       ├── README.md
│       └── references/
├── examples/
│   ├── example-brief.md
│   └── demo-screenshots/
├── assets/
├── LICENSE
```

A real demo video is intentionally not included in this starter package. Add `assets/demo-video.mp4` after rendering and reviewing an authentic sample.

## Safety and Accuracy

- Preserve original screenshots; never overwrite source files.
- Do not invent product features, metrics, customer claims, or interface elements.
- Distinguish visible evidence from claims explicitly supplied by the user.
- Inspect existing projects before modifying them; never reset or overwrite unrelated work.
- Report actual render and quality-check results. Never claim success without verifying the output.
- Users are responsible for complying with Remotion's licensing terms.

## Documentation

- [Skill instructions](skills/ui-motion-director/SKILL.md)
- [Skill overview](skills/ui-motion-director/README.md)
- [Example brief](examples/example-brief.md)
- [Remotion implementation notes](skills/ui-motion-director/references/remotion-implementation.md)
- [Shot planning guide](skills/ui-motion-director/references/shot-planning.md)

## License

MIT License. See [LICENSE](LICENSE).
