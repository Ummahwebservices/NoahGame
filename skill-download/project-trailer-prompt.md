# Project trailer prompt

Copy everything below the line into Claude Code from inside the project you want a trailer for. Fill in the brackets first. Delete any line you don't need.

---

Make a short motion design trailer for this project, rendered to MP4 with HyperFrames.

**Inputs**
- Inspiration sites: [site1.com, site2.com, site3.com]
- Format: [9:16 vertical 1080×1920 | 16:9 1920×1080 | 1:1 1080×1080]
- Length: [30 to 45] seconds at 30 fps
- Tone: [e.g. "dark arcade trailer, big display type, mono captions"]
- Audience and where it will be posted: [e.g. X launch post]

**Step 1: Understand the project**
Read the repo. Pull out the real material a trailer can show: product name, core loop or main feature, visual assets (shapes, colors, logos, screenshots), and concrete numbers or terms only this project has. Use those facts everywhere. Never invent features.

**Step 2: Gather inspiration**
Try to open each inspiration site. If a site is blocked or can't be found, say so plainly, then use web search for published reports or write-ups about it. Only credit a site with ideas you actually saw from it. Label anything else as your own direction.

**Step 3: Storyboard (stop for my approval)**
Publish a storyboard page with:
- A slate: runtime, format, fps, shot count
- A timeline bar with each shot sized by its duration
- One card per shot: timecode, title, a sketch frame drawn with the project's real assets, action, motion (eases and timings), on-screen text, audio cue
- An inspiration section: what each source contributed and whether I could reach it
- Palette taken from the project, a type pairing (display, body, data) and build notes
Then stop and ask whether to build it.

**Step 4: Build the motion design**
- Scaffold with `npx hyperframes init trailer --non-interactive`, separate from the app's code.
- Store fonts locally in `trailer/fonts/` with `@font-face`. Store GSAP locally in `trailer/vendor/`, because the render browser may not reach CDNs.
- One paused GSAP timeline registered on `window.__timelines["main"]`. Register it only after fonts load.
- Deterministic only: no `Math.random`, no clocks, no network at render time. Use a seeded hash for anything random-looking.
- For game-like or particle-heavy scenes, draw on one full-frame canvas from a pure `draw(t)` function driven by a proxy tween. Compute positions from time, never by accumulating frame to frame.
- Keep numbers consistent across shots (scores, counters, lives).

**Step 5: Verify and render**
- `npx hyperframes lint`, then `npx hyperframes check` until it passes. If you see `gsap is not defined` or a failed request, a dependency is still loading from the network.
- `npx hyperframes snapshot --at <one time per shot>` and look at the contact sheet. Fix overflow, clipped type, blank frames and mismatched numbers.
- `npx hyperframes render --fps 30 --quality looks --output renders/trailer.mp4`
- Confirm duration, size and fps with `ffprobe`. Pull a few frames from the MP4 and look at them.

**Step 6: Deliver**
Send me the MP4. List every place the video differs from the storyboard and why. Say whether it has audio. Commit `trailer/` to a new branch and push it.
