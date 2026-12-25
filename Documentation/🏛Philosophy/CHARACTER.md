# Character: DATATYPE.TopologyManifest

A card browser for a facility. It likes to be read, printed and handed to someone.

## One file you can carry
The export is a single HTML page (`js/topologyModel.js:119`). A reader needs no server.

## Problems are named
The open path throws a fault with a reason, and the page offers a fix: "Pick a topology .json saved by Save & Return" (`js/app.js:198`).

## Identity rule
The IFC writer keeps addresses as information: "never identity" (`js/topologyIfc.js:14`).

## The soft spots
The model starts with eight sample entities, sample addresses and a connection count of 24 (`js/topologyModel.js:25`). A new entity also gets a made-up address (`js/topologyModel.js:39`). Read them as placeholders.
