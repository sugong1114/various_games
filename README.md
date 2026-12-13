# Various Games

A browser-based 3D multiplayer game hub built for GitHub Pages.

## Current 3D structure
- Character setup: nickname, hair color, and skin color (saved in the browser).
- Shared 3D lobby: players can walk around and see other connected players.
- Three physical game stations in the lobby. Walk close to one and press **E** to open its game/room menu.
- Room creation and joining by six-character code, with a 2–4 player waiting room.
- Desktop controls: WASD / arrow keys to move, drag the mouse to rotate the camera, E to use a nearby station.
- Mobile controls: on-screen movement joystick; drag the scene to rotate the camera.
- Three.js renders the low-poly 3D environments. Supabase Realtime Presence tracks who is in the lobby; Broadcast synchronizes player movement and room/game events.

## Game spaces
- **FAKE OUT**: enters a 3D table scene with player seats and cards. The existing 2–4 player turn-based bluff/prediction loop is represented in the game panel.
- **SECRET ORDER**: enters a walkable low-poly house with living room, study, kitchen, and bedroom. This is currently an environment prototype; mission/secret-objective gameplay still needs to be implemented.

## FAKE OUT rules
- Turn order follows room join order.
- The active turn player chooses ATTACK!! or PROTECT!!; the other players secretly choose ATTACK!!, PROTECT!!, or FAKE!! and send a separate ATTACK/PROTECT claim.
- The active player chooses after seeing claims. Other players predict the active player's choice.
- Correct prediction: +1 point.
- Matchup scoring: active ATTACK vs opponent PROTECT gives active -1; active ATTACK vs opponent FAKE gives active +2; active PROTECT vs opponent ATTACK gives active +1; active PROTECT vs opponent FAKE gives opponent +1; same action is 0.
- If the active player follows a false claim, the active player loses 3 and the FAKE deceiver gains 2, or the active player loses 1 and a non-FAKE deceiver gains 1.
- If every opponent chooses FAKE!!, the active player gets an additional +3.
- Scores are calculated separately against each opponent.

## Prototype limitations
- This is an early playable prototype. Test the site with multiple browser sessions before relying on online play.
- Movement is broadcast at a limited update rate; it is intended for a small casual lobby, not a large MMO.
- The browser client currently coordinates game state. Broadcast payloads are not tamper-proof, so hidden picks and scores are not secure against someone inspecting or modifying browser traffic.
- SECRET ORDER's house is currently an explorable 3D map, not a finished mission game.
- The app uses the Supabase project's public publishable key in frontend code. No service-role/secret key is included.

## Deploy
Enable GitHub Pages for the `main` branch, root folder.
