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

Build and publish the storyboard page described in `references/storyboard.md`. Every sketch frame is drawn in code from the project's real shapes and colors, not placeholder boxes.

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
Start from `templates/composition.html`. It already follows these rules:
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
