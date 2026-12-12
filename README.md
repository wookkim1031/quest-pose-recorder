# Quest head-path recorder

A single WebXR page for Meta Quest 3 that records the headset's position and direction every frame, wrist or controller poses,
and the Quest's room mesh, for fitting human motion (for example on stairs) into a 3D scan of the same room.

Open the GitHub Pages address in the Quest browser, type a take name, press Start. Everything stays on the headset:
each take downloads as JSON and is also kept in the page's list (IndexedDB).

File format (`quest_recorder/1`): `frames` rows are `[t_ms, x, y, z, qx, qy, qz, qw, emulated, hands]` in the WebXR
local-floor frame (y up, metres); `meshes` holds the room meshes and planes with their poses; `wall_start_ms` is the wall clock at start.
