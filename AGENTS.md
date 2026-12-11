# Working on givemotion (for AI agents and contributors)

- Using givemotion to make a video? Read `skills/givemotion/SKILL.md` instead (and the `references/` files it points to).
- Before fixing a problem someone saw in a video, decide where the fix belongs: engine, skill, the user's own brand and
  taste, or nowhere. The rules are in `CLAUDE.md` ("How to handle feedback"). The authoring format is HTML/CSS/JS only (no JSX).
- Zero runtime dependencies. Node 20+ built-ins only. Keep it that way.
- Plain JavaScript, type-checked from JSDoc: no build step, the files run (and the runtime is injected into Chrome) as
  they are. `npm run typecheck` (`tsc -p .`, also the first step of `npm test`) must stay at zero errors. TypeScript
  and `@types/node` are dev dependencies only.
  - Public API types: `src/types/api.d.ts` (shipped; `package.json` `types`). Change it together with the function;
    `test/types/api.test-types.ts` fails when `src/api.js` and the declarations drift apart.
  - Inside `src/`, refer to those types in JSDoc: `@param {import('./types/api.js').RenderOptions} [opts]`. Type new
    functions' options and return values; that is the context the next agent reads.
  - Fix type errors with JSDoc types or casts (`/** @type {any} */ (x)`), never `@ts-ignore`/`@ts-nocheck`. A cast must
    not change behaviour; if the checker found a real bug, fix the bug.
  - `typings/env.d.ts` (not shipped) declares what the browser runtime adds to the DOM: `__gm*` state on elements,
    `window.gm`, and `gm` inside functions that run in the page.
- Layout:
  - `src/runtime/runtime.js` — injected into every page: virtual clock, clips/sequences, seeking animations, enter/exit, split/count/type, media, `window.gm`.
  - `src/runtime/preset.css` — injected first; easings, keyframes, `.scene`, built-in font faces.
  - `src/runtime/motion.js` — timeline, camera, paths, shapes, morph, burst. `src/runtime/sketch.js` — `data-sketch`, `gm.sketch`, `gm.connect`, `gm.rect`, `data-anchor` (labels that follow their shapes), travel along a connect arrow. `src/runtime/chart.js` — `gm.chart.line` (live line charts: head, callouts pinned to points, rescaling axis). `src/runtime/fonts/` — bundled OFL fonts (Inter, JetBrains Mono, Playfair Display, Space Grotesk, Bebas Neue, Caveat, Nunito; list them in `THIRD_PARTY_NOTICES.md` when adding one).
  - `src/server.js` — local server: runtime injection, `<gm-include>`, `{{data.*}}`, video frame extraction.
  - `src/browser.js`, `src/cdp.js` — Chrome discovery/install, CDP over a pipe, beginFrame/screenshot capture.
  - `src/render.js`, `src/ffmpeg.js` — workers, fixed 1-2 s parts kept in `.gm-parts/` with fingerprints (only changed parts re-render), encoding, concat, audio mix.
  - `src/analyze.js` — `givemotion analyze`: shots, transitions, camera, pacing, palette, sheets of any video file.
  - `src/parts.js` — what each render part depends on (fingerprints). `src/machine.js` — the browser budget shared between givemotion processes, cleanup on exit. `src/review.js` — `givemotion review`. `src/bundle.js` — `givemotion bundle`; `src/player/gm-player.js` — the `<gm-player>` embed. `src/dev.js` — `givemotion dev`. `src/words.js` — `givemotion words` (word timings). `src/audio-cli.js` — `givemotion audio` (tempo, beats); `src/runtime/audio.js` — `gm.audio`. `src/bench.js` — `givemotion bench`.
  - `src/check.js` — checker + snapshot contact sheets. `src/studio/` — preview UI.
  - `blocks/` — copyable HTML blocks (header comment = docs). `examples/`, `templates/`.
  - `skills/givemotion/` — the agent skill pack (see below). `.claude-plugin/` — Claude Code plugin and marketplace manifests (the repo root is the plugin; its skill is `skills/givemotion`).
- The skill pack (`skills/givemotion/`):
  - `SKILL.md` is the core that stays in the agent's context: keep it under ~18 KB, with the loop, the composition format, the timing model and the quality rules in its first ~5k tokens (Claude Code keeps only that much of a skill after compaction). Everything else goes in `references/<topic>.md` (one purpose line, a contents list if over 100 lines) and gets a row in the "What to read" table. `givemotion skill` copies the whole folder, and the project `AGENTS.md` section is generated from that table.
  - Every API, attribute and flag must be documented somewhere in the pack, and only APIs that exist in `src/` and `blocks/`.
  - `metadata.version` in SKILL.md and `version` in `.claude-plugin/plugin.json` must equal `package.json` (a unit test checks it); `givemotion doctor` and `check` warn when an installed pack differs from the engine.
- Agent test rounds (fresh agents make videos from the docs, blind judges score them): the harness in `bench/agents/` is kept outside the repo (ignored). Results: `docs/experiments/`. The quality knowledge from those rounds lives in `skills/givemotion/references/techniques/` (one recipe per technique, verified by rendering), `references/motion-design.md` and `references/genres/`: update them when a round teaches something new.
- Tests: `npm test` (needs Chrome + ffmpeg for the e2e part). Determinism matters: any change to the runtime must keep `1 worker == N workers` byte-identical.
- Before changing a block or example: `node src/cli.js check <file>` and `node src/cli.js snapshot <file>` and look at the sheet.
- Independence and clean room (full policy in `CONTRIBUTING.md`): write every line fresh; never read the source code of other code-to-video tools or reproduce their code, APIs, docs or assets. Comparisons with other tools are welcome when they are true, dated, versioned, sourced and fair (same brief, model, machine and limits for every tool; blind judging; method, harness and raw data published; losses reported as clearly as wins; facts, not attacks; plain names, no logos). They live only in the README's comparison sections, `docs/experiments/` and `benchmarks/`; engine code, the skill pack, tests and examples describe givemotion on its own terms. `npm test` has a backstop.
- The local server (`src/server.js`) only serves loopback Host headers, never hidden files, and sends no CORS headers: keep it that way (the root is often a project folder with `.env` in it). JSON put inside an inline `<script>` goes through `scriptJSON`.

<!-- givemotion:start -->
# Videos with givemotion

Videos in this folder are made with givemotion (HTML + CSS + JS in, MP4 out). Before writing or editing a composition, read
`.agents/skills/givemotion/SKILL.md` (the same pack is in `.claude/skills/givemotion/`). Paths below are relative to this folder.

Loop: plan a shot list (time, what is on screen, camera, transition per scene) → write the `.html` →
`npx givemotion check video.html` (fix every error) → `npx givemotion snapshot video.html` (open `snapshots/sheet.png` and look) →
`npx givemotion render video.html -o out/video.mp4`.

## What to read: technique recipes

| Your video has… | Read |
|---|---|
| A logo, brand sting, intro or end card | `.agents/skills/givemotion/references/techniques/logo-reveal.md` |
| Big type that slams, stacks, rotates; a headline as the star | `.agents/skills/givemotion/references/techniques/kinetic-type.md` |
| Text reveals: words/chars, typewriter, write-on, scramble, highlight | `.agents/skills/givemotion/references/techniques/text-reveals.md` |
| Camera moves: push, follow, whip, bank, zoom to a detail, shake | `.agents/skills/givemotion/references/techniques/camera-moves.md` |
| Several scenes handing over (push, whip, morph, shape wipes) | `.agents/skills/givemotion/references/techniques/scene-transitions.md` |
| Glow, light sweeps, gradients, grain, blur, depth | `.agents/skills/givemotion/references/techniques/light-and-depth.md` |
| Numbers, counters, bar/line charts, callouts | `.agents/skills/givemotion/references/techniques/numbers-and-charts.md` |
| Lines that draw, routes, maps, pins, something travelling a path | `.agents/skills/givemotion/references/techniques/paths-and-maps.md` |
| Flat shapes: grow, squash, split, orbit, morph | `.agents/skills/givemotion/references/techniques/shapes-and-motion-graphics.md` |
| An app/UI with a cursor, clicks, typing, lists | `.agents/skills/givemotion/references/techniques/ui-demo.md` |
| Code in an editor, typing, line highlights | `.agents/skills/givemotion/references/techniques/code-on-screen.md` |
| Impact and energy: slams, shake, bursts, music beats | `.agents/skills/givemotion/references/techniques/impacts-and-energy.md` |
| Word-by-word captions, vertical 9:16 clips | `.agents/skills/givemotion/references/techniques/captions-vertical.md` |
| Whiteboard, sketch, hand-drawn | `.agents/skills/givemotion/references/techniques/hand-drawn.md` |
| A living background behind everything | `.agents/skills/givemotion/references/techniques/backgrounds-and-ambient.md` |

## API reference (look up when needed)

| When… | Read |
|---|---|
| An attribute, preset, easing name, preset CSS or block | `.agents/skills/givemotion/references/api.md` |
| `gm.timeline` in full: positions, keyframes, labels, `gm.fly`, SVG | `.agents/skills/givemotion/references/timeline.md` |
| `gm.camera` worlds, shots, `gm.path.travel`, riding, parallax | `.agents/skills/givemotion/references/camera.md` |
| `gm.chart.*`, chart blocks | `.agents/skills/givemotion/references/charts.md` |
| Diagrams, arrows, `data-sketch`, `gm.connect`, `gm.shape`, path morphs | `.agents/skills/givemotion/references/diagrams.md` |
| Music, beats, voice-over + `givemotion words`, video clips, captions | `.agents/skills/givemotion/references/media-audio.md` |
| Data/templates, `<gm-include>` (scope, scenes, brand kit), blocks, highlight, cursor | `.agents/skills/givemotion/references/data-templates.md` |
| `gm.onFrame`, canvas, three.js, `gm.burst`, springs, noise, random, Lottie | `.agents/skills/givemotion/references/javascript.md` |
| Render options, transparency, cache | `.agents/skills/givemotion/references/output.md` |
| Reviewing frames, learning from a reference video | `.agents/skills/givemotion/references/review.md` |
| A check code | `.agents/skills/givemotion/references/check-codes.md` |
| Motion principles, genres, looks | `.agents/skills/givemotion/references/motion-design.md`, `.agents/skills/givemotion/references/genres/`, `.agents/skills/givemotion/references/styles.md` |
<!-- givemotion:end -->
