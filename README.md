# Various Games

A 2D browser-based multiplayer game hub for GitHub Pages.

## Current version

- Flat 2D interface. The previous Three.js world, first-person movement, mobile joystick, and 3D game stations have been removed.
- Character setup stores the player's nickname, hair color, and skin color in the browser.
- A simple online lobby shows connected players through Supabase Realtime Presence.
- Create or join a room with a six-character code.
- Rooms support 2–4 players. The host starts the game once at least two players have joined.
- The only available game is **FAKE OUT**. The previous second game, SECRET ORDER, has been removed from the interface and game flow.

## FAKE OUT

FAKE OUT is a turn-based bluffing and prediction game.

1. Players take turns as the active player. Turn order follows the room join order.
2. The active player cannot choose FAKE!!; they choose ATTACK!! or PROTECT!! after receiving the other players' public claims.
3. Every other player secretly chooses ATTACK!!, PROTECT!!, or FAKE!! and separately claims either ATTACK!! or PROTECT!!.
4. The active player sees the claims and chooses ATTACK!! or PROTECT!!.
5. Other players predict which action the active player chose.
6. The round result is shown and points are added to the score table.
7. The active player chooses the next turn or ends the match. There is no fixed round limit.

The game uses Supabase Realtime Broadcast and Presence to synchronize the room, player list, actions, predictions, and round results. The current implementation is a browser-side prototype; it does not use a server-authoritative game engine.

## Setup

The page loads Supabase JS from jsDelivr and uses the project's public publishable key in the browser. Keep service-role keys out of frontend code.

Publish the repository with GitHub Pages and open the site in a modern browser. Players need a connection to the same Supabase project to see the online lobby and join rooms.
