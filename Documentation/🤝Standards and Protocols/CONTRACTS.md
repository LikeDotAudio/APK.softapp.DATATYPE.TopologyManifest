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
| `<project>.json` | the block | `js/app.js:225` |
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

The page declares its name, inputs, outputs, controls and problem codes (`js/app.js:13`). The codes are `bad_json`, `bad_input`, `file_unreadable`, `config_invalid` and `save_failed` (`js/app.js:34`).

## Model fields

| Item | Contract | Kept by |
|---|---|---|
| Entity | `{id, label, type, mnemonic, parent_id, room, ip, deviceId?}` | `js/topologyModel.js:30` |
| Link | `{id: "L<n>", from, to, fromPort, toPort}`; `from` and `to` are entity ids; `addLink` also accepts a mnemonic (any case) | `js/topologyModel.js:87` |
| Defaults | no block: 8 sample entities; `id` `top_<ms>`, `projectName` `Broadcast Facility Core Topology`, `connectionCount` 24 (also when the stored value is 0) | `js/topologyModel.js:7` |
| New entity defaults | type `DEVICE`, parent `rack_1`, room `Equipment Room`, ip `10.200.1.100` | `js/topologyModel.js:30` |
| Deleting an entity | removes its links | `js/topologyModel.js:69` |
| File name | `projectName` in lower case, spaces as `_` | `js/topologyHost.js:12` |

## Accepted file and messages

| Item | Contract | Kept by |
|---|---|---|
| Open `.json` | an object with an `entities` list of objects; else refused with the fault named | `js/app.js:38` |
| `request` answer | `{block: toJSON(), meta: {filename, title}}` | `js/topologyHost.js:27` |
| Close button | `host.close()` | `js/app.js:244` |

## IFC mapping

| Item | Contract | Kept by |
|---|---|---|
| Project | `APK_Topology` {TopologyId, ConnectionCount} | `js/topologyIfc.js:27` |
| Entity | occurrence by `kindOf(type)`, `Name` = label, `Tag` = mnemonic, room as `IfcSpace`; `APK_NetworkDevice` {EntityId, DeviceType, ParentId, DeviceId}; `APK_Identity` for a MAC | `js/topologyIfc.js:27` |
| Interface | port `NET` with `APK_NetworkPort.IpAddress` | `js/topologyIfc.js:27` |
| Link | two ports joined by `IfcRelConnectsPorts`, `APK_Connection` {ConnectionId, Medium `wired`, Domain `network`}; a link to a missing entity is not written | `js/topologyIfc.js:27` |
| Read back | no `APK_NetworkDevice` and no `APK_Topology` throws `TypeError` `no topology in this IFC: ...` | `js/topologyIfc.js:99` |
| Spine | `js/netIfc.js`, the same bytes as the NetBox copy (units, GlobalIds, property sets) | `js/netIfc.js:1` |

## Page, manifest and build

| Item | Contract | Kept by |
|---|---|---|
| Scripts | vendored `apk-contracts.global.js`, `/FrontEnd/shared/apk-bus.js`, vendored `apk-softapp.js` and `apk-table.js`, then `js/app.js` | `index.html:83` |
| `display.json` | `name` `Topology & Manifest`, `group` `Design`, `entrypoint` `index.html`, `blockTypes` `topologymanifest`, `manifest`, `topology` | `display.json` |
| `node scripts/vendor-ifc.mjs [--check]` | rebuilds `vendor/apk-contracts/apk-ifc.js`; `--check` exits 1 when stale | `scripts/vendor-ifc.mjs:37` |

## Tests

`npm test` runs `node --test test/*.test.mjs` (`package.json:7`).

## Audit coverage

Audit of 2026-12-24. Read: `index.html` (from line 20), `js/app.js`, `js/topologyHost.js`, `js/topologyModel.js`, `js/topologyIfc.js`, `js/netIfc.js` (byte-identical to the NetBox copy), `config/discovered.json`, `display.json`, `package.json`, `scripts/vendor-ifc.mjs` (identical to the NetBox copy).

Not read line by line: `css/theme.css`, the first 19 lines of `index.html`, `test/*.test.mjs` and `test/host-world.cjs` (`host-world.cjs` and `discovered.test.mjs` are byte-identical to copies read elsewhere; `topology.test.mjs`, `topologyIfc.test.mjs` and `host.test.mjs` were not read), `README.md`. Not read: `vendor/`.
