# Stroke-draw trials (owner's pictures)
Drawn with the `stroke-anime-draw` element (`StrokeAnimeDraw.tsx`) and the tracer `motion-graphics/scripts/image-to-strokes.py` from the claudeskills repo. How to use: `motion-graphics/foundations/stroke-draw-howto.md` there.

| Picture | Source | Strokes JSON | Draw-on GIF (270x480, 15 fps) | Video (540x960, 60 fps, silent) |
|---|---|---|---|---|
| Anime girl with a cat | `anime-picture.jpg` | `anime-strokes.json` (1,876 strokes: 1,578 lines + 298 hatch) | `anime-draw.gif` | `anime-draw.mp4` (9 s of pen strokes + 0.8 s fade-in) |
| Duo portrait (video-style SVG t2) | `duo-t2.svg` (rendered: `duo-t2-render.png`) | `duo-t2-strokes.json` (626 strokes from colour edges) | `duo-t2-draw.gif` | `duo-t2-draw.mp4` (6 s of strokes, then colours fade in) |

The strokes JSON is `{w, h, strokes:[{p:[x,y,...], w:lineWidth, k:0 line|1 hatch, ph:phase 0..2}]}` in source-picture pixels; pass it as the `data` prop with the picture as `image`.
Pictures are the owner's; reuse needs the owner's say-so.
