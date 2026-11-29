# Arena Shooter — WebGL WebRTC Demo

Playable browser build of **Netick Arena Shooter**, ported to Unity WebGL with peer-to-peer WebRTC multiplayer (including browser hosting), public lobbies, and Cloudflare Workers + Realtime TURN signaling.

**[Play in Browser](https://<your-username>.github.io/<repo-name>/)**

## How to Play Together
1. Click **Play → Host** to start a public match (your room code appears in the top-right corner).
2. Friends can open the same link, click **Play → Join**, and select your room from **Public Lobbies**, click **Quickplay**, or enter the room code.
3. *Note:* If the WebGL host tabs away or loses window focus, the match automatically pauses until they click **Resume**.

## Controls
- **W / A / S / D** — Move
- **Shift** — Sprint
- **Space** — Jump
- **Mouse / Left Click** — Aim & Shoot
- **Q / Scroll Wheel** — Switch Weapon
- **Esc** — Pause Menu

## Tech Stack
- **Engine / Networking:** Unity + [Netick 2](https://github.com/NetickNetworking/NetickForUnity) (client-side prediction + lag compensation)
- **Transport:** Custom WebRTC DataChannel transport (`dc-unity` + `netick-webrtc`)
- **Signaling & NAT Traversal:** Cloudflare Workers + Durable Objects + Cloudflare Realtime STUN/TURN

## Credits & License
Original Netick Arena Shooter sample by [Karrar / Netick](https://github.com/NetickNetworking) (MIT License — see [LICENSE](LICENSE)). Third-party assets (Unity ParticlePack, Mixamo) retain their respective original licenses.