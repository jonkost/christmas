# Holiday Movie Bingo

A multiplayer bingo game for watching cheesy holiday TV movies. Every player
gets their own random card; the game code shares scores, house squares and the
X-Mas vote.

One static file, no build step: [index.html](index.html). Live
sync uses Cloud Firestore with anonymous auth. Until the Firebase config is
pasted in, the page runs in solo mode.

## Setup

1. Firebase console → Authentication → Sign-in method → turn on **Anonymous**.
2. Project settings → Your apps → add a web app (`</>`). Copy `apiKey`,
   `authDomain`, `projectId` and `appId` into `FIREBASE_CONFIG` in
   `index.html` (search for "PASTE YOUR FIREBASE CONFIG HERE").
   These values are not secret; access is controlled by the rules.
3. Publish the rules. This replaces the project's existing Firestore rules, so
   merge by hand if the database is shared with another app.

   ```bash
   firebase deploy --only firestore:rules --project <project-id>
   ```

4. GitHub Pages serves `index.html` from `main` at
   <https://jonkost.com/holiday_bingo/>; pushing updates it. Firebase Hosting
   serves the same file at <https://holiday-movie-bingo-e8e9.web.app>:

   ```bash
   firebase deploy --only hosting --project <project-id>
   ```

Run locally with `python3 -m http.server 5173`.

## Data

| Path | Contents |
| --- | --- |
| `games/{code}/players/{uid}` | `n` name, `c` color index, `m` marks as a 25-bit mask, `l` completed lines, `b` first-bingo time, `v` X-Mas vote, `xa` last X-Mas trigger, `on` online flag, `t` server timestamp |
| `games/{code}/squares/{id}` | House squares: `t` text, `by` uid, `n` name, `ts` server timestamp. The newest 100 are read. |

Firestore has no disconnect hook, so each client rewrites its player doc every
2 minutes. A player shows as "(away)" when `on` is false (tab closed) or `t` is
more than 5 minutes old, and drops off the scoreboard after 6 hours.

Local state is saved in `localStorage` under `hmb1`.

## R mode

R mode (adult-humor squares, black-and-red theme) has no visible switch, so the
game is safe to share with kids. To toggle it, press and hold the page title
for 3 seconds. It is per device and off by default. House squares are shared
with everyone in the game code regardless of R mode.

## Test before game night

- [ ] Two phones on the same game code both show "Live" and each other's names
- [ ] Marking a square updates the other phone's mini card within a second or two
- [ ] A square added on one phone appears under "from <name>" on the other
- [ ] Two of two votes triggers X-MAS'D on both phones; one of two does not
- [ ] A bingo on one phone shows a toast on the other
- [ ] Closing one phone's tab marks that player "(away)"

## Known limits

- Scores are not kept between games; Firestore holds only the last state per player.
- "First to bingo" compares device clocks, so clock drift can pick the wrong winner in a close race.
- Old game codes are never cleaned up; delete them from the console.
- Anyone with an invite link can join and add squares.
