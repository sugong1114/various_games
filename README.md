# Various Games

A GitHub Pages-friendly multiplayer mini-game hub.

## Current structure
- `index.html`: lobby, game selection, room creation/joining, and room presence.
- Game catalog is defined in the `GAMES` array in `index.html`. Add future games there and connect their view/logic.
- Current first game: FAKE OUT (2–4 players).

## Online rooms
Uses Supabase Realtime Presence and Broadcast. The client uses the project's public publishable key; no service-role key is exposed.

## Deploy
Enable GitHub Pages for the `main` branch, root folder.
