# Storyboard page

Publish one page (an Artifact where available, otherwise `trailer/storyboard.html`). It's a production board: someone should be able to build the video from it alone.

## Sections, in order

1. **Slate**
   - Eyebrow: project name, "Trailer storyboard", draft number
   - Big title: the project name set in the display face
   - Lede of 2 or 3 sentences naming the signature facts the frames use
   - Meta row: Runtime, Format, Frame rate, Shots, Render (HyperFrames + GSAP)

2. **Timeline bar**
   One segment per shot, `flex-grow` equal to its duration, top border in the shot's key color, each linking to its card.

3. **Shot cards**, in a 3 / 2 / 1 column grid by width. Each card has:
   - A sketch frame at the video's aspect ratio, drawn on canvas with the project's real shapes and colors, plus a timecode badge (`0:03 to 0:06 · 3s`)
   - Shot number and title (numbering is fine because the order is real)
   - **Action**: what happens, with real values
   - **Motion**: property, from and to, ease, duration (`y: 110% to 72%, power3.out, 1.2 s`)
   - **On screen**: exact caption text, in the mono face and the shot's color
   - **Audio**: one line

4. **Inspiration**
   One column per source. A status line (`read directly`, `read via search` or `not reached`), what was taken from it and where it shows up (by shot number). Be honest about sources you couldn't reach.

5. **Palette**
   Swatches pulled from the project, each with its hex value and role.

6. **Type**
   Three samples: display, body, data (mono). Avoid the default AI-looking faces. A condensed heavy display face with a monospace for data works well for games and dev tools.

7. **Build notes**
   A short numbered list: composition structure, which project code to reuse for drawing, how the source aspect ratio maps onto the video frame, audio tempo and cut rhythm.

8. **Sources**
   Links for everything cited.

## Sketch frames

- Draw in a fixed logical space (for example 270 × 480 for 9:16) and scale it to the canvas with `setTransform`, multiplied by devicePixelRatio.
- Use a seeded random function for star fields and scatter, so frames look the same on every load.
- Redraw after `document.fonts.load(...)` resolves and on resize (ResizeObserver).
- Frames must look complete when the page loads. No animation is needed on the board.

## Writing

Plain, active sentences. Real numbers over adjectives. No lorem ipsum.
