# Custom OpenType features

The build keeps Maple Mono's default `calt` smart ligatures (`infinite_arrow: true`, `remove_tag_liga: false`). No stylistic set is enabled by default: sets such as `ss01` and `ss08` deliberately alter ligature behavior, so enabling them blindly could change normal coding ligatures.

| Tag | State | Meaning in upstream documentation | Reason |
| --- | --- | --- | --- |
| `cv03` | enabled (`feature_freeze: enable`) | Alternative `i` without the left bottom bar | Explicit visible character variant; supported by the current v8 source. |

All other supported `cvXX`, `ssXX`, and `zero` features stay available (not frozen) for editor configuration. In particular, `cv02` means an alternative `a` with a top arm; `ss08` changes double-headed/reverse arrow ligatures. They are not enabled by this build.

Descriptions are from the matching upstream `documentation/opentype-features.md`. `enable` bakes substitutions into static builds; it does not mean enabling every feature. Inspect built TTF GSUB records before publishing.
