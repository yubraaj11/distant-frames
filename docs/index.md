---
title: Home
hide:
  - navigation
---

# ![distant-frames](assets/banner-light.svg#only-light){ width="100%" } ![distant-frames](assets/banner-dark.svg#only-dark){ width="100%" }

**distant-frames** extracts the visually distinct frames from a video. It samples one frame per second and keeps a frame only when it differs enough from the last frame it kept.

## Install

Requires Python 3.12 or higher.

```bash
pip install distant-frames
```

Or, in a project managed by uv:

```bash
uv add distant-frames
```

## Run it

```bash
distant-frames my_video.mp4 -o frames
```

Each kept frame is written as a JPEG named after the video and its timestamp in seconds, for example `frames/my_video_frame_12.0.jpg`.

## Next

- [Usage](usage.md): every option, with examples, and calling it from Python.
- [How it works](how-it-works.md): what counts as "different", and when to use `--refine`.
