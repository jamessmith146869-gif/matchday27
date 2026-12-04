# Matchday 27

A 3D football game that runs in the browser (Three.js). Open `index.html` through any static web server, or host it on GitHub Pages.

## Run locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000

## Notes
- Careers save in the browser (localStorage). Use "Save code" in the career hub to back up or move a save.
- Online multiplayer: on claude.ai it uses claude.ai's live rooms; anywhere else (GitHub Pages, your own server) it connects browser-to-browser with WebRTC via PeerJS. The host creates a 5-letter code or invite link, the friend opens the same game link and joins. Keep `peerjs.min.js` next to `index.html` (it falls back to unpkg.com if missing).
- Very strict networks (some schools, offices, mobile carriers) can block direct WebRTC connections. If that happens, add a TURN server to `PEER_ICE` in index.html.


## If online play will not connect
Both players open the same GitHub Pages link. One clicks **Online → Create match code** and sends the code or invite link; the other joins.
- "No match is open with that code": the host must keep the lobby open, and the code must match.
- "Found the match but could not open a connection": your networks block direct connections (common on school/work Wi-Fi and mobile data). Fix: get a free relay key at https://dashboard.metered.ca/signup (free plan), create a TURN credential, copy the credentials URL (https://<yourapp>.metered.live/api/v1/turn/credentials?apiKey=...) and paste it into **Settings → Online relay** on **both** devices.
- Online play on claude.ai only works for people the game is shared with.
