# Stage 3: DaVinci Resolve

Not reached yet (**Told**). Everything here is **Plan**.

Resolve takes the place of After Effects in this project: the Fusion page for effects and compositing, the Color page for grading, and the Edit page for the cut.

## Hand-over from Blender

1. Render an image sequence, not a movie file, so a crash costs one frame rather than the whole render.
2. OpenEXR keeps more color information for grading. Multilayer EXR also carries separate passes.
3. Use the same frame rate in Studio, Blender and Resolve. Set it in Resolve before importing; it is hard to change later.

## Color

Community guides do not agree on one setup. Two common ones:

| Setup | Idea |
|---|---|
| ACES | Tell Resolve what color space the EXR is in, grade in ACEScct, output Rec.709 |
| Color managed | Grade in DaVinci Wide Gamut, transform at the end |

Pick one, test it on a single frame, and compare with Blender's own preview.

## Passes in Fusion

A community guide uses Fusion's Swizzler node to pull layers out of a multilayer EXR. Not tested here.

## Record in the log

Resolve version, project settings, color setup, node graph screenshot, export settings.
