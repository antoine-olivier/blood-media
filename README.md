# blood-media

**Generate valid video subtitles (SRT), simple vector graphics (SVG), and exact frame counts in pure Blood — before you call `ffmpeg`.**

> Experimental `v0.2.0` for `anomalyco/blood` `v0.0.28` (pre-alpha). APIs may change.

## What is inside

All three libraries run with **zero permissions** (`caps: []` — no disk, network, process, or env access). No rendering engine or `ffmpeg` required to build the data.

| Package | What it does | Why it matters |
| --- | --- | --- |
| `pkg/captions` | Formats timestamps (`00:00:02,500`) and builds clean **SRT** subtitle blocks | Strips blank lines so user text cannot split or corrupt subtitle timing |
| `pkg/svg_scene` | Generates basic **SVG** shapes with safe XML escaping (`&`, `"`, `'`, `<`, `>`) | Avoids broken SVG files when labels contain quotes or symbols |
| `pkg/cue_timing` | Computes video duration and frame count (`2000 ms @ 60 fps = 120 frames`) | Returns `Option.None` on huge inputs instead of crashing |

## Install

Install every library you import:

```sh
blood pkg add github:antoine-olivier/blood-media@v0.2.0 --path pkg/captions
blood pkg add github:antoine-olivier/blood-media@v0.2.0 --path pkg/svg_scene
blood pkg add github:antoine-olivier/blood-media@v0.2.0 --path pkg/cue_timing
```

## Quick example

```blood
// Build a vertical 1080×1920 SVG frame
let header = svg_scene.open_svg(1080, 1920)
let rect = svg_scene.svg_rectangle(0, 0, 1080, 1920, "#111111")
let end = svg_scene.close_svg()

// Build one clean SRT subtitle block (0s -> 2.5s)
let subtitle = captions.format_srt_subtitle(1, 0, 2_500, "Hello world")

// How many frames is 2 seconds at 60 fps? -> Option.Some(120)
let frames = cue_timing.count_frames(2_000, 60)
```

## Limits

- Pure text/math helpers only (`caps: []`): actual video encoding and rendering happen outside Blood (for example in `ffmpeg`).
- `cue_timing` is separate from Blood's built-in `timeline` package.
- `format_srt_timestamp` emits 3+ hour digits when timestamps reach `100h` or more.

## Develop

```sh
blood check
blood test --engine vm
```

## License

MIT — see [LICENSE](LICENSE).
