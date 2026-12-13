# Various Games

A GitHub Pages-friendly multiplayer mini-game hub.

## Current structure
- `index.html`: lobby, game selection, room creation/joining, Supabase Realtime presence, and game screens.
- Game catalog is defined in the `GAMES` array in `index.html`. Add future games there and connect their view/logic.
- Current playable game: **FAKE OUT** (2–4 players).

## FAKE OUT rules implemented
- Turn order follows room join order: A → B → C → D, then repeats.
- The active turn player cannot choose `FAKE!!`; they choose `ATTACK!!` or `PROTECT!!`.
- Every other player secretly chooses an action card (`ATTACK!!`, `PROTECT!!`, or `FAKE!!`) and separately sends one of the two claim messages:
  - "나는 ATTACK!!을 쓸 거야!"
  - "나는 PROTECT!!를 쓸 거야!"
- After all claims arrive, the active player chooses their action.
- Other players predict the active player's action. Prediction options show all three card names; because the active player cannot use `FAKE!!`, that prediction cannot score.
- Correct prediction: +1 point.
- Pair scoring follows the action matchup table from the game design:
  - Active ATTACK vs opponent PROTECT: active player -1.
  - Active ATTACK vs opponent FAKE: active player +2.
  - Active PROTECT vs opponent ATTACK: active player +1.
  - Active PROTECT vs opponent FAKE: opponent +1.
  - Same action: 0.
- If the active player follows a false claim, the deception penalty is applied:
  - Opponent's actual card is `FAKE!!`: active player -3, deceiver +2.
  - Opponent's actual card is `ATTACK!!` or `PROTECT!!`: active player -1, deceiver +1.
- If every other player chooses `FAKE!!`, the active player receives an additional +3 points.
- Scores are calculated separately against each opponent. The active player can end the match after a result; otherwise the next player's turn begins.

## Online rooms
Uses Supabase Realtime Presence and Broadcast. The frontend uses the project's public publishable key; no service-role key is included.

Note: this is a casual prototype. Broadcast-based hidden picks are not tamper-proof against players inspecting browser network/devtools. Do not use it for competitive ranked play without a trusted server-side game-state implementation.

## Deploy
Enable GitHub Pages for the `main` branch, root folder.
