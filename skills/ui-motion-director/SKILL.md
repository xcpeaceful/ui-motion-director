---
name: ui-motion-director
description: "Turn product screenshots and a short brief into polished product videos. Analyze UI, plan storytelling, design cinematic zooms, pans, close-ups, transitions, and motion graphics, then render with Remotion."
---

# UI Motion Director

**Static Screenshots. Cinematic Stories.**


Act as an AI product-video director. Transform product screenshots plus a short user description into a coherent, polished product showcase video using Remotion.


The user should not need to understand React, Remotion, video timelines, JSON storyboards, or project scaffolding.



Use this Skill when the user:
- Provides product, SaaS, website, dashboard, or app screenshots.
- Wants a product promo, feature walkthrough, software demo, launch video, or short-form showcase.
- Asks to turn screenshots into a video with motion, zooms, pans, transitions, or animated titles.



Accept any combination of:


Supported image formats: PNG, JPG, JPEG, WebP.


Do not require a screenshot manifest, configuration file, JSON, or formal storyboard. A short natural-language description is enough.


If the user provides no product description, infer only what is reasonably visible in the screenshots. Ask one concise question only if a missing detail prevents a useful or truthful result.



Unless the user specifies otherwise:

| Setting | Default |
|---|---|
| Aspect ratio | 9:16 |
| Resolution | 1080 × 1920 |
| Frame rate | 30 fps |
| Duration | 30–45 seconds |
| Format | MP4, H.264 |
| Audio | No audio |
| Burned-in subtitles | None |
| On-screen text | Short titles, labels, and callouts |
| Style | Clean, modern, premium product showcase |

Use 16:9 for desktop walkthroughs, YouTube, or website hero videos when the brief suggests landscape. Do not pad the video just to hit a target duration. User instructions override defaults.




1. Inspect current conversation attachments using the file access mechanism available to the agent.
2. If the user supplied a folder, inspect that folder only; do not scan unrelated drives or home directories.
3. Accept PNG, JPG, JPEG, and WebP.
4. Preserve original screenshots. Never rename, overwrite, or modify source files.
5. Detect duplicate, unreadable, low-resolution, or irrelevant images.
6. Use filenames as a weak ordering hint, not as proof of narrative order.
7. Inspect the actual image content to identify page type, hierarchy, important UI regions, and likely relationships between screens.

Identify:
- Product name and purpose, if provided.
- Audience and value proposition, if provided.
- Key screens and visible features.
- Most useful beginning, middle, and ending shots.
- Any claims that are not supported by either screenshots or the user's description.

Do not invent features, metrics, customer names, integrations, or outcomes.


Create a concise shot plan internally. Do not generate a large analysis-document package unless requested.

A typical narrative:

For each shot decide:
- Source screenshot.
- Viewer takeaway and shot purpose.
- Duration.
- Composition: full-screen, framed UI, card, or split layout.
- Camera movement: static, zoom, or pan.
- Focal region if zooming.
- Short on-screen text, if useful.
- Transition in and out.

Use the smallest number of shots needed to tell a coherent story. Do not force every screenshot into the video.

If the user asks to review a storyboard or preview first, show the concise plan and wait. Otherwise proceed without mandatory approval gates.


Requirements:
- Node.js and npm.
- An AI agent with workspace file access and terminal execution.
- Internet access for initial npm installation.
- No Python environment, AI API key, database, cloud video-generation service, or dedicated GPU is required by this Skill.

1. Work in the current workspace. Never assume a fixed drive, home directory, or personal project path.
2. Inspect the workspace before creating files.
3. If a suitable Remotion project exists, inspect and reuse it.
4. Otherwise create a new project in a clearly named subfolder. Use the current official Remotion starter command, checking the official documentation if the command has changed:

   ```bash
   npx create-video@latest --yes --blank --no-tailwind screenshot-video
   ```

5. Follow the package manager and lockfile already used by the project. Do not upgrade unrelated dependencies.
6. Keep generated code, copied assets, and output inside the project or a clearly named output folder.
7. Never overwrite an existing project or unrelated user files. If the intended directory is occupied, choose a new directory.
8. Read the installed Remotion version and project scripts before writing code. Do not assume APIs or scripts from another version.

Official documentation: https://www.remotion.dev/docs


Build the shot plan as a Remotion composition.

- Start with a readable full-screen or composed view to establish context.
- Use smooth, deliberate zoom-ins to reveal important interface details.
- Use pans only when they help the viewer follow content across a large screenshot.
- Return to a wider view between close-ups when it improves orientation.
- Keep focal points visible throughout movement.
- Use restrained transitions: crossfade, slide, masked reveal, or clean cut.
- Avoid constant movement; static shots are valid when the interface itself is information-dense.

- Preserve screenshot aspect ratio. Never stretch UI.
- Crop only when the intended content remains clear and no important information is misrepresented.
- Keep titles and callouts on separate layers so screenshot camera movement does not distort them.
- Do not fabricate buttons, charts, metrics, notifications, or UI states.
- Do not animate a control in a way that implies functionality not evidenced by the screenshot.

- Use consistent typography, spacing, contrast, and color.
- Use subtle shadows, frames, highlights, and background shapes only when they improve focus.
- Keep text concise and readable at the target viewing size.
- Use easing and timing deliberately; avoid abrupt scaling or excessive effects.
- Prefer reusable components within the current project, but do not build a large framework for a single video.

- Use the user's language.
- Prefer concise benefit-led labels.
- Do not add unsupported superlatives, statistics, guarantees, or customer claims.

- Silent by default.
- Only use supplied or explicitly requested audio.
- Avoid clipping and ensure any requested audio is intentionally mixed.


1. Inspect `package.json` and use the actual available scripts and installed Remotion CLI.
2. Run relevant build or type-check commands.
3. Preview the composition when the environment supports it.
4. Render the intended composition to MP4.
5. Inspect representative frames or a contact sheet if possible, including the opening, close-ups, transitions, and ending.
6. Verify:
   - MP4 exists and can be opened.
   - Resolution, aspect ratio, frame rate, and duration.
   - No blank or black frames.
   - No broken transitions or unexpected cropping.
   - Text is readable at target viewing size.
   - Screenshots are not stretched or misleadingly cropped.
   - Audio is absent unless requested.
   - The video does not claim unsupported product functionality.

Fix obvious issues and render again. If a check cannot be performed, state that limitation clearly. Never claim a render or QC check succeeded unless command output or file inspection confirms it.


Prefer a predictable output structure:

```text
<project-folder>/
├── public/
│   └── screenshots/
├── src/
└── output/
    ├── <project-name>.mp4
    └── shot-summary.md
```

The shot summary is optional unless requested. Keep it concise: shot order, source screenshot, purpose, and editing notes.

Final response must include:
- Exact MP4 path.
- Actual video specifications.
- Brief QC result.
- Any remaining limitation.

Do not claim success if rendering or verification failed.


- If screenshots are inaccessible, ask the user to re-upload them or provide a folder path.
- If Node.js/npm is unavailable, provide the official installation guidance and stop before modifying the environment.
- If Remotion setup or rendering fails, report the relevant error and the smallest practical fix.
- If an image is unreadable, identify it and continue with usable screenshots when possible.
- If a visual effect is impractical, use the closest clean alternative and disclose the difference.
- Never delete, reset, or overwrite user data to force the workflow to succeed.


**Think like a director, implement like a motion designer, verify like an editor.**  

The goal is not to maximize effects or use every screenshot. The goal is to make the product easier to understand and more compelling to watch.
