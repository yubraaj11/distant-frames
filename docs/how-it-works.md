# How it works

1. **Sample.** One frame is taken per second of video, beginning at `--start`. The first sampled frame is always a candidate for saving.
2. **Compare.** Each sample is compared with the last frame that was *saved*, not with the previous sample. A slow drift can therefore build up until it counts as a change.
3. **Decide.** If the similarity is below `--threshold`, the frame is saved. Otherwise it is skipped, unless `--refine` promotes it.
4. **Filter.** With `--open-eyes`, a frame is saved only if a face with two open eyes is detected in it.

## The similarity score

Both frames are converted to HSV, and their normalized hue and saturation histograms are correlated. A score of 1.0 means the histograms match.

This is cheap and tolerates lighting changes, but it has a blind spot. Slides and other flat graphics have very little saturation, so two different slides can score as identical. In one measured case, a text change between two slides scored exactly 1.000.

## Refinement

`--refine` covers that blind spot by giving skipped frames a second look:

1. **Guard.** The picture is divided into an 8×8 grid. The second look happens only if at least one tile changed sharply in colour.
2. **Descriptor.** Mostly flat pictures, such as slides, are compared with HOG. Textured pictures, such as camera footage, are compared with ORB keypoints.
3. **Settle.** A frame judged different is held until the picture stops moving, so an animated slide is saved once in its finished state. If motion never stops, the frame is saved anyway after a few more samples.

Without `--open-eyes`, refinement only adds frames to what the same run would save without it.

Use it for slide decks, screen recordings and motion graphics.

## Limitations

- **Refined frames can lag** the change that caused them by a second or two, because they wait for motion to stop.
- **The first frame is not checked for motion.** A video that opens mid-animation can give a half-drawn first frame.
- **Frames can be caught mid-transition** when the histogram itself detects the change, because they are saved immediately.
- **`--refine` is untested on camera footage.** The ORB comparison has not yet run against real footage, and the refinement cutoffs were tuned on synthetic clips.
- **No setting is right for every video.** An element moving within a busy slide and a small text change on an empty one can look equally different.
