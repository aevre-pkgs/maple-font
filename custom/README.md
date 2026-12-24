# Custom build configuration

The `custom` branch is separate from the upstream-synced `variable` branch. The workflow overlays a version-matched config (`config.json` for v8 source layout, `config-v7.json` for v7.9) onto the exact upstream tag, then runs that tag's build script. Unknown layouts fail instead of silently producing an uncustomized font.

Build intent: hinted and unhinted TTF, Nerd Font, Simplified Chinese (with Nerd Font). The current feature choice freezes upstream-documented `cv03` (i without left bottom bar) in static glyph outlines, while retaining default `calt` smart ligatures. `ssXX` remain off because their documented purpose changes ligature behavior; other character variants remain available to editor settings.
