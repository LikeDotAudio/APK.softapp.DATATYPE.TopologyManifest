# Operator manual: Topology and Manifest

## Purpose

The page shows the equipment of a facility as cards. You link the cards, search them and export them as one HTML report.

![The manifest page with its sample entity cards](../📸Shots/topology-page.png)

Figure 1. The page with its sample entities. The entity names and addresses are sample data.

## Before you start

- You need a web browser and a server that serves the Softapps folder.
- The page needs `vendor/apk-softapp` for open, save and discovery.

## Start the page

1. Open the tile **Topology & Manifest** in APK.audio.
2. Or open `index.html` from a web server.
3. Delete the sample cards, or open your own file.

## Edit the manifest

1. Press **➕ Add Entity**.
2. Type a label, then type a type.
3. Press **🔗 Link** to join two entities.
4. Type the mnemonic of each card. The port names are optional.
5. Press **Delete** on a card to remove it. Its links go with it.
6. Type in the search box to filter the cards.
7. Press **⚡ Discovered**, then **Add to manifest**, to copy a device from the bus.

CAUTION: A new entity gets the address `10.200.1.100` and the room `Equipment Room`. Correct these values.

## Export and save

1. Press **📄 Export Standalone HTML** to download a report.
2. Press **📂 Open** to load a `.json` file or its `.ifc` twin.
3. Press **💾 Save & Return** to send the manifest to the CAD. Without a CAD, the page saves the `.json` file and its `.ifc` twin.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The Link button reports an unknown entity. | The mnemonic is wrong. | Type the mnemonic or id exactly. |
| A card says no topology in this IFC. | The file holds no network data. | Open a file that this page saved. |
| The connection count is 24 on a new page. | The sample sets this number. | Do not read it as a measurement. |
| The tables do not show. | A shared stylesheet hides the containers that have the class `apk-table-host`. | Use the cards, or use the Add Entity button. |

## Limits

- The page shows cards and links. It draws no hierarchy tree and no graph.
- The sample connection count is 24. The page does not compute it.
- The page does not measure the network.
