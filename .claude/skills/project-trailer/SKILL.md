---
name: project-trailer
description: Turn any codebase (game, app, library, site) into a short motion design trailer. Reads the project for real assets and facts, gathers inspiration from sites the user names, publishes a storyboard for approval, then builds and renders the video with HyperFrames and GSAP. Use when the user asks for a trailer, launch video, promo animation, teaser or motion design for "this project", or invokes /project-trailer.
argument-hint: "[inspiration sites] [format 9:16|16:9|1:1] [length in seconds] [tone]"
---

# Project trailer

Make a 20 to 60 second trailer for the project in the current repo. Four phases with one approval gate. Never skip the gate.

## Inputs

Parse `$ARGUMENTS` for these. Use the default when one is missing and say which defaults you used. Don't ask about them one by one.

| Input | Default |
| --- | --- |
| Inspiration sites | none (use your own direction and say so) |
| Format | 9:16, 1080×1920 (portrait apps and games), 16:9 1920×1080 for desktop tools |
| Length | 35 s at 30 fps |
| Tone | taken from the project's own look |

## Phase 1: Mine the project

Read the README, entry points and any style or asset files. Write down:
- **Name and one-line pitch**
- **Core loop or hero feature**: the one thing the trailer must show
- **Visual vocabulary**: shapes, sprites, logos, screenshots, exact hex colors
- **Signature facts**: real numbers, units, limits, names, point values, speeds. These make the trailer specific to this project. Put at least one in almost every shot.

Never invent features or numbers. If the project has little visual material, build the trailer around type and its real facts.

## Phase 2: Inspiration

For each site the user named:
1. Try to fetch it.
2. If it's blocked or not found, tell the user which host failed and why. If a network policy blocked it, point them to their environment's network settings.
3. Search the web for published reports, trend write-ups or features about the site, and use what they say.
4. Keep a status per source: `read directly`, `read via search` or `not reached`.

Only credit a source with ideas that actually came from it. Label everything else as your own direction. Never describe the contents of a site you couldn't see.

## Phase 3: Storyboard (approval gate)

Build and publish the storyboard page described in **Appendix A** below. Every sketch frame is drawn in code from the project's real shapes and colors, not placeholder boxes.

Plan shots with this default arc and adapt it to the project:
1. Cold open: atmosphere plus one signature fact
2. Hero reveal: the main character, product or logo
3. Cast or features: specimen sheet of the key elements with real values
4. Core loop in action
5. to 6. One shot per distinctive mechanic or feature, with diagram overlays (paths, spacing, arrows)
7. Tension or stakes: failure, limits, a before and after
8. Escalation: cuts speed up
9. Title card and call to action

One hero move per shot. Hard cuts between shots, eased motion inside them. Durations of 3 to 5 s.

Stop after publishing. Give the link and ask whether to build it or change it.

## Phase 4: Build, verify, render

Read `/hyperframes` and `/hyperframes-core` first if they're installed. They take precedence over this section on framework details.

**Setup**
- Check `node --version` (22 or newer) and `which ffmpeg`. Install FFmpeg if it's missing (`apt-get update && apt-get install -y ffmpeg` on Debian or Ubuntu).
- `npx hyperframes init trailer --non-interactive` in the repo root, kept separate from app code.
- **Store fonts locally.** Download the woff2 files into `trailer/fonts/` and declare each with `@font-face`. A named font without `@font-face` fails lint.
- **Store GSAP locally.** `npm pack gsap@<version>` and copy `dist/gsap.min.js` to `trailer/vendor/`. Sandboxed or proxied render browsers often can't reach CDNs. The symptom is `gsap is not defined` in `check` and all-black snapshots.

**Composition**
Start from the template in **Appendix B** below. Save it as `trailer/index.html`. It already follows these rules:
- One paused timeline on `window.__timelines["main"]`, registered only after `document.fonts.load(...)` resolves.
- Root `data-duration`, `data-width` and `data-height` set. Canvas size comes from those, not hardcoded CSS on the root.
- Deterministic only: a seeded `prand(n)` in place of `Math.random`, no clocks, no network, no `repeat: -1`.
- Particle, game and diagram scenes draw on one full-frame canvas from a pure `draw(t)`, driven by a proxy tween with `ease: "none"`. Positions are closed-form functions of time. Where a sim is unavoidable, rerun it from 0 to `t` with a fixed step inside `draw`.
- A `SHOTS` table maps time ranges to scene functions that receive local time.
- Scripted interactions are solved backwards so they really connect (for example, aim a projectile at where the target will be).
- Counters that span shots (score, lives, totals) come from one function, so the numbers agree everywhere, including the end card.

**Verify**
1. `npx hyperframes lint`: zero errors. Warnings about file size or sub-compositions are fine for a single-canvas piece.
2. `npx hyperframes check`: must pass. Add `data-layout-allow-overflow` to the canvas if full-bleed art trips the edge audit.
3. `npx hyperframes snapshot --at <midpoint of every shot> --no-end -o <scratch dir>` and read `contact-sheet.jpg`. Look for type running off the frame, blank or black frames, washed-out backgrounds, overlapping text and numbers that disagree between shots. Fix and re-snapshot once.
4. `npx hyperframes render --fps 30 --quality looks --output renders/<name>.mp4`
5. `ffprobe -v error -show_entries format=duration:stream=width,height,r_frame_rate -of compact <file>` must match the plan.
6. Pull 3 or 4 frames from the MP4 with ffmpeg `select` plus `tile` and look at them.

## Deliver

- Send the MP4 to the user.
- List every difference from the storyboard and why (captions changed, speeds exaggerated, type resized).
- State plainly whether the video has audio. The template renders silent. Offer to add a music bed and effects.
- Commit `trailer/` to a new branch and push. Ask whether to include the MP4 if it's over about 20 MB.
- Mention `npm run dev` in `trailer/` for the HyperFrames preview and `npm run render` to re-render.

---

## Appendix A: Storyboard page

Publish one page (an Artifact where available, otherwise `trailer/storyboard.html`). It's a production board: someone should be able to build the video from it alone.

### Sections, in order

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

### Sketch frames

- Draw in a fixed logical space (for example 270 × 480 for 9:16) and scale it to the canvas with `setTransform`, multiplied by devicePixelRatio.
- Use a seeded random function for star fields and scatter, so frames look the same on every load.
- Redraw after `document.fonts.load(...)` resolves and on resize (ResizeObserver).
- Frames must look complete when the page loads. No animation is needed on the board.

### Writing

Plain, active sentences. Real numbers over adjectives. No lorem ipsum.

---

## Appendix B: Composition template

Save as `trailer/index.html`, then replace every TODO. Tested: it passes `npx hyperframes check` and renders. It expects `fonts/Display.woff2`, `fonts/Mono.woff2`, `fonts/Body.woff2` and `vendor/gsap.min.js` next to it.

```html
<!doctype html>
<!--
  Project trailer: single-canvas HyperFrames composition template.
  Replace every TODO. Keep the rules:
    - one paused timeline on window.__timelines["main"], registered after fonts load
    - everything drawn is a pure function of time t (no Math.random, no clocks, no network)
    - fonts and GSAP load from local files
-->
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=1080, height=1920" />
    <title>TODO Project Trailer</title>
    <script src="vendor/gsap.min.js"></script>
    <style>
      /* TODO: one @font-face per family, pointing at files in fonts/ */
      @font-face {
        font-family: "Display";
        src: url("fonts/Display.woff2") format("woff2");
        font-weight: 100 900;
      }
      @font-face {
        font-family: "Mono";
        src: url("fonts/Mono.woff2") format("woff2");
        font-weight: 100 800;
      }
      @font-face {
        font-family: "Body";
        src: url("fonts/Body.woff2") format("woff2");
        font-weight: 400 600;
      }
      * { margin: 0; padding: 0; box-sizing: border-box; }
      html, body { width: 1080px; height: 1920px; overflow: hidden; background: #05060a; }
      #root { position: relative; width: 100%; height: 100%; overflow: hidden; background: #05060a; font-family: "Mono", monospace; }
      #world { position: absolute; inset: 0; }
      #world canvas { display: block; width: 100%; height: 100%; }
    </style>
  </head>
  <body>
    <!-- TODO: set data-width, data-height and data-duration to the plan -->
    <div id="root" data-composition-id="main" data-start="0" data-duration="12" data-width="1080" data-height="1920">
      <div id="world" class="clip" data-start="0" data-duration="12" data-track-index="0">
        <canvas id="stage" width="1080" height="1920" data-layout-allow-overflow></canvas>
      </div>
    </div>
    <script>
      (function () {
        var W = 1080, H = 1920, FPS = 30;
        var DURATION = 12; // TODO: match root data-duration

        // TODO: the project's real palette
        var C = { bg: "#05060a", ink: "#e6eaf2", mute: "#8790a6", line: "#1b2131", accent: "#4ad2ff", hot: "#ff5566" };
        var DISPLAY = '"Display", Impact, sans-serif';
        var MONO = '"Mono", ui-monospace, monospace';
        var BODY = '"Body", Arial, sans-serif';

        // TODO: one entry per storyboard shot. draw(lt, t): lt = seconds into the shot, t = global seconds.
        var SHOTS = [
          { start: 0, end: 4, draw: shotOpen },
          { start: 4, end: 8, draw: shotHero },
          { start: 8, end: 12, draw: shotTitle }
        ];

        var canvas = document.getElementById("stage");
        var g = canvas.getContext("2d");

        // ---------- deterministic math ----------
        function prand(n) { var x = Math.sin(n * 127.1 + 311.7) * 43758.5453; return x - Math.floor(x); }
        function clamp01(x) { return x < 0 ? 0 : x > 1 ? 1 : x; }
        function p3o(x) { x = clamp01(x); return 1 - Math.pow(1 - x, 3); }            // power3.out
        function backOut(x) { x = clamp01(x); var s = 1.70158; x -= 1; return x * x * ((s + 1) * x + s) + 1; }
        function lerp(a, b, x) { return a + (b - a) * x; }
        function frameOf(t) { return Math.floor(t * FPS + 1e-6); }

        // ---------- primitives ----------
        function clear() { g.setTransform(1, 0, 0, 1, 0, 0); g.globalAlpha = 1; g.fillStyle = C.bg; g.fillRect(0, 0, W, H); }

        function text(str, x, y, font, color, align, spacing, alpha) {
          g.font = font; g.fillStyle = color; g.textAlign = align || "left"; g.textBaseline = "alphabetic";
          g.letterSpacing = (spacing || 0) + "px";
          g.globalAlpha = alpha == null ? 1 : alpha;
          g.fillText(str, x, y);
          g.globalAlpha = 1; g.letterSpacing = "0px";
        }

        function caption(str, color, lt) {
          var a = p3o(lt / 0.25);
          text(str, W / 2, H - 130 + (1 - a) * 20, "700 44px " + MONO, color, "center", 6, a);
        }

        // Drifting particle field. Position is closed-form in t, so any seek is exact.
        function field(t, count, alpha) {
          g.fillStyle = "#ffffff";
          for (var i = 0; i < count; i++) {
            var size = (prand(i * 5.3) * 2 + 0.5) * 1.8;
            var speed = (prand(i * 9.1) * 1.2 + 0.3) * 120;
            var x = prand(i * 3.1) * W;
            var y = (prand(i * 7.7) * H + speed * t) % H;
            g.globalAlpha = (0.4 + prand(i * 2.2) * 0.5) * alpha;
            g.fillRect(x, y, size, size);
          }
          g.globalAlpha = 1;
        }

        // 10 particles, pure function of age.
        function burst(cx, cy, color, seed, age) {
          if (age < 0) return;
          g.fillStyle = color;
          for (var i = 0; i < 10; i++) {
            var a = prand(seed + i * 1.3) * Math.PI * 2;
            var sp = (prand(seed + i * 2.9) * 3 + 1) * 135;
            var life = 0.33 + prand(seed + i * 4.1) * 0.17;
            if (age > life) continue;
            g.globalAlpha = Math.max(0, (life - age) / 0.5);
            g.fillRect(cx + Math.cos(a) * sp * age, cy + Math.sin(a) * sp * age, 7, 7);
          }
          g.globalAlpha = 1;
        }

        // Characters rise in one by one.
        function risingWord(word, cx, baseline, font, color, startT, lt) {
          g.font = font; g.letterSpacing = "0px";
          var x = cx - g.measureText(word).width / 2;
          for (var i = 0; i < word.length; i++) {
            var w = g.measureText(word[i]).width;
            var a = p3o((lt - startT - i * 0.04) / 0.5);
            text(word[i], x, baseline + (1 - a) * 90, font, color, "left", 0, a);
            x += w;
          }
        }

        // TODO: replace with the project's hero asset (sprite, logo, screenshot drawn via drawImage).
        function hero(cx, cy, size, alpha) {
          g.globalAlpha = alpha == null ? 1 : alpha;
          g.fillStyle = C.accent;
          g.beginPath(); g.moveTo(cx, cy - size / 2); g.lineTo(cx - size * 0.41, cy + size / 2); g.lineTo(cx + size * 0.41, cy + size / 2); g.closePath(); g.fill();
          g.globalAlpha = 1;
        }

        // ---------- shots ----------
        function shotOpen(lt, t) {
          field(t, 80, p3o(lt / 0.8));
          // Typewriter: one character per frame.
          var full = "TODO SIGNATURE FACT";
          var n = lt < 0.6 ? 0 : Math.min(full.length, frameOf(lt - 0.6) + 1);
          text(full.slice(0, n), W / 2, H / 2, "700 46px " + MONO, C.ink, "center", 6);
        }

        function shotHero(lt, t) {
          field(t, 60, 1);
          text("TODO", W / 2 + 60 - lt * 40, H / 2 + 200, "900 560px " + DISPLAY, C.accent, "center", 0, 0.14);
          var y = lerp(H + 200, H / 2 + 60, p3o((lt - 0.2) / 1.2));
          hero(W / 2, y, 240);
          burst(W / 2, H / 2 + 60, C.hot, 7, lt - 1.4);
          if (lt > 1.4) caption("TODO CAPTION", C.accent, lt - 1.4);
        }

        function shotTitle(lt, t) {
          field(t, 80, 1);
          risingWord("TODO", W / 2, 880, "900 280px " + DISPLAY, C.ink, 0.25, lt);
          risingWord("NAME", W / 2, 1150, "900 280px " + DISPLAY, C.accent, 0.45, lt);
          text("TODO call to action", W / 2, 1270, "500 46px " + BODY, C.mute, "center", 0, p3o((lt - 1.0) / 0.4));
        }

        // ---------- driver ----------
        function draw(t) {
          clear();
          var shot = SHOTS[SHOTS.length - 1];
          for (var i = 0; i < SHOTS.length; i++) { if (t < SHOTS[i].end) { shot = SHOTS[i]; break; } }
          shot.draw(t - shot.start, t);
        }

        function build() {
          var tl = gsap.timeline({ paused: true });
          var proxy = { t: 0 };
          tl.to(proxy, { t: DURATION, duration: DURATION, ease: "none", onUpdate: function () { draw(proxy.t); } }, 0);
          draw(0);
          window.__timelines["main"] = tl; // register last, after the build
        }

        var loads = ['900 100px "Display"', '700 40px "Mono"', '500 40px "Body"'].map(function (f) { return document.fonts.load(f); });
        Promise.all(loads).then(build, build);
      })();
    </script>
  </body>
</html>
```
