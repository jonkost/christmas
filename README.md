# Holiday Movie Bingo

A multiplayer bingo game for watching cheesy holiday TV movies. Every player
gets their own random card; the game code shares tonight's pattern, scores,
house squares and the X-Mas vote.

One static file, no build step: [index.html](index.html), plus three images:
`free.png` (the gift on the free space), `stamp.png` (the tree stamp on marked
squares) and `icon.png` (favicon and home-screen icon). Live sync uses Cloud
Firestore with anonymous auth. Until the Firebase config is pasted in, the page
runs in solo mode.

## How a game night goes

Setup is four short steps, done before the movie starts:

1. **You**: name and colour.
2. **Your game**: the game code, an Invite button (share sheet or copy link),
   and who has joined. "Join a different game" switches codes.
3. **Pick tonight's game**: choose a pattern (see below). It is shared, so
   everyone in the game code plays the same one.
4. **Your card**: tap a square to swap it, or deal a whole new card. **All
   cards & decks** chooses which cards can be dealt (see below). Then **Lock my
   card & start**.

Once locked, the screen shows only what is needed during the movie: tonight's
pattern and how many squares to go, other players' status, and the card,
which fills the screen. The card's rows are sized to fit the screen, not the
words in them: a square with a lot of words gets smaller text (down to 10px)
rather than making every row taller. Tapping marks a square with the tree stamp; tapping again
unmarks it. The lock button (top right) opens a sheet with scores, the game
code with **Switch game**, the X-Mas vote, the invite link and **Unlock card**,
which goes back to setup without clearing marks.

The game code is remembered on each phone and kept in the address bar. Opening
the page without a game link (a bookmark, the home-screen icon, a typed address)
goes back to the last game played on that phone; an invite link switches to its
game.

## Smack talk

Once someone else is in the game, a red **Smack talk** button sits in front of
the other players' chips above the card. It opens a tray of emotes (😂 🙄 😱 😭
🥰 🤦 👀 🔥 😴 🎄) and taunts ("Nice try, elf.", "That doesn't count!", …).
Tapping one sends it. It pops up on every phone in the game with the sender's
name: taunts drop in as speech bubbles at the top, emotes float up the screen.

Smack talk goes to everyone by default. To aim it at one player, tap their chip
(or pick them under **To** in the tray). Everyone still sees it, as
"Sam → Alex"; the target sees "→ you" with a gold ring, and their phone buzzes
if it can. Only the built-in emotes and taunts can be sent, never free text.
Each phone can send one every 1.5 seconds.

## Cards and decks

**All cards & decks** (step 4) lists every deck. Switch a whole deck on or off,
or open it and tap single cards to take them out of play. "Our picks" go on
every card (switch it off to mix them in with the rest instead).

| Deck | What's in it |
| --- | --- |
| Our picks | The family favorites, on every card |
| Classic | The standard plot beats |
| Funny | Things that don't add up |
| Production value | Bad audio, AI music, fake snow and other budget giveaways |
| Fresh | Newer trends |
| House squares | Squares anyone in the game added, shared with everyone |
| R mode | Only listed while R mode is on |

**Create** makes your own deck (inside jokes, say) and adds cards to it. Your
own decks stay on that phone. Squares players made up, from house squares or
custom decks, have a small red corner on the card. Changes apply when you swap a
square or deal a new card. If too few cards are switched on to fill a card, it
tops up from the built-in decks.

## Game modes

| Group | Pattern | To win |
| --- | --- | --- |
| Classics | Line | Five in a row, column or diagonal |
| | Double Bingo | Any two lines at once |
| | Four Corners | All four corners |
| | Postage Stamp | A 2×2 block in any corner |
| | Letter X | Both diagonals, corner to corner |
| | Plus Sign | The middle row and the middle column |
| | Picture Frame | Every square around the edge |
| | Blackout | Every square on the card |
| Holiday specials | Christmas Tree | The whole tree, star to trunk |
| | Candy Cane | The hook and the stick |
| | Wreath | The ring around the free space |
| | Snowflake | The X and the plus together |

For shaped patterns, squares outside the shape fade on the card so you can see
what counts. A square that would finish a bingo glows gold. Anyone in the game
can change the pattern; every phone switches live and shows who changed it. If
a locked card's marks already complete the new pattern, that player gets the
BINGO celebration straight away.

## Setup

1. Firebase console → Authentication → Sign-in method → turn on **Anonymous**.
2. Project settings → Your apps → add a web app (`</>`). Copy `apiKey`,
   `authDomain`, `projectId` and `appId` into `FIREBASE_CONFIG` in
   `index.html` (search for "PASTE YOUR FIREBASE CONFIG HERE").
   These values are not secret; access is controlled by the rules.
3. Publish the rules. This replaces the project's existing Firestore rules, so
   merge by hand if the database is shared with another app. Until rules that
   include `games/{code}` are published, each phone keeps its own pattern
   instead of sharing one; until rules that include `games/{code}/talk` are
   published, the Smack talk button stays hidden. Publish the rules before
   the page, so new pages never meet old rules.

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
| `games/{code}` | Tonight's pattern: `p` pattern id (`line`, `tree`, …), `by` uid and `n` name of whoever picked it, `t` server timestamp. No doc means Line. |
| `games/{code}/players/{uid}` | `n` name, `c` color index, `m` marks as a 25-bit mask, `l` bingos in tonight's pattern (scoreboards recompute this from `m`), `b` first-bingo time, `v` X-Mas vote, `xa` last X-Mas trigger, `on` online flag, `t` server timestamp |
| `games/{code}/squares/{id}` | House squares: `t` text, `by` uid, `n` name, `ts` server timestamp. The newest 100 are read. |
| `games/{code}/talk/{uid}` | Each player's latest smack talk: `e` emote or taunt id (the app's fixed list), `to` uid it's aimed at (`""` for everyone), `n` name, `c` color index, `t` server timestamp. The rules allow one write per second per player. A phone shows only what arrives while it's open, and nothing older than 45 seconds. |

Firestore has no disconnect hook, so each client rewrites its player doc every
2 minutes while the page is open. Phones sit locked between marks during a
movie, so a player shows as "(away)" only when `on` is false (tab closed) or `t`
is more than 30 minutes old. Away players don't count toward the X-Mas vote, and
they drop off the scoreboard after 6 hours.

A player doc is written only after the player has entered a name, so opening
the page never adds a nameless "Player" to the scoreboard.

Local state (card, marks, pattern, setup step, lock, game code, cards switched
off, custom decks) is saved in `localStorage` under `hmb1`.

## R mode

R mode (adult-humor squares, black-and-red theme) has no visible switch, so the
game is safe to share with kids. To toggle it, press and hold the page title
for 3 seconds. It is per device and off by default. House squares are shared
with everyone in the game code regardless of R mode.

## Test before game night

- [ ] Two phones on the same game code both show "Live" and each other's names
- [ ] Reopening the page without the invite link (bookmark or home-screen icon) lands in the same game
- [ ] A phone locked for 10 minutes still counts as playing, not "(away)"
- [ ] Picking a pattern on one phone switches the other phone, with a "<name> switched the game" toast
- [ ] Switching to a pattern your marks already complete shows the BINGO celebration
- [ ] After locking, tapping marks squares; after unlocking, tapping swaps them
- [ ] Marking a square updates the other phone's mini card within a second or two
- [ ] A square added on one phone appears under "from <name>" on the other
- [ ] Two of two votes triggers X-MAS'D on both phones; one of two does not
- [ ] A bingo on one phone shows a toast on the other
- [ ] An emote sent on one phone floats up on the other with the sender's name
- [ ] Tapping a player's chip and sending a taunt shows "→ you" with a gold ring on their phone
- [ ] Closing one phone's tab marks that player "(away)"

## Known limits

- Scores are not kept between games; Firestore holds only the last state per player.
- "First to bingo" compares device clocks, so clock drift can pick the wrong winner in a close race.
- Old game codes are never cleaned up; delete them from the console.
- Anyone with an invite link can join and add squares.
- Card rows on phones never get shorter than 66px, so with other players in the game the play screen needs about 640px of height. An iPhone SE in Safari with its toolbars showing has less, so the bottom row needs a little scroll; opened from the home-screen icon, the whole card fits.
