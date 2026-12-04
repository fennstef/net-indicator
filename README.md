# stefanf/net-fill-indicator

A Noctalia v5 plugin: themed network up/down fill indicators as fixed-width
self-drawn SVG icons.

Replaces Noctalia's built-in `net-down`/`net-up` sysmon widgets (compiled
into the shell, unthemeable) with a self-drawn arrow icon that fills with
throughput relative to a configurable ceiling, plus a compact `x.y`/`xy`
Mbit-or-Gbit rate readout.

## Widgets

- **net** (2 instances: down, up) — an arrow icon that fills with throughput
  relative to the "Network fill ceiling" setting, plus a compact `x.y`/`xy`
  Mbit-or-Gbit number that fades from a dim hint at idle to the theme's
  `primary` accent at full fill. Left-click opens the Control Center's
  system tab. Settings: "Network fill ceiling" (`net_max_mbit`, Mbit/s for a
  full icon), "Network idle opacity" (`net_idle_opacity`, % floor so idle
  traffic stays a hint instead of vanishing), "Network opacity curve"
  (`net_opacity_curve`, 100 = linear ramp, lower = opacity rises faster at
  low traffic then levels off).

## Install

```
noctalia msg plugins source add net-fill-indicator git <this repo's URL>
```

Then add two `net` widget instances to your bar config — one with
`direction = down`, one with `direction = up`.

## Known limitations

- **Noctalia's async-process-spawning thread has a known, unrelated libgmp
  segfault.** Network sampling deliberately reads `/proc/net/dev` directly
  (`noctalia.readFile`) instead of shelling out, to avoid exercising that
  bug every tick.
- Palette resolution for a `wallpaper`-sourced theme deliberately skips
  re-deriving the wallpaper palette itself (would mean concurrent
  `noctalia theme` subprocesses across widget instances on every restart).
  Falls back to hard-coded accent colors in that case; custom/community/
  builtin palette sources are unaffected.
- `thumbnail.webp` is not yet included — a real screenshot of both rendered
  down/up indicators in a themed bar is still a manual follow-up task.

## Dependencies

None beyond what Noctalia itself guarantees — sampling reads
`/proc/net/dev` directly rather than shelling out.

## License

MIT — see `LICENSE`. `gauge.luau`'s palette-resolution logic is ported from
the `jrohland/claudecode` plugin's `ring.luau` (MIT, Copyright (c) 2026
Nicolas Bellamy). The bar icon paths are
[Tabler Icons](https://tabler.io/icons) (MIT, Copyright (c) 2020-2024 Paweł
Kuna).
