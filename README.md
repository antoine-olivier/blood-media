# blood-media

> Experimental `v0.1.0` — built for `anomalyco/blood` `v0.0.28` (pre-alpha). APIs may change.

Pure (`caps: []` — no disk, network, process, or env access) helpers for safe **SVG** elements, **SRT** subtitle **cues** (numbered timed blocks), and overflow-safe frame math.

## Packages

- `pkg/svg_scene` — UTF-8-safe XML attribute escaping (`&`, `"`, `'`, `<`, `>`), clamped non-negative sizes, `svg_header`, `rect_elem`, and `svg_footer`.
- `pkg/captions` — Millisecond-to-SRT timestamp formatting (`HH:MM:SS,mmm`) and sanitized SRT cues (strips leading, trailing, and blank/whitespace-only lines to stop cue injection).
- `pkg/cue_timing` — Overflow-safe `duration_ms` and `frames_at_fps` returning `Option<i64>` (distinct from Blood's first-party `timeline` package).

## Install

```sh
blood pkg add github:antoine-olivier/blood-media@v0.1.0 --path pkg/captions
```

## Quick example

```blood
let header = svg_scene.svg_header(1080, 1920)
let rect = svg_scene.rect_elem(0, 0, 1080, 1920, "#111111")
let cue = captions.srt_cue(1, 0, 2_500, "Hello world")
let frames = cue_timing.frames_at_fps(2_000, 60)
```

## Limits

- Pure logic only (`caps: []`): rendering and hardware encoding stay outside Blood (e.g., in `ffmpeg`).
- `format_srt_ms` emits 3+ hour digits for timestamps `>= 100h`.

## Run tests

```sh
blood check
blood test --engine vm
```

## License

MIT — see [LICENSE](LICENSE).
