# Custom OpenType features

The build keeps Maple Mono's default `calt` smart ligatures (`infinite_arrow: true`, `remove_tag_liga: false`). The requested stylistic sets may alter coding ligatures.

| Tag | State | Meaning in upstream documentation | Reason |
| --- | --- | --- | --- |
| `cv03` | enabled (`feature_freeze: enable`) | Alternative `i` without the left bottom bar | Requested character variant. |
| `cv09`, `cv10`, `cv40`, `cv42`, `cv43`, `cv61`, `cv62`, `cv65`, `cv66`, `cv96`, `cv98` | enabled (`feature_freeze: enable`) | Upstream-defined character variants | Requested character variants. |
| `ss03`, `ss05`, `ss08`, `ss09`, `ss10`, `ss11` | enabled (`feature_freeze: enable`) | Upstream-defined stylistic sets, including ligature changes | Requested stylistic sets. |

All other supported `cvXX`, `ssXX`, and `zero` features stay available (not frozen) for editor configuration. `enable` bakes substitutions into static builds. Variable-font behavior follows the upstream build implementation.

Descriptions are from the matching upstream `documentation/opentype-features.md`. `enable` bakes substitutions into static builds; it does not mean enabling every feature. Inspect built TTF GSUB records before publishing.
