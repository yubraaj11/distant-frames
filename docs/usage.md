# Usage

```bash
distant-frames VIDEO_PATH [OPTIONS]
```

## Options

--8<-- "README.md:options"

!!! note "Raising the threshold keeps more frames"
    A frame is kept when its similarity to the last kept frame falls *below* the threshold. A higher threshold therefore counts more frames as different.

## Examples

--8<-- "README.md:examples"

**Catch text changes on a slide deck or screen recording:**
```bash
distant-frames lecture.mp4 --refine -o slides
```

## From Python

```python
from distant_frames import extract_frames

extract_frames("lecture.mp4", "slides", refine=True)
```

| Parameter | CLI equivalent |
|-----------|----------------|
| `video_path` | `VIDEO_PATH` |
| `output_folder` (required) | `--output` |
| `threshold` | `--threshold` |
| `start_time` | `--start` |
| `open_eyes_only` | `--open-eyes` |
| `refine` | `--refine` |

The function writes the frames to disk, prints its progress, and returns `None`. If the video is missing or cannot be opened, it prints an error and returns without raising.

## From a clone

To run without installing the package:

```bash
git clone https://github.com/yubraaj11/distant-frames.git
cd distant-frames
uv sync --frozen
uv run main.py path/to/video.mp4 -o frames
```
