# Cloud Corral

[Play in a desktop browser](https://cloud-corral.fruitfulbug16.chatgpt.site/)

An independent 3D desktop browser game for one to five players. Serve the root using `python3 -m http.server 8000` and open http://localhost:8000. The game includes its own artwork, fonts, Three.js and PeerJS. Their license notices are in vendor.

Move with WASD or the arrow keys. Catch sheep by proximity, dash over hay with Space, and return to the yellow pen. A white sheep scores 1 point and a gold sheep scores 3. Deliver four together for a bonus of 2. Esc pauses a solo game or opens the menu during a live round. Score at least 30 in 90 seconds to win solo.

For multiplayer, host a room, copy the invitation link and keep that tab active. Up to four guests can join before each round. Use HTTPS for remote play. Rooms use the public PeerJS signaling service and direct WebRTC data connections. Networks that block WebRTC can prevent joining. The host runs the match. Player name, sound and personal best are local to the browser origin.

## Optional room server

To play without PeerJS on a trusted network, install Node 20 or later, run `npm ci` and `npm start`, then share the server's LAN address on port 3000 with the other players. The Node server switches the game to a same-origin WebSocket relay. A guest needs a URL reachable from their own computer. A localhost invitation only works on the same computer. Set PORT to change the listening port. Use HTTPS with WebSocket upgrades for public deployments. Append `?eco` to the game URL for lower detail on slower devices.
