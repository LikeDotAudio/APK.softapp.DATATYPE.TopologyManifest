# Development ideas: DATATYPE.TopologyManifest

Planned work lives in the APK.audio roadmap. These are directions that the code shows.

## A manifest that knows the bus
Discovered things become entities by MAC or serial (`js/topologyModel.js:50`). The manifest can grow from what answers on the network.

## Links are first-class
A link keeps its two ends and port names (`js/topologyModel.js:87`). The IFC form turns each link into a port connection. The same list can feed a diagram later. The page draws none today.

## Parents are stored
The IFC set keeps a `ParentId` for each entity (`js/topologyIfc.js:11`). The model can carry a hierarchy that no view shows yet.
