# Architecture: DATATYPE.TopologyManifest

A static page with no build step.

| Part | File | Role |
|---|---|---|
| page wiring | `js/app.js` | cards, pills, search, buttons, `describe()` |
| model | `js/topologyModel.js` | entities, links, sample, standalone HTML |
| CAD block | `js/topologyHost.js` | `topologymanifest` in and out |
| IFC twin | `js/topologyIfc.js`, `js/netIfc.js` | manifest as IFC4X3_ADD2 |
| theme | `css/theme.css` | page style |
| filter | `config/discovered.json` | Discovered panel kinds |

## Data flow

```text
CAD block / .json / .ifc ─▶ TopologyModel ─▶ cards and search
⚡ Discovered (bus) ──────▶       │
                                  ├▶ standalone HTML
                                  └▶ CAD block, or .json + .ifc
```
