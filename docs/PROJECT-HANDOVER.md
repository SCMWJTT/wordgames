# Word games project: complete handover

**Read this first.** It is the single document needed to continue the project. With this file and access to the GitHub repo `SCMWJTT/wordgames`, a new session can pick up exactly where we left off.

- Last updated: 28 November 2026, at **Masterword build 8** (live on `main`).
- The art and sound spec for theme packs is a separate file in the same folder, `docs/THEME-ART-SPEC.md`, written for the artist. Part D below summarises it.
- Older documents (HANDOVER-COMPLETE.md, THEME-SPEC.md, ART-SPEC v1, DEVELOPER-HANDOVER v2, THEME-ART-SPEC v2, BOARD-THEME-SPEC v3 and v4) are **superseded** by this file and THEME-ART-SPEC.md.

---

## Contents

- **Part A: Orientation** (how to restart, owner, working style, accounts)
- **Part B: The product** (games, features, rules, the high-score variant)
- **Part C: The code** (repo layout, architecture, settings, themes engine, publishing)
- **Part D: Themes and art** (status, what is themed, spec summary)
- **Part E: Status, to-do and roadmap** (cleanup, MiniWord and Bigword, stores, marketing, other games)
- **Part F: Reference** (board layouts, bags, values, build history, legacy games, testing)

---

# Part A: Orientation

## A1. How to restart in a new session

1. Give the session access to the GitHub repo **`SCMWJTT/wordgames`** (public). The session should clone it and work on a branch.
2. First message, for example: *"Read docs/PROJECT-HANDOVER.md in the SCMWJTT/wordgames repo, then tell me you understand. Today's job: [task]."*
3. The session pushes a **branch**; the owner merges it into `main` on GitHub. That is the agreed workflow.
4. If the session cannot push (no GitHub access), it delivers a zip of changed files with exact folder instructions instead.

## A2. The owner and how to work with him

- **Wilmark** (GitHub `SCMWJTT`), Trinidad and Tobago. Company: Cynmark Systems Limited. Windows PC, Android phone, Chrome, GitHub Desktop.
- He is **not a programmer**. Keep answers short and in plain language. No jargon without explanation.
- He has played Scrabble-style games for a long time and considers this the best version he has played. He cares most about **smooth play on the phone** and a **clean, calm look**.

**Working rules (from his preferences and experience):**
- **Answers:** short and concise. One path, not a list of alternatives, unless he asks to discuss options.
- **Before coding:** ask when requirements are unclear, one question at a time, and only real questions. Plan first for anything big.
- **Delivering:** only changed files, with the destination folder named. Say exactly what was and was not tested. **Real-phone feel is only ever confirmed by him**; simulated tests are not a substitute.
- **Code he edits by hand:** explicit find-and-replace instructions, or whole files. No "same as before" placeholders.
- **Troubleshooting:** look at the problem and ask questions before writing new code.
- **Results on screen:** code that does something should report the outcome on screen.
- **Keep it simple:** browser-based, no build tools, no frameworks, minimal dependencies.
- **Trademark:** never use the word "Scrabble" in app names, store listings, ads or in-game text.

## A3. Accounts, sites and folders

| Item | Value |
|---|---|
| GitHub user | `SCMWJTT` |
| Main repo | **github.com/SCMWJTT/wordgames** (public) |
| Live site | **https://wordgames.cynmark.app/** (GitHub Pages, custom domain via the `CNAME` file in the repo root) |
| Masterword | https://wordgames.cynmark.app/masterword/ |
| Local folder | `H:\DEV\_CODEII\Misc\wordgames` |
| Domain | `cynmark.app`, DNS on Cloudflare. CNAME record `wordgames` points to `scmwjtt.github.io`, **DNS only** (grey cloud). |
| Legacy games (old code, superseded) | MiniWord build 2: repo `SCMWJTT/miniword`, https://miniword.checkmysite.online/, folder `H:\DEV\_CODEII\Misc\miniword`. Bigword build 10: repo `SCMWJTT/bigword`, https://bigword.checkmysite.online/, folder `H:\DEV\_CODEII\Misc\bigword`. |
| Related app | WordSolve (word finder): https://wordcheck.checkmysite.online, folder `H:\DEV\_CODEII\Misc\wordsolve` |
| Old theme site idea | `wdthemes.checkmysite.online` was planned but **dropped**; themes now live inside the wordgames repo. |

Everything in the repo and on the site is public. Never put a copyrighted word list in it. ENABLE is public domain; the owner's own SOWPODS list stays on his phone and is loaded through Settings > Word list.

---

# Part B: The product

## B1. The games

One shared engine and screen code, one theme system, several games that differ only in their settings file (`config.js`).

| Game | Board | Rack | Bag | Bingo bonus | Status |
|---|---|---|---|---|---|
| **Masterword** | 15 x 15 (standard layout) | 7 | 100 (98 letters + 2 blanks) | 50 | **Built** on the shared core, build 8, live |
| **MiniWord** | 13 x 13 | 6 | 76 (74 + 2 blanks) | 40 | Legacy single-file build 2 exists; **to be rebuilt** on the shared core |
| **Bigword** | 17 x 17 | 8 | 130 (126 + 4 blanks) | 100 | Legacy single-file build 10 exists; **to be rebuilt** on the shared core |

Design intent: MiniWord is the quick, friendly game (expected to be the most popular). Masterword is the standard game. Bigword is the long game. MiniWord may drop the scratch row (not decided; it is one setting, `scratch: false`).

All games: you play against the computer, with no ads and no tracking. They run entirely on the phone and work offline after the first visit. They install from the browser to the home screen.

The site's front page (`index.html`) is a game chooser: Masterword is live, the other two show "coming soon".

## B2. Features (what the player sees)

### Placing tiles
- **Drag** a tile from the rack to the board. The square it will land on is highlighted, and that is exactly where it drops (no jumping to other squares). On a phone the tile floats above the finger so the finger does not hide the target; it floats lower near the rack, so the bottom rows stay reachable.
- **Tap to place:** tap a tile (it lifts), then tap a square or a position in the rack.
- **Double-tap a tile:** it goes on the board straight after the tiles already placed this turn, in the chosen direction.
- **Live check while dragging:** a grey bubble shows the score the word would make there, or a cross if it is not a word. The information line names the words and points.
- **Score bubbles:** blue = your valid total, red cross = not a word, orange = the computer's last move. Bubbles are drawn on top and kept inside the board, even on the outer rows.
- **Tiles placed this turn:** drag them again to move them; tap one to send it back to the rack.
- **Blanks:** a letter picker opens when a blank is placed.
- **Play** lights up only when the placement is a valid move, and shows the score ("Play 34").

### The rack and scratch row
- **The rack** holds your tiles. Drag a tile within it to reorder; the other tiles slide aside.
- **The scratch row** (optional, Settings) is a second row for trying words. A tile is always in exactly one place, rack or scratch row. Drag it anywhere in either row; the drop goes exactly where you direct it.
- **Feedback** under the scratch row: "✓ WORD: face value N" or "✕ not a word". With a blank, it lists which letters would work.
- **Paste:** type or paste letters, and the matching tiles move from the rack into the scratch row in order.
- **Clear** sends the scratch row back to the rack.
- **Direction toggle (→ ↓)** in the scratch row header sets which way lifted words and double-tapped tiles go.

### Hold and lift (word groups)
- **Lifting:** press and hold a tile in the scratch row for about 0.4 s. The whole run of touching tiles lifts as one piece. **It does not have to be a word**: it can be threaded around existing board tiles to form words.
- **Held where you grab it:** the tile under your finger stays by your finger, and the rest of the word runs away from it in the chosen direction. Grab the left end and the word runs right; grab the right end and it runs left (top or bottom when the direction is ↓). The floating word is exactly square-sized and see-through, so it lines up with where it will land.
- **Settings:** the height of the word above the finger is "Word height above the finger" (default 24 px).
- **Threading:** on the board, the letters skip squares that already hold tiles, so a sequence can wrap through existing words.
- **Landing preview:** landing squares show blue with the score when valid, and red when it is not a word. If the word would run off the board, they show red and letting go leaves it where it was.
- **A dropped word stays a group** until Play or Recall. Dragging any of its tiles moves the whole word; tapping one sends the word back to the scratch row; dragging it onto the scratch row or rack also sends it back.
- **Recall** sends groups back to the scratch row in their original order, and single tiles back to the rack.
- The group survives closing and reopening the app.

### Board view
- **Pinch** to zoom, **drag with one finger** to pan, **double-tap** to zoom in or out, and the **mouse wheel** zooms on a PC.
- **Auto-zoom** after the first tile is dropped (Settings: off, 130, 160, 200 or 250%).
- **Zoom-out button** on the board corner, shown only while zoomed in.
- While a tile is in the air the board does not move, except that holding a tile at the board's edge while zoomed in pans slowly.
- Play, Recall and the computer's move zoom back out.

### Other buttons and screens
- **Recall, Shuffle, Swap** (needs at least a rack's worth of tiles in the bag) and **Pass**.
- **Bag:** tap the bag count in the header to see the unseen tiles (bag plus the computer's rack). This can be turned off in Settings.
- **Menu:** Settings, Scores and history, Developer, Cancel game and restart, and the build number.
- **Scores and history:** games, wins and losses, averages, best game, highest single play, bingos, and the last 10 games.
- **End of game:** the bag is empty and someone's rack is empty, or there have been 6 passes in a row. Remaining tile values are subtracted (and added to whoever went out).

### Settings
| Group | Settings |
|---|---|
| Look | Theme; Light or dark (same as phone, light, dark); Theme picture strength (painted themes, 30 to 100%); Board see-through (moving backgrounds only); Square symbols (from the theme, or the shared Standard set); Letter size on tiles (Normal, Large, Extra large, Huge, Biggest); Points size |
| Sound and movement | Sound effects; Background music; Moving decorations |
| Game | Who plays first (random, me, computer, take turns); Computer level (easy, medium, hard); Computer avoids rare and obscene words |
| Help my luck | Balance vowels and consonants; Avoid duplicate letters; Avoid awkward tiles (Q without U, J Q X Z V together); Allow viewing unseen tiles; Show the scratch row |
| Movement | Tile height above the finger (0 to 90 px, default 48); Word height above the finger (default 24); Zoom after first tile; Vibration feedback |
| Word list | Load your own word list (.txt, stored on the phone), or use the built-in list |

### Help my luck
This changes how **your** tiles are drawn (never the computer's). It keeps vowels within limits and near a target share, limits duplicate letters, and avoids awkward combinations. It is tuned per game in `config.js` (`luck` and `tiers`). Rules are relaxed step by step only when nothing fits.

### Sound and movement (engine built, content minimal)
- **Sound effects:** pick, drop, not-a-word, play, bingo, computer move, win, lose. A standard set exists in `art/sounds/`; themes can supply their own.
- **Music:** a calm 64-second loop (`art/music/calm.mp3`, made in code as a placeholder). It plays after the first tap, because phones block sound until the player touches the screen. Music and effects switch off separately.
- **Movement:** the engine supports floating particles, a centre-piece animation, a bingo/win burst and a drop sparkle, all from sprite strips. It also supports moving backgrounds (looping video or sliding picture layers). All movement pauses while a tile is in the air, when the app is hidden, or when "Moving decorations" is off (it starts off if the phone asks for reduced motion). **No current theme uses movement**: the test themes that did were removed in build 8.

### Developer page (temporary)
Menu > Developer (`core/dev.js`):
- Edit tile counts, values and tiers, the Help my luck numbers and the bingo bonus. Saved values override `config.js` until Reset.
- "Show text for config.js" prints the values ready to paste.
- **Test draws:** 1,000 racks, with help off versus on.
- **Simulation:** the computer plays both sides (levels and speed are chosen). The player side uses Help my luck. Your real game comes back when you stop. Simulated games are not recorded in history.
- **Ask before cancelling a game.**
- **Test only: the player who goes first gets one blank and no S in their first rack** (see B4).

**Plan:** remove the developer page before release, but keep some of its luck features as normal settings (see E2).

## B3. Rules and scoring

- **Scoring:** standard. Letter multipliers (TL x3, DL x2) and word multipliers (TW x3, DW x2, centre star x2) count only for newly placed tiles. Every word formed counts. Blanks score 0. Using the whole rack adds the bingo bonus.
- **Placement:** the first word must cover the centre square and be at least two letters. Later words must connect to existing tiles, in one line, with no gaps.
- **Dictionary:** ENABLE (public domain), about 171,600 words after filtering to 2 to 15 letters (up to the board size). `common.txt` (common words) and `bad.txt` (obscene words) let the computer avoid rare and offensive words.
- **Computer player:** it generates every legal move (anchor-based search over a letter tree) and scores each.
  - **Hard** takes the best move.
  - **Medium** picks at random from the top 8.
  - **Easy** picks from the lower part of the list.
  - When it has no move, it swaps (if the bag allows) or passes.

## B4. The owner's high-score variant ("Power start")

The owner plays a variation he is hooked on. **The aim is not to beat the computer but to maximise his own score, chasing turns of over 100 points.**

**How it works today:** Developer page > "Test only: the player who goes first gets one blank and no S in their first rack", with "Who plays first" set to Me.

**His strategy:**
1. Open with a **bingo through the centre star**, choosing a word that can take a plural, or an 8-letter word ending in D or R (on the 15 board).
2. On the second turn, extend that word with S, D or R so the new bingo starts or ends on a **triple word square**, for another large score.
3. Repeat, chaining bingos into the next triple word squares.

**Ideas for making it a proper mode later (not built):**
- A named game mode in Settings, for example "Score challenge":
  - The blank-and-no-S opening rack.
  - The computer plays quietly or not at all.
  - A running total, the count of 100+ turns, best turn and best game, with its own history separate from normal games.
- Optionally a hint showing which TW squares the current word can reach.

---

# Part C: The code

## C1. Repo layout

```
wordgames\                         (repo root = the website root)
  index.html                       game chooser page
  CNAME                            custom domain for GitHub Pages (never delete)
  .nojekyll                        empty; keeps GitHub from hiding files (needed for Android packaging later)
  .gitattributes
  core\                            shared by every game
    engine.js                      dictionary, scoring, move generator, computer player, Help my luck draw (no screen code)
    game.js                        everything on screen: board, tiles, dragging, zoom, turns, settings, themes, sound, movement
    core.css                       shared styles (colours come from the theme through CSS variables)
    dev.js                         developer page (temporary)
    enable.txt  common.txt  bad.txt   word lists
  art\                             shared art (same in every theme)
    logo-masterword.svg  logo-miniword.svg  logo-bigword.svg  logo-wordgames.svg   header logos (tile blocks: M red, M honey, B blue)
    icon-masterword.svg  icon-miniword.svg  icon-bigword.svg   app icon masters (1024 x 1024)
    bag.svg  ic-*.svg              bag and button icons (play, recall, shuffle, swap, pass, menu, zoomout, across, down, close, settings, stats)
    squares\index.json             list of shared square-symbol sets
    squares\standard\tw dw tl dl st .svg   the standard symbols (sunburst, solid star, diamond, dot, star)
    sounds\*.mp3                   standard sound effects (made in code)
    music\calm.mp3                 placeholder calm music loop (made in code, 64 s)
  themes\
    index.json                     list of themes shown in Settings (order = order in the list)
    classic\                       default look: tile.svg, rack.svg (the wooden tile and rack used by every theme), theme.json
    autumn\ carnival\ christmas\ ocean\ space\   painted themes: board.webp, bg.webp, pack.txt, theme.json
  masterword\                      one small folder per game
    index.html                     loads config.js, core/engine.js, core/game.js, core/dev.js
    config.js                      the game's rules: board, bag, values, rack size, bingo, luck, build number
    manifest.json                  installable app details
    sw.js                          offline service worker
    icon-192.png  icon-512.png     app icons (exported from art/icon-masterword.svg)
  docs\
    PROJECT-HANDOVER.md            this file
    THEME-ART-SPEC.md              art and sound spec for theme packs
    templates\board-template.png   layout template for the board picture
    templates\background-template.png   layout template for the background picture
```

**Adding a game** (MiniWord or Bigword): copy the `masterword` folder, change `config.js` (id, name, logo, board, bag, rackSize, bingo, scratch, luck, build), `manifest.json`, the icons and the cache name in `sw.js`. Then add the game to the chooser page. No engine or screen code is copied.

## C2. Architecture in brief

- **No framework, no build step.** Plain HTML, CSS and JavaScript files served as they are.
- **The board is one canvas.** Its static layer (surface or board picture, grid, premium squares) is drawn once into a cached picture and reused. During a drag, only tiles, highlights and bubbles are redrawn. This made dragging smooth even with painted boards.
- **Tiles in the rack and scratch row** are page elements moved with transforms only. A dragged tile becomes one floating element moved each animation frame; positions are measured when the drag starts.
- **A tile is in exactly one place** (rack slot, scratch slot, board, or in the air). This fixed the old "tile goes back to where it was" bug.
- **Themes load completely before switching**, so there is no flicker. A failed theme leaves the current one in place.
- **Sound** uses Web Audio: decoded once per theme, it plays instantly.
- **Movement layers** are separate full-screen canvases (particles behind, celebrations in front) or CSS-animated layers. They are never the board canvas.

### game.js sections (in file order)
| Section | Main functions |
|---|---|
| page | builds all HTML (header, board, rack, scratch row, buttons, overlays, settings) |
| state | settings `S`, game `G`, trays `rack` and `scr` |
| saving | `save`, `restore` (localStorage) |
| tiles and trays | `makeTile`, `metrics`, `layout`, `arrange` (opens a gap), `intoTray`, `flyInto`, `home` |
| game | `newGame`, `refill` (Help my luck), `evaluate` (live score and validity), `scFeedback`, `placeOnBoard`, `sendBack` (word groups), `recallAll` |
| turns | `commitMove`, `finish`, `checkEnd`, `computerTurn`, `compMove`, simulation (`startSim`, `simTick`, `stopSim`), `loadDict` |
| themes | `manifest`, `setTheme` (merges Classic with the chosen theme and mode), `tinted` (colours symbols), `tileBmp` |
| sound | `audio`, `loadSounds`, `playSnd`, `startMusic`, `stopMusic` |
| movement | `particles`, `shot` (bursts and sparkles), `dropFx`, `burst`, centre-piece timer |
| moving background | `buildScene`, `sceneMotion` (video or layers; supported, unused) |
| board themes | `boardTheme`, `pStr` (picture strength), `toneBg`, `placeBg` (lines the background up behind the board), `paintedSquare` (raised squares), `shade` |
| drawing | `draw` (uses the cached base), `drawBase`, `drawTop`, `drawTile`, `drawBubble` |
| view | `clampView`, `zoomTo`, `zoomFit`, `zoomAt`, `cellAt`, `relayout` (board size from the space left) |
| frame loop | `kick`, `tick` |
| dragging | `startDrag`, `zoneOf`, `dragFrame`, `setTarget`, `edgePan`, `hoverEval`, `liftGroup`, `startWord`, `startBoardGroup`, `groupFrame`, `drop` |
| input and taps | pointer handlers, `tapTile`, `quickPlace` (double-tap), `tapTray`, `tapBoard` |
| buttons | Play, Recall, Shuffle, Pass, Swap, Paste, direction, bag view, stats, restart |
| settings | wiring of every setting, `applySettings` |
| start | `start()`, and `window.WG` (used by dev.js and by tests) |

### engine.js (window.WGE)
- `load(base, ownText, maxLen)` loads the word lists and builds the letter tree.
- `evalMove(C, board, cs)` returns `{err}` or `{words, total, bingo}`.
- `genMoves`, `aiPick(C, board, rack, level, noRare)` and `pickTile(C, bag, tiles, left, flags, luck, exclude)`.

## C3. config.js fields

`id`, `name`, `build` (shown in the Menu), `logo`, `rackSize`, `bingo`, `scratch` (true or false; false hides the scratch row and its setting), `luck` (`pairs`, `pairChance`, `vmin`, `vmax`, `vowelPct`, `tierW`, `maxHigh`), `dev` (`confirmRestart`, `noSBlank`), `tiers` (1 to 4 per letter), `board` (array of strings), `bag`, `values`.

Board legend: `T` triple word, `D` double word, `t` triple letter, `d` double letter, `*` centre star (double word), `.` plain. Row 0 is the top.

## C4. Saved data (on the phone)

| Key | Contents |
|---|---|
| `wg_<id>` (localStorage) | settings `S` and the game in progress (board, bag, racks, scratch row, placed tiles with groups, scores) |
| `wg_<id>_hist` | finished games (last 500) |
| `wg_<id>_dev` | developer overrides |
| IndexedDB `wg_<id>` | the player's own word list |

Settings keys in `S`:
- **Game:** `theme`, `mode`, `level`, `first`, `lastFirst`, `noRare`, `hBal`, `hDup`, `hHard`, `showBag`, `scratch`.
- **Movement:** `lift`, `gs` (floating tile size), `zoom`, `hap`, `dir`, `wlift`.
- **Look:** `lsz`, `psz`, `see`, `pstr` (0 = theme default), `sym`.
- **Sound and movement:** `sfx`, `music`, `motion`.

**Never tell the owner to clear site data:** it deletes the saved game and history.

## C5. Theme engine (theme.json, schema version 1)

The game always starts from Classic, then merges the chosen theme, then the theme's light or dark mode. Missing required art falls back to Classic; missing optional art is left out.

```json
{
  "schemaVersion": 1, "id": "autumn", "name": "Autumn", "fallback": "classic",
  "assets": { "tw": "tw.svg", "dw": "dw.svg", "tl": "tl.svg", "dl": "dl.svg" },
  "sounds": { "pick": "pick.mp3", "drop": "drop.mp3", "bad": "bad.mp3", "play": "play.mp3", "bingo": "bingo.mp3", "win": "win.mp3", "loop": "loop.mp3" },
  "sprites": { "particle": "particle.png", "burst": "burst.png", "pop": "pop.png", "stAnim": "st-anim.png" },
  "board": {
    "image": "board.webp", "background": "bg.webp",
    "bgSize": [688, 1536], "bgBoard": [92, 516, 504],
    "grid": 0.35, "centreInPicture": false,
    "frame": ["#C48F56", "#8C6540"], "panelAlpha": 0.86, "edge": "#26150D", "pictureStrength": 0.9
  },
  "scene": { "type": "video", "file": "loop.mp4", "poster": "poster.webp", "boardSeeThrough": 0.12 },
  "layout": { "centerScale": 1.5, "premiumIconScale": 0.8 },
  "modes": {
    "light": { "palette": { "page": "#26150D", "panel": "#F2E3C4", "text": "#261A12", "muted": "#6D6050", "plain": "#E7AB6E", "grid": "#8C705C",
                            "tw": "#D93D52", "dw": "#E673A2", "tl": "#2B65D9", "dl": "#4FA6E6", "st": "#E673A2",
                            "accent": "#F6B93F", "icon": "#261A12", "tileInk": "#292015",
                            "premiumInk": { "tw": "#FFFFFF", "dw": "#FFFFFF", "tl": "#FFFFFF", "dl": "#FFFFFF", "st": "#FFFFFF" } } },
    "dark":  { "palette": { "...": "same keys, dark panel and text" } }
  }
}
```

| Field | Meaning |
|---|---|
| `assets` | `tile`, `rack`, `tw` `dw` `tl` `dl` `st` (square symbols), optional `boardArt`, `surface`, `frame`, `wallpaper`. Paths are relative to the theme folder (`../../art/...` reaches shared art). |
| `board` | Turns on a **painted board theme**. |
| `board.image` | The board picture; it zooms with the board. |
| `board.background` | The background picture, lined up behind the board on every screen. |
| `board.bgSize` | The background's pixel size. |
| `board.bgBoard` | The board square inside the background, as [x, y, size] in pixels. |
| `board.grid` | Grid line strength. |
| `board.centreInPicture` | Whether the game skips drawing the centre square (keep it false: the game draws the star). |
| `board.frame` | The board edge gradient. |
| `board.panelAlpha` | How solid the panels are. |
| `board.edge` | The colour beyond the background. |
| `board.pictureStrength` | The default for the strength slider. |
| `scene` | A moving background: `type` is `video` (file, poster) or `layers` (each layer has `file`, `move` = still, breathe, up or down, `seconds` and `sway`). Supported, currently unused. |
| `sprites` | Animation strips; the frame count is width ÷ height. |
| `sounds` | Per-theme sounds. Missing ones come from Classic (`art/sounds`). |
| `modes.*.palette` | Every colour the game uses. `premiumInk` is the symbol colour per square type. `plain` is the board colour under the picture. |

**Painted-board drawing order:**
1. The board picture at the picture strength.
2. The faint grid.
3. Raised premium squares (soft shadow, darker side edge, glossy top) with white symbols, and the centre star square.
4. Tiles.
5. Highlights and bubbles.

The background sits behind the whole screen with a wash matching the strength. The panels use the theme's panel colour, slightly see-through.

**Adding a theme:**
1. Put the folder in `themes\`.
2. Write its `theme.json` from `pack.txt` (the developer session does this; it also measures `bgBoard` from the background picture).
3. Add a line to `themes\index.json`.
4. Commit and push.

No game code changes are needed.

## C6. Offline and installing

- **Service worker** (`masterword/sw.js`): network first, falling back to the saved copy offline. Every file fetched is cached as it is used, so the chosen theme also works offline. Video is never cached (phones fetch it in pieces).
- **Every release:**
  - Bump `build` in `config.js`; the Menu shows "Masterword build N".
  - Bump `CACHE` in `sw.js` (`masterword-vN`).
  - Add any new core file to `FILES` in `sw.js`.
- **Testing an update on the phone:** open `https://wordgames.cynmark.app/masterword/?v=N` (change N each time). GitHub Pages takes 2 to 10 minutes after a merge; the Actions tab shows a green "pages build and deployment".
- **Installing:** Chrome menu > Install app (or Add to Home screen). `manifest.json` sets the name, icons and portrait orientation.

## C7. Publishing workflow

1. The session clones the repo, creates a **branch** (for example `build-9`), commits and pushes.
2. The owner opens github.com/SCMWJTT/wordgames > Pull requests > New pull request, picks the branch and merges it into `main`. (Or uses GitHub Desktop's Branch menu.)
3. After the deploy, he tests on the phone with `?v=N`.

**Gotchas:**
- In GitHub Desktop, commit local edits before pulling, or the edits are stashed and look lost.
- Do not upload zips into the repo; extract them (or let the session do it).
- PNG files renamed `.webp.png` are still PNGs; convert them.

## C8. How testing has been done

- **Simulated phone:** headless Chrome via Python Playwright, at 360 x 740 (also 360 x 600, 412 x 915 and desktop), with touch and device scale 2. Touch events are sent through the Chrome DevTools protocol.
- **Gameplay checks:**
  - Drag to exact squares, rack reorder, rack and scratch row moves, tap to place, double-tap and paste.
  - Hold-and-lift by first and last tile, group move, edge refusal, recall, tap-to-return, reload keeps groups.
  - A full game played by touch with scores checked, simulation, developer draw test, offline reload.
  - Screenshots of every theme in light and dark.
- **Smoothness:** frame times during a drag with the processor slowed 4x. Painted boards, after caching the static layer, are as smooth as Classic: about 3 frames over 33 ms per drag.
- **Not tested by the session:** real finger feel, real phone graphics speed, the installed app, and sound on real phones. **Always confirmed by the owner.**
- **Known test artefact:** a scripted drag onto the bottom-left square sometimes misses, because the script's finger lands in the rack zone. Real fingers have not reported this; watch for it.

The test scripts are not in the repo (they were scratch files). Recreate them with Playwright when needed.

---

# Part D: Themes and art

## D1. Where the themes stand (build 8)

**Themes in the game:** Classic (light and dark), Autumn, Carnival, Christmas, Ocean and Space. Each works in light and dark mode: the board and background stay the same, and only the panels and text change.

| Theme | Assessment |
|---|---|
| **Autumn** | **The benchmark.** It works because of its symmetry, natural colours, pale calm middle, a centre maple leaf with an open heart, and decoration only in the corners. |
| Carnival | Good feathers. The mask is now free-standing. **Redesign to the Autumn standard.** |
| Christmas | Wreath centre (good idea). **Redesign.** |
| Ocean | Shell centre. The board surface is aqua and close to the light-blue squares. **Redesign** with a paler, greyer surface. |
| Space | Planet centre. The lavender surface is near the light-blue squares. **Redesign.** |

**Current state of the art files:**
- Board pictures are 1024 x 1024 and backgrounds 688 x 1536, from an AI image tool.
- Each background's board area was measured by eye and code and stored in its `theme.json` (`bgBoard`), because the generator did not follow the template positions.
- Several pictures still carry the generator's small sparkle mark in a corner; new exports must not.

**What is generic today:**
- **Premium square symbols:** every theme uses the standard set. Each theme needs its own four symbols (the spec covers this).
- **Tiles and rack:** wooden for every theme.
- **Title bar, buttons and scratch row:** only tinted by the theme's panel colour.

**Removed in build 8:**
- The prototype packs with crude symbols and placeholder sounds.
- The colour-only test themes.
- The moving-background tests (Dusk video, Falling leaves layers).
- The first Carnival test.

The engine still supports all of them.

**History of what was tried and decided:**
1. **Colour-only themes:** rejected as too minor.
2. **Packs of symbols, wallpaper, frame and particles:** rejected as cheap-looking. The heavy frame was also disliked, and the themed rack replaced the wooden one, which looked broken.
3. **Moving backgrounds behind a see-through board:** built and smooth, but not chosen for now.
4. **Painted board picture plus matching background (option 2): chosen.** Squares stay separate (drawn by the game) so one picture serves all three board sizes, stays sharp when zoomed, and always lines up. A full-board picture with squares painted in was rejected, because it cannot line up across board sizes and phones, or survive zoom.
5. **Premium squares raised with a shadow**, so they stand off the picture.
6. **A centre star square** always drawn by the game, because the first word goes there.

## D2. Spec summary (full detail in docs/THEME-ART-SPEC.md)

- **Board picture:** 1280 x 1280 (1024 acceptable, never over 1536), WebP, under 350 KB. No squares, grid or text.
  - **Inner 70% pale and calm**; decoration symmetrical, strongest in the corners.
  - **Centre object inside the 3 x 3 block of squares around the star** (about 20% of the width).
  - It is free-standing, with **no circle behind it**, and has an **open, light centre** where the game draws the star.
  - Important detail stays off the four diagonal corners of that block, which light-blue squares cover on the 15 and 17 boards.
- **Off-limit colours in the inner board:** saturated reds, pinks, mid or dark blues, and light blues matching the DL squares. Use light, low-saturation tones. Greyscale test: the inner board must read as an even light grey.
- **Background:** 1080 x 2400 (720 x 1600 acceptable), WebP, under 250 KB.
  - Board area 900 x 900 at x 90, y 200.
  - Quiet zones: the top band (0 to 170) and the lower part (1150 down).
  - The theme's own colour around the board (no murky ring), and edges fading to the edge colour.
- **Premium symbols:** four solid white SVG silhouettes per theme (TW strongest, DW medium, TL sharp, DL small or round), readable at 20 px. The centre keeps the standard star.
- **pack.txt:** edge colour, frame colours, panel and text colours for light and dark, grid colour, and the four square colours (families fixed: red, pink, dark blue, light blue).
- **icon.webp:** 256 x 256, for the theme list (the theme list does not show icons yet; to do).
- **Sounds:** pick, drop, bad, play, bingo, win (plus optional computer and lose). MP3 mono 96 kbps, trimmed, even loudness, set under 150 KB.
- **Music:** a 60 to 120 s seamless loop, MP3 stereo 128 kbps, under 1.5 MB, about -20 LUFS, calm, no vocals. Rights must be clear.
- **Animation (later):** sprite strips (particle 64 px, 4 to 8 frames; burst 256 px, 8 to 12 frames; pop 128 px, 6 frames) with frames that actually differ. Moving backgrounds are possible later.
- **Folder:** `themes\<name>\` with exact lowercase file names, real WebP files, no sub-folders, no zips in the repo.
- **The ten themes:**
  - Keep and redo: Autumn (keep), Carnival, Christmas, Ocean, Space.
  - New: Tropical, Football, Classic Luxe (the one dark board), Vintage Travel (compass rose centre), Zen Garden (ripple ring centre).
- **Templates:** `docs/templates/board-template.png` (1280, shows squares, the 3 x 3 centre block and the clear centre) and `background-template.png` (1080 x 2400, board area and quiet zones).

## D3. Theme work still to do

1. **Redesign** Carnival, Christmas, Ocean and Space to the Autumn standard, then make the five new themes, reaching 10.
2. **Square symbols** for every theme. Show theme icons in the theme list.
3. **Elements beyond the board** (design work not started):
   - The title bar (ornament or texture), buttons (shape, colour), scratch row and information line styling.
   - How the panels sit on each background without looking harsh. The quiet zones and tinted panels help, but no theme has been designed for it yet.
4. **Tile and rack options** as a separate player choice (wood, ivory, marble, slate, bamboo), using `tile.svg` and `rack.svg`.
5. **Sound and music per theme**, replacing the code-made placeholders.
6. **An animation layer:** decide whether themes get subtle particles, a centre-piece animation, or a moving background. The engine is ready for all three.
7. **Logos and branding:**
   - A proper series brand (the Word games logo is a placeholder of four coloured tiles).
   - Polished game logos (current: M blocks in red and honey, B in blue).
   - Store graphics.

---

# Part E: Status, to-do and roadmap

## E1. Minor cleanup (next session)

- Remove now-unused code paths, or keep them deliberately documented: moving-background test support (`scene`), see-through board setting, and old theme fields (`surface`, `boardArt`, `wallpaper`, frame image).
- The Play button looks brownish on painted themes when disabled; give it a clearer disabled look.
- At "Biggest" letter size, two-digit point values (Q10, Z10) crowd the letter; nudge them.
- The theme list: show `icon.webp` previews and maybe a short description.
- `masterword/sw.js`: tidy the `FILES` list (remove entries for removed art).
- Check the chooser page links and add the theme credit or version line.
- Confirm the bottom-row drag on a real phone (see C8).
- **Write the in-game help** (see E3).

## E2. Next major steps (in order)

1. **MiniWord on the shared core:**
   - A new `miniword\` folder with its `config.js`: board, bag, 6-tile rack, bingo 40, its luck settings, and `scratch` true or false (the owner to decide).
   - Logo `logo-miniword.svg`, its icons, its own `sw.js` cache.
   - Test, then point the old miniword.checkmysite.online at the new address (or leave it with a "moved" notice).
2. **Bigword on the shared core** the same way:
   - 17 x 17, 8-tile rack, bingo 100, 4 blanks.
   - Its legacy magnifier zoom is **not** carried over: the new zoom replaces it.
   - Check painted themes on 17 x 17: smaller squares (about 20 px on a phone), so symbol legibility and the centre block matter more.
3. **In-game help and onboarding** (E3).
4. **Ten themes** with symbols, sounds and music (Part D).
5. **"Score challenge" mode** for the owner's variant (B4).
6. **Release preparation:**
   - Remove the developer page, but keep the luck features as normal settings: vowel balance, duplicates, awkward tiles, and maybe the blank-and-no-S opening as part of Score challenge.
   - Privacy policy page.
   - Final branding.
7. **Store releases** (E4).
8. **More word games** on the same core and art (E6).

## E3. In-game help (to write)

A "How to play" screen from the Menu, plus a short first-run tour. It should cover:
- **Placing tiles:** drag, tap to place, double-tap.
- **The live score bubble and Play.**
- **The rack and scratch row:** moving tiles between them, Paste, Clear, the direction toggle.
- **Hold and lift:** hold a scratch-row tile to lift the word, where your finger holds it, threading through board tiles, groups staying together, Recall.
- **Zoom:** pinch, double-tap, the zoom-out button, auto-zoom.
- **Bag view, Swap, Pass, blanks.**
- **Help my luck**, and what each option does.
- **Themes, light and dark, picture strength, letter size, sound and music.**
- **Scoring rules and the bingo bonus.**

Keep it visual (small animated demos or pictures) and short.

## E4. Platforms and stores

Check current store rules when starting; these change.

- **Google Play (Android):**
  - Wrap the web app as a **Trusted Web Activity**, the simplest route, using PWABuilder (pwabuilder.com) or Bubblewrap.
  - Needs `https://wordgames.cynmark.app/.well-known/assetlinks.json`. The `.nojekyll` file is already there so GitHub serves the dot-folder.
  - The package name is permanent. Suggested: `app.cynmark.masterword`, or one app with all games, `app.cynmark.wordgames`.
  - Decide **one app per game or one app containing all games**.
  - Back up the signing key, and keep it out of the repo.
  - Google Play developer account: US$25 one-time; Trinidad and Tobago is supported.
  - New personal accounts must run a closed test with at least 12 testers for 14 days before production.
  - Needs a privacy policy URL, the data-safety form (the app collects nothing, which is the simplest position) and store graphics: icon 512, feature graphic 1024 x 500, phone screenshots.
- **Microsoft Store (Windows):** PWABuilder packages the same web app as an MSIX for the Microsoft Store. It needs a Microsoft developer account; check current fees.
- **Chrome:** the Chrome Web Store no longer lists web apps like this. On Chrome (Windows, ChromeOS, Android) players install the game straight from the site (Install app). An extension would be a different product.
- **iOS:** later. A web app can be added to the home screen from Safari; the App Store would need a wrapper (for example Capacitor) and an Apple developer account.
- **Before any store release:**
  - A privacy policy page.
  - Remove the developer page.
  - Final names and icons.
  - No "Scrabble" anywhere.
  - Test on several real phones.

## E5. Marketing ideas (to plan)

- **Positioning:**
  - A calm, beautiful word game with board sizes for every mood (Mini, Master, Big), playable offline with no ads.
  - Players choose their luck (Help my luck) and chase high scores.
  - **Never use the trademarked name**; say "word game" or "crossword board game".
- **Channels:**
  - Facebook and Instagram ads (targeting word-game and crossword fans).
  - X ads.
  - Word-game communities (Facebook groups, Reddit word-game communities, following each forum's rules on promotion).
  - Short gameplay videos showing big bingo turns (the Score challenge is a good hook: "Can you score 100+ in one turn?").
  - Local Trinidad and Tobago audiences for the Carnival theme.
- **Assets needed:**
  - Store screenshots per theme.
  - A 15 to 30 second video.
  - A simple landing page (the chooser page can grow into it).
- **Free first.** Possible later income: a paid theme pack, or a one-time "supporter" unlock. Decide later.

## E6. Other word games (future)

The core is designed to be reused. `engine.js` gives the dictionary, scoring, move generation and computer player; `game.js` gives the board, tiles, dragging, zoom, themes, sound and settings. New games are new folders with their own `config.js`, plus any new rules.

Ideas raised: games on the same assets with other boards or modes. Score challenge is the first. A daily puzzle, a word-finder companion (WordSolve exists separately) and other variants are possible.

---

# Part F: Reference

## F1. Board layouts

### Masterword (15 x 15, standard)
```
T..d...T...d..T
.D...t...t...D.
..D...d.d...D..
d..D...d...D..d
....D.....D....
.t...t...t...t.
..d...d.d...d..
T..d...*...d..T
..d...d.d...d..
.t...t...t...t.
....D.....D....
d..D...d...D..d
..D...d.d...D..
.D...t...t...D.
T..d...T...d..T
```

### MiniWord (13 x 13)
```
T..t..T..t..T
.D.........D.
..D..d.d..D..
t..D..d..D..t
....t...t....
..d.......d..
T..d..*..d..T
..d.......d..
....t...t....
t..D..d..D..t
..D..d.d..D..
.D.........D.
T..t..T..t..T
```
8 TW, 13 DW (including the star), 12 TL, 12 DL. A 7-letter word (6 tiles plus 1 on the board) can cover two TWs on an edge row for x9. The TL in that lane is the scoring risk to watch. There are no premium squares diagonally next to the centre.

### Bigword (17 x 17)
```
T...t...T...t...T
.D...d.....d...D.
..D...t...t...D..
...D...d.d...D...
t...D...d...D...t
.d...D.....D...d.
..t...t...t...t..
...d...d.d...d...
T...d...*...d...T
...d...d.d...d...
..t...t...t...t..
.d...D.....D...d.
t...D...d...D...t
...D...d.d...D...
..D...t...t...D..
.D...d.....d...D.
T...t...T...t...T
```
DL squares sit diagonally next to the centre (as on the 15 board).

## F2. Bags and luck settings

| | Masterword | MiniWord | Bigword |
|---|---|---|---|
| Bag | A9 B2 C2 D4 E12 F2 G3 H2 I9 J1 K1 L4 M2 N6 O8 P2 Q1 R6 S4 T6 U4 V2 W2 X1 Y2 Z1 ?2 (100) | A7 B1 C2 D4 E9 F1 G2 H2 I5 J1 K1 L3 M2 N5 O5 P2 Q1 R5 S4 T5 U2 V1 W1 X1 Y1 Z1 ?2 (76) | A12 B2 C3 D7 E16 F2 G3 H3 I9 J1 K1 L5 M3 N9 O8 P3 Q1 R9 S9 T9 U3 V2 W2 X1 Y2 Z1 ?4 (130) |
| Luck | pairs 0, pairChance 10, vmin 2, vmax 4, vowelPct 42, maxHigh 7 | pairs 0, pairChance 10, vmin 2, vmax 3, vowelPct 42, maxHigh 3 | pairs 0, pairChance 10, vmin 3, vmax 4, vowelPct 44, maxHigh 8 |

**Letter values (all games):** A1 B3 C3 D2 E1 F4 G2 H4 I1 J8 K5 L1 M3 N1 O1 P3 Q10 R1 S1 T1 U1 V4 W4 X8 Y4 Z10. A blank scores 0. Note: D is 2 and G is 2, as in the standard values.

**Tile tiers (Help my luck):**
- Tier 1: R S T N E A
- Tier 2: D G I L O U C M H
- Tier 3: B F P W Y K V
- Tier 4: J X Q Z

## F3. Build history (Masterword on the shared core)

| Build | What changed |
|---|---|
| Test 1 | Movement test page: exact drops, rack and scratch row moves, tap to place, zoom, bubbles on top. Approved as the basis. |
| 1 | Masterword on the shared core with the first art pack (Classic, Christmas), full game, offline. |
| 2 | Hold-and-lift of any sequence with threading, direction toggle, double-tap, Paste, letter size, developer page and simulator back, test colour themes. |
| 3 | Seven prototype theme packs, sound effects, particles and celebrations, word groups staying together, word height setting, solid Classic DW star, shared square-symbol sets, bigger letters. |
| 4 | Moving backgrounds test (video and layers), see-through board, code-made sounds and music loop, wooden tile and rack kept in all themes. |
| 5 | Painted board themes engine (board picture plus aligned background), soft themed panels, cached board layer (smoother drags). |
| 6 | Real Carnival painted board, Theme picture strength setting. |
| 7 | Raised premium squares with shadow, centre star square on painted boards, ten-theme brief and templates. |
| **8** | **Five painted themes (Autumn, Carnival, Christmas, Ocean, Space) plus Classic replace everything else. Current.** |

## F4. Legacy games (for reference only)

- **MiniWord build 2** and **Bigword build 10:** each a single large `index.html` with `config.js`, `dev.js` and `sw.js`, on checkmysite.online subdomains.
- **Their known problems, which led to the rebuild:**
  - Jerky dragging.
  - Drops landing on the wrong square (the drop point was the floating tile, and it snapped to "allowed" squares).
  - A tile dragged back from the scratch row returned to its old slot (it never really left the rack).
  - Score badges clipped at the board edge.
  - Heavier on Android than on Windows.
- **Bigword** had a magnifier bubble and hover zoom; **MiniWord** had auto-zoom.
- **The old skins system** (`skins\`) is replaced by themes.
- They stay online until MiniWord and Bigword are rebuilt on the shared core.

## F5. Open decisions for the owner

1. Does MiniWord keep the scratch row?
2. One store app containing all games, or one app per game?
3. The series name and brand ("Word games" is a placeholder).
4. Which animation, if any, themes get (particles, centre animation, moving background).
5. Should tile and rack styles be a player choice?
6. Should Score challenge be a public mode?
7. Free only, or a paid theme pack later?
