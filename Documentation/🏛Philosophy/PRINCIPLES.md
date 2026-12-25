# Principles: DATATYPE.TopologyManifest

| Principle | Kept by | Where it breaks |
|---|---|---|
| **Never key on an address.** | `js/topologyIfc.js:14` | a hand-typed entity has no identity |
| **Refuse a wrong file and name the fault.** | `js/app.js:38` | none |
| **Save the twin with the JSON, or neither.** | `js/app.js:231` | a CAD save sends only the block |
| **A report stands alone.** | `js/topologyModel.js:119` | none |
| **No device lists in source.** | `config/discovered.json:3` | the model carries sample entities (`js/topologyModel.js:12`) |
| **Do not invent a value.** | Not kept for new entities: a default address and room are set (`js/topologyModel.js:39`). | a known gap |
