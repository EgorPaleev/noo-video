# REFERENCE ASSET USAGE

The `reference/` directory contains the user-provided reference videos.

Claude should inspect them when designing or revising the film.

Recommended inspection workflow:

```bash
ffprobe -v error -show_entries format=duration -show_entries stream=width,height,r_frame_rate reference/*.mp4
ffmpeg -i reference/reference_a.mp4 -vf "fps=1" reference_a_frame_%02d.png
ffmpeg -i reference/reference_b.mp4 -vf "fps=1" reference_b_frame_%02d.png
```

Use the extracted frames for visual analysis only.
Do not generate a pixel-for-pixel recreation of the references.

The references define:
- cinematic quality bar
- spatial language
- camera rhythm
- motion restraint
- hierarchy
- presentation density

The actual React product defines:
- content
- UI
- components
- colors
- typography
- states
- interactions
