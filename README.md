# Holiday Movie Bingo

A multiplayer bingo game for watching cheesy holiday TV movies. Every player
gets their own random card; the game code shares tonight's pattern, scores,
house squares, the X-Mas vote and the movie itself: its title, a "Christmas"
counter and everyone's rating. It also has Christmas movie trivia for the
family, and the whole page is a snow globe.

One static file, no build step: [index.html](index.html), plus three images:
`free.png` (the gift on the free space), `stamp.png` (the tree stamp on marked
squares) and `icon.png` (favicon and home-screen icon). Live sync uses Cloud
Firestore with anonymous auth. Until the Firebase config is pasted in, the page
runs in solo mode.

## How a game night goes

Setup is four short steps, done before the movie starts:

1. **You**: name and color, and a holiday name if you want one (see below).
   Tapping Next with no name opens the holiday name maker.
2. **Your game**: the game code, an Invite button (share sheet or copy link),
   who has joined, and **Tonight's movie** (optional). "Join a different game"
   switches codes.
3. **Pick tonight's game**: choose a pattern (see below). It is shared, so
   everyone in the game code plays the same one.
4. **Your card**: tap a square to swap it, or deal a whole new card. **All
   cards & decks** chooses which cards can be dealt (see below). Then **Lock my
   card & start**.

Once locked, the screen shows only what is needed during the movie: tonight's
pattern and how many squares to go, other players' status, the card, which
fills the screen, and the movie bar under it (see below). The card's rows are sized to fit the screen, not the
words in them: a square with a lot of words gets smaller text (down to 10px)
rather than making every row taller. Tapping marks a square with the tree stamp; tapping again
unmarks it. The lock button (top right) opens a sheet with scores, the game
code with **Switch game**, tonight's movie, **Start a new game** (see below),
the invite link and **Unlock card**, which goes back to setup without clearing
marks.

The game code is remembered on each phone and kept in the address bar. Opening
the page without a game link (a bookmark, the home-screen icon, a typed address)
goes back to the last game played on that phone; an invite link switches to its
game.

## Starting a new game

**Start a new game** in the lock menu deals you a fresh card (marks cleared) and
goes back to step 2 for the next movie. Everyone keeps their name. Pick one:

- **Use a new code** (the default, so each movie gets its own game): the app
  suggests one like `tinsel-168` (🎲 for another, or type your own) and moves
  you there, to an empty scoreboard.
- **Keep the code**: everyone stays in the same game. Tonight's movie and
  pattern carry over; change them in steps 2 and 3.

Everyone else in the game gets a "New game!" pop-up: **Get my fresh card** (or
**Join** the new code) or **Keep my card**. A phone that was closed gets the
pop-up when it next opens, for up to a day. A card with nothing marked yet
counts as part of the new game without asking. Players who haven't opened the
game since the new one started are left off the scoreboard until they do, so
last night's bingos don't show.

Once a phone moves to a new code, old invite links, bookmarks and home-screen
icons for the old game open the new one instead. A home-screen icon always
reopens the game that phone was last in.

## Holiday names

**Make my holiday name** (step 1) asks five quick questions: your name, naughty
or nice, favorite cookie, a crown (King, Queen, Prince, Princess, Duke,
Duchess, Captain or Head Elf) and a holiday hometown. The answers make a name
like "King Snow Sprinkle Sam of Candytown": naughty or nice picks the first
word (Snow, Twinkle, … or Coal, Humbug, …), the cookie picks the second.
**Shuffle** picks those two words again.

The full name shows on the scoreboard, under "Who's here" and in BINGO toasts.
Chips, smack talk and movie toasts use the short form, "King Sam". Changing
the name in step 1 updates the holiday name with it; **Just my name** goes back
to a plain name.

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

## Movie night

A bar under the card keeps score of the movie itself, shared by everyone in the
game:

- **🎄 "Christmas" counter**: tap it every time someone in the movie says
  "Christmas". The whole room can tap: taps from different phones within 3
  seconds count once, and the later phone shows "Sam got it" instead. Press and
  hold to take back your own last count, or use **Undo my +1** in the movie
  sheet.
- **They said the title!**: tap it when a character says the movie's title. A
  banner drops in on every phone with the title, who heard it first and how
  many times tonight. A second tap within 15 seconds is ignored.
- **Rate** opens the movie sheet: the title, both counts, and a rating each
  player picks from ❤️ Love, 👍 Like, 👎 Dislike or X-Mas'd (a TV with a red X),
  with the tally and everyone's pick. Tapping your pick again clears it. Ratings also show next
  to each player under "Who's winning".

**X-Mas'd is the X-Mas vote.** When a majority of the players in the game rate
the movie X-Mas'd, every phone shows X-MAS'D and the movie is off the air.
Dealing fresh cards from there clears the movie and goes back to step 2 to name
the next one.

The title is optional; the counter and ratings work without one. It can be set
in step 2 or in the movie sheet, and everyone gets a "Sam picked tonight's
movie" toast. A different title on a movie that already has counts or ratings
starts a new movie at zero; **Same movie? Just fix the title** keeps them.
**Start the next movie** (tap twice) clears the title, counts and ratings. A
movie with no title change or count for 4 hours is over, so the next night
starts fresh.

## Christmas trivia

The **Trivia** tag hanging from the lights at the top of the page (or
**Trivia** in the lock menu) opens family trivia about Christmas movies. One
phone runs it: read each question and its four choices out loud, tap **Show the
answer**, then tap everyone who got it right. Each right answer is a point.

- **Who's playing**: type names, or tap **Add everyone in this game** for the
  players in tonight's bingo game. Teams work too. With no names, the family
  plays as one team.
- **Questions**: **Kids** (easy only), **Family** (a mix that goes from easy to
  hard; 10 questions are 3 easy, 4 medium and 3 hard) or **Movie buffs**
  (medium and hard). Pick 10 or 20.
- There are 133 questions: 34 easy, 54 medium and 45 hard, from classics like
  "It's a Wonderful Life" and "Rudolph" to "Elf", "Klaus" and Hallmark and
  Netflix movies. Many come with a fun fact after the answer.
- **Skip this one** swaps in another question of the same level. **End game**
  (tap twice) goes to the scores.
- The winner gets a trophy, confetti and a shake of the snow globe. **Play
  again** keeps the players and deals new questions.

A phone doesn't repeat a question until it has asked every question at that
level. Scores and the game in progress stay on that phone, so closing the
trivia or the page picks up where you left off. Nothing is shared with the
other phones, and trivia needs no database rules.

## Snow globe

Snow falls behind everything, and the page is a snow globe: shake it and the
snow swirls around the screen, big flakes drift over everything, and it slowly
settles. It gets shaken by:

- tapping the little snow globe hanging from the lights (which also opens its
  settings),
- a bingo or a trivia winner,
- shaking the phone, once **Shake your phone to stir it** is on. iPhones ask
  for permission first, so it starts off there and on other phones that ask.

The settings (in the snow globe sheet, or **Snow globe** in the lock menu) are
per phone: **Blizzard** (the default), **Light** or **Off**. Phones set to
reduce motion get still snow and no swirl. Like the lights, the snow pauses
after 90 seconds without a touch, to save battery during the movie.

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
   published, the Smack talk button stays hidden; until rules that include
   `games/{code}/movie` are published, the movie bar stays hidden and the menu
   shows a plain **X-Mas it** vote instead; until player docs may carry `f`,
   other phones see only the short form of holiday names; until rules that
   include `games/{code}/round` are published, **Start a new game** deals only
   your own card and nobody else is asked. Publish the rules before the page,
   so new pages never meet old rules.

   ```bash
   firebase deploy --only firestore:rules --project <project-id>
   ```

4. GitHub Pages serves `index.html` from `main` at
   <https://jonkost.com/christmas/>; pushing updates it. The old address,
   jonkost.com/holiday_bingo, forwards there and keeps the game code (that page
   lives in the jonkost.github.io repo). Firebase Hosting serves the same file
   at <https://holiday-movie-bingo-e8e9.web.app>:

   ```bash
   firebase deploy --only hosting --project <project-id>
   ```

Run locally with `python3 -m http.server 5173`.

## Data

| Path | Contents |
| --- | --- |
| `games/{code}` | Tonight's pattern: `p` pattern id (`line`, `tree`, …), `by` uid and `n` name of whoever picked it, `t` server timestamp. No doc means Line. |
| `games/{code}/players/{uid}` | `n` name (the short form of a holiday name), `f` full holiday name (only when there is one, up to 80 characters), `c` color index, `m` marks as a 25-bit mask, `l` bingos in tonight's pattern (scoreboards recompute this from `m`), `b` first-bingo time, `v` X-Mas vote, `xa` last X-Mas trigger, `on` online flag, `t` server timestamp |
| `games/{code}/squares/{id}` | House squares: `t` text, `by` uid, `n` name, `ts` server timestamp. The newest 100 are read. |
| `games/{code}/talk/{uid}` | Each player's latest smack talk: `e` emote or taunt id (the app's fixed list), `to` uid it's aimed at (`""` for everyone), `n` name, `c` color index, `t` server timestamp. The rules allow one write per second per player. A phone shows only what arrives while it's open, and nothing older than 45 seconds. |
| `games/{code}/movie/now` | Tonight's movie: `mt` title, `mi` id (new for each movie), `by` uid and `t` server timestamp of the last title change, `xc` "Christmas" count with `xt` time and `xb` uid of the last count, `tc` title count with `tt` time and `tb` uid, `rt` ratings by uid (1 Love, 2 Like, 3 Dislike, 4 X-Mas'd). The rules let a count go up only by one, from a different player only 3 seconds after the last count (15 seconds for the title), let a player take back only their own last count, and let each player change only their own rating. |
| `games/{code}/round/now` | The latest new game: `ri` id, `by` uid and `n` name of whoever started it, `t` server timestamp, `to` the new game code everyone is asked to move to (`""` to stay). |

Firestore has no disconnect hook, so each client rewrites its player doc every
2 minutes while the page is open. Phones sit locked between marks during a
movie, so a player shows as "(away)" only when `on` is false (tab closed) or `t`
is more than 30 minutes old. Away players don't count toward the X-Mas vote, and
they drop off the scoreboard after 6 hours.

A player doc is written only after the player has entered a name, so opening
the page never adds a nameless "Player" to the scoreboard.

Local state (card, marks, pattern, setup step, lock, game code, cards switched
off, custom decks, the last new game answered in each game code, and which
newer game the phone moved on to from each old one) is saved in
`localStorage` under `hmb1`. Trivia (players, the game in progress and the
questions already asked) is under `hmbTv`, and the snow settings are under
`hmbFx`.

## R mode

R mode (adult-humor squares, black-and-red theme) has no visible switch, so the
game is safe to share with kids. To toggle it, press and hold the page title
for 3 seconds. It is per device and off by default. House squares are shared
with everyone in the game code regardless of R mode.

## Test before game night

- [ ] Two phones on the same game code both show "Live" and each other's names
- [ ] A holiday name made on one phone shows in full on the other phone's scoreboard, and as "King Sam" on its chip
- [ ] Reopening the page without the invite link (bookmark or home-screen icon) lands in the same game
- [ ] A phone locked for 10 minutes still counts as playing, not "(away)"
- [ ] Picking a pattern on one phone switches the other phone, with a "<name> switched the game" toast
- [ ] Switching to a pattern your marks already complete shows the BINGO celebration
- [ ] After locking, tapping marks squares; after unlocking, tapping swaps them
- [ ] Marking a square updates the other phone's mini card within a second or two
- [ ] A square added on one phone appears under "from <name>" on the other
- [ ] Two of two X-Mas'd ratings trigger X-MAS'D on both phones; one of two does not
- [ ] Naming the movie on one phone shows the title on the other phone's ticket, with a toast
- [ ] Both phones tapping 🎄 within 3 seconds counts one "Christmas"; holding 🎄 takes back your own
- [ ] "They said the title!" drops the banner on both phones; a second tap right after is ignored
- [ ] A rating on one phone shows in the other's movie sheet and under "Who's winning"
- [ ] A bingo on one phone shows a toast on the other
- [ ] An emote sent on one phone floats up on the other with the sender's name
- [ ] Tapping a player's chip and sending a taunt shows "→ you" with a gold ring on their phone
- [ ] Closing one phone's tab marks that player "(away)"
- [ ] **Start a new game** on one phone pops up "New game!" on the other; **Get my fresh card** clears its marks
- [ ] **Start a new game** with a new code moves the other phone over with **Join**
- [ ] Tapping the snow globe up top swirls the snow; with **Shake your phone to stir it** on, shaking the phone does too
- [ ] A trivia game of 10 runs from setup to the winner, and closing the page halfway picks up at the same question

## Known limits

- Scores are not kept between games; Firestore holds only the last state per player.
- "First to bingo" compares device clocks, so clock drift can pick the wrong winner in a close race.
- Old game codes are never cleaned up; delete them from the console.
- Anyone with an invite link can join and add squares.
- Card rows on phones never get shorter than 62px (66px on 320px-wide phones), so with other players in the game and the movie bar showing, the play screen needs about 650px of height. An iPhone SE in Safari with its toolbars showing has less, so the bottom of the card and the movie bar need a little scroll; opened from the home-screen icon, both fit.
- The movie counts trust the room: anyone in the game can count a "Christmas", retitle the movie, start the next one or start a new game. Two different phones tapping 🎄 within 3 seconds count once, even if the movie really said it twice.
