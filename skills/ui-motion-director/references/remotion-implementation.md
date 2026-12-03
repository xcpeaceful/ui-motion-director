# Remotion Implementation Notes

This reference supplements `SKILL.md`. The installed project's dependencies and current official Remotion documentation are authoritative.

## Project inspection

Before editing, inspect:
- `package.json` and the lockfile.
- Remotion package versions.
- The composition entry point and registered composition IDs.
- Existing scripts and output conventions.
- Existing project changes and assets.

Never assume a composition ID, script name, or API version.

## Screenshot camera design

A reusable screenshot camera may expose a keyframe-based interface such as:

```ts
type CameraState = {
  scale: number;
  centerX: number; // normalized source coordinate, 0..1
  centerY: number; // normalized source coordinate, 0..1
};

type CameraKeyframe = {
  frame: number;
  state: CameraState;
};
```

This is a conceptual design, not a built-in Remotion API. Implement and test it against the installed Remotion version.

Camera requirements:
- Drive animation from Remotion frame state.
- Interpolate scale and position with deliberate easing.
- Preserve source aspect ratio.
- Calculate crop and translation from source and output dimensions.
- Keep the focal target visible throughout the move.
- Ensure adjacent segments share matching end/start states.
- Support a neutral full-frame view and a smooth return to it.

## Composition and render

- Use registered Remotion compositions for deliverables.
- Use frame-based animation and the APIs supported by the installed version.
- Keep text and callout layers independent of screenshot camera transforms.
- Avoid audio tracks unless explicitly requested.
- Render using the actual project scripts or installed CLI.
- Verify the rendered file rather than assuming the command's launch means success.

## Reusing external components

Before reusing an external template or component:
- Inspect its license.
- Check dependency and Remotion version compatibility.
- Check for analytics, network requests, audio, and unrelated features.
- Isolate only what is needed.
- Record source URL, license, version/commit, and local modifications.
