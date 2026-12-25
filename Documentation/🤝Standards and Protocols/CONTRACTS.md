# Contracts: DATATYPE.TopologyManifest

Paths are relative to this repository.

## Manifest block, `topologymanifest`

| Field | Content | Kept by |
|---|---|---|
| `id`, `projectName`, `entities[]`, `links[]`, `connectionCount` | the model | `js/topologyModel.js:7` |

The launcher accepts the block types `topologymanifest`, `manifest` and `topology` (`display.json:7`). The block that the page sends uses `topologymanifest` (`js/topologyHost.js:10`). A wrong file is refused with a message that names the fault (`js/app.js:38`).

## Outputs

| Output | Format | Kept by |
|---|---|---|
| `<project>_manifest.html` | one standalone HTML page | `js/topologyModel.js:119` |
| `<project>.json` | the block | `js/app.js:231` |
| `<project>.ifc` | IFC4X3_ADD2: occurrences with DATA ports, links as port connections, one SITE NETWORK system | `js/topologyIfc.js:27` |
| reader | IFC back to the block | `js/topologyIfc.js:99` |

`APK_NetworkPort.IpAddress` holds the listed address and is never identity (`js/topologyIfc.js:14`).

## Bus and configuration

| Item | Contract | Kept by |
|---|---|---|
| `Device/<kind>/<id>` | read through the shared Discovered panel | `js/app.js:19` |
| `config/discovered.json` | `kinds[]` filter; empty lists everything | `config/discovered.json:3` |
| Identity of a discovered thing | MAC, else serial, else agent; never the IP | `js/topologyModel.js:50` |

## Host protocol

The CAD opens this page in a frame or a window. The page then talks to the CAD over `cad.like.audio/host@1` through the shared APKSoftapp client (`vendor/apk-softapp`). The CAD publishes that protocol. This repository does not restate it.

The editor name is `Topology Manifest` (`js/topologyHost.js:9`).

## `describe()`

Inputs, outputs, controls and problem codes are declared at `js/app.js:13`. Codes: `js/app.js:34`.

## Tests

`npm test` runs the tests in `test/` (`package.json:7`).
