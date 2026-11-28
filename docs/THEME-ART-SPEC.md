# Word games: theme and asset creation spec (version 5)

For the artist and sound designer. One theme pack works in all three games: **MiniWord (13 x 13)**, **Masterword (15 x 15)** and **Bigword (17 x 17)**, and in future word games built on the same parts.
This file replaces every earlier art brief (ART-SPEC v1, THEME-ART-SPEC v2, BOARD-THEME-SPEC v3 and v4).

**The benchmark is the current Autumn theme.** It works because it is symmetrical, uses natural colours, has a pale calm middle, a clear centre object with an open heart, and rich decoration only in the corners and outer band.

Templates (in the repo, `docs\templates\`):
- `board-template.png` shows where every square falls on the 15 x 15 board, the centre object limit (pink circle) and the clear centre (green square).
- `background-template.png` shows the board area and the quiet zones.

Paint over a copy of each template, then remove the template layer before exporting.

---

## 1. What a theme is made of

| Part | Who makes it | Required? |
|---|---|---|
| Board picture | artist | yes |
| Background picture | artist | yes |
| Colour sheet (`pack.txt`) | artist | yes |
| Premium square symbols (4 SVGs) | artist | yes, for new themes |
| Theme icon for the theme list | artist | yes, for new themes |
| Sound effects (6 short MP3s) | sound designer | optional (the standard set is used otherwise) |
| Music loop (1 MP3) | sound designer | optional |
| Animation strips (particle, burst, sparkle) | artist | optional, later |

**What the game draws itself, so nobody paints it:**
- The grid lines (faint).
- The premium squares: raised, with a soft shadow, painted in the theme's four colours, with the theme's white symbol on top.
- The centre square with its star.
- The wooden letter tiles and wooden rack, the same in every theme for now.
- The title bar, information line, scratch row and buttons, as soft panels tinted with the theme's panel colour.
- Letters, numbers and scores.

---

## 2. Folder organisation

One folder per theme inside the repo's `themes\` folder. The folder name is lowercase, one word, no spaces (`autumn`, `carnival`, `vintage`).

```
themes\
  index.json              the list of themes in the game (the developer updates it)
  autumn\
    board.webp            board picture
    bg.webp               background picture
    pack.txt              colour sheet
    tw.svg dw.svg tl.svg dl.svg   premium square symbols
    icon.webp             small picture for the theme list
    pick.mp3 drop.mp3 bad.mp3 play.mp3 bingo.mp3 win.mp3   sound effects (optional)
    loop.mp3              music loop (optional)
    particle.png burst.png pop.png   animation strips (optional, later)
    theme.json            settings file, written by the developer from pack.txt
```

**File rules**
- Exact file names as above, lowercase. Do not name a PNG `.webp.png`: export real WebP files.
- No sub-folders inside a theme folder.
- Send the folder zipped (`autumn.zip`) or put it straight into `themes\` in the repo.

---

## 3. Board picture: `board.webp`

| Item | Rule |
|---|---|
| Size | **1280 x 1280 px**, exactly square (1024 x 1024 is acceptable; never larger than 1536). |
| Format | WebP, quality about 80, **under 350 KB**. |
| Inner board (middle 70%) | **Pale, light and calm.** Cream, parchment, sand, pale grass, pale water, pale sky. Very faint motifs at most. This is where tiles and squares sit. |
| Outer band and corners | The theme decoration (leaves, feathers, branches, coral, stars), rich and colourful, framing the board. Strongest in the four corners, thinner along the middle of each edge. |
| Symmetry | Mirror the decoration left-to-right and ideally top-to-bottom (as in Autumn). Symmetry makes the board feel calm and deliberate. |
| Edges | Paint edge to edge. The game adds a thin frame. |
| Not allowed | Squares, grid lines, letters, numbers, text, logos, watermarks or generator marks (the small sparkle in the corner of AI images). |

### 3.1 The centre area (the most important part)

The centre is what identifies the theme. Picture **the 3 x 3 block of squares around the centre star** (9 squares) on the 15 x 15 board. That block is about **20% of the board's width** (about 256 px on a 1280 picture), shown as the pink circle on the template.

| Rule | Detail |
|---|---|
| A free-standing object | It must look like an object sitting on the board: a wreath, a leaf, a shell, a compass rose, a crown, a mask. **No circle, disc or badge behind it.** Its outline is the object itself, blending into the board surface. |
| Size | Inside the 3 x 3 block (20% of the width). Slightly larger (up to 25%) is acceptable if the extra is only soft leaves or rays. |
| Open, clear centre | The very centre (one square, about 8% of the width, about 100 px) must stay **light and plain**. The game draws the pink centre square with a white star there, and the first word goes across it. Shapes with an open heart work best: a wreath, a ring of leaves, a compass rose, a sunburst, a flower with a pale centre, a crown arching around the star. |
| Diagonal corners | On the 15 and 17 boards, four light-blue squares sit on the corners of the 3 x 3 block. Keep the object's important detail (eyes, faces, gems) **off those four corners**; they will be covered. |
| Symmetry | Symmetrical objects look best. If the object is not symmetrical (stacked stones, a ball), place it so its weight sits around the centre square rather than on it. |
| Glow | A soft glow or faint rays radiating outwards from the object are welcome, as in the collection mock-ups. Keep them faint. |

### 3.2 Colours that must not be used in the inner board

The premium squares are **red** (triple word), **pink** (double word and centre), **dark blue** (triple letter) and **light blue** (double letter). The board around them must never compete with them.

| Off limits in the inner board (middle 70%) | Why |
|---|---|
| Saturated reds and red-oranges (hue about 345° to 15°, saturation over 40%) | Looks like triple word squares. |
| Pinks and magentas (hue about 315° to 345°, saturation over 30%) | Looks like double word squares. |
| Mid and dark blues (hue about 205° to 235°, saturation over 40%) | Looks like triple letter squares. |
| Light sky blues and aquas of the same lightness as the light-blue squares | Hides the double letter squares. |
| Dark or very busy areas | Hides the squares and makes letters hard to read. |

**Allowed in the inner board:** light, low-saturation tones (lightness above about 80%, saturation below about 30%): cream, beige, sand, pale gold, pale sage green, pale grey, pale lavender.
**In the outer band and corners**, any colour is allowed as small accents. Large blocks of red, pink or blue still sit badly next to the corner and edge squares.

**Water and sky themes:** if the board surface must be blue or aqua (Ocean, Space), keep it very pale and greyish, and choose shades for the light-blue squares in `pack.txt` that clearly stand apart (deeper and more saturated than the surface).

**The greyscale test:** turn the board picture to black-and-white and shrink it to 360 x 360. The inner board must read as a light, even grey, with no dark patches.

---

## 4. Background picture: `bg.webp`

| Item | Rule |
|---|---|
| Size | **1080 x 2400 px**, portrait (720 x 1600 is acceptable at the same proportions). Never larger. |
| Format | WebP, quality 75 to 80, **under 250 KB**. |
| Board area | **900 x 900 px at x = 90, y = 200**. Scale these numbers for a smaller picture: at 720 x 1600 it is 600 x 600 at x = 60, y = 133. The game lines this square up exactly behind the board. Paint it as a plain continuation: the board picture covers it. |
| Around the board | Continue the board's theme outwards, a little darker or softer, so the board stands out. **Use the theme's own colour (deep plum, pine green, navy, burnt orange), never a murky grey or brown ring.** |
| Top band (y 0 to 170) | **Quiet zone** behind the title bar: smooth colour, no detail. |
| Lower part (y 1150 to 2400) | **Quiet zone** behind the information line, rack, scratch row and buttons: a smooth, low-contrast gradient. |
| Left and right edges | Phones crop the sides differently. Keep anything important away from the outer 100 px, and fade the edges to one plain colour (the "edge colour" in `pack.txt`). On wide screens the game fills beyond the picture with that colour. |
| Not allowed | Text, logos, faces looking at the viewer, watermarks. |

---

## 5. Premium square symbols: `tw.svg`, `dw.svg`, `tl.svg`, `dl.svg`

Today every theme uses the same standard symbols (sunburst, star, diamond, dot). **Each new theme needs its own four symbols**, so the squares belong to the theme.

| Item | Rule |
|---|---|
| Canvas | 128 x 128, SVG. |
| Drawing | **One solid white silhouette** on a transparent background. No gradients, no outlines-only shapes, no thin lines, no text. The game paints the square in the theme colour and puts the white symbol on it. |
| Fill | The shape fills about 60 to 70% of the canvas, centred. |
| Legibility | It shows about **16 to 20 px wide** on a phone (Bigword's squares are the smallest). Bold, simple, instantly recognisable shapes. Test by viewing at 20 x 20 px. |
| Hierarchy | Triple word = the strongest, biggest motif. Double word = a medium motif. Triple letter = a sharp or angular motif. Double letter = a small or round motif. |
| Centre | The centre square keeps the standard star, so the first-word spot always looks the same. |
| File size | Under 20 KB each; no embedded images. |

---

## 6. Colour sheet: `pack.txt`

```
name: Autumn
edge colour: #26150D
frame colours: #C48F56 #8C6540
panel light: #F2E3C4
panel dark: #261A12
text light: #261A12
text dark: #F2E3C4
grid: #8C705C
squares: TW #D93D52, DW #E673A2, TL #2B65D9, DL #4FA6E6
```

| Line | Meaning |
|---|---|
| edge colour | The plain colour the background fades to at its sides. Also used behind the game on wide screens. |
| frame colours | The thin frame around the board: a light and a dark tone of one colour (gold, bronze, silver). |
| panel light / panel dark | Panel colour in light and dark mode. A tinted tone from the painting, **not pure white or pure black**. |
| text light / text dark | Text on those panels. Must be easy to read (strong contrast). |
| grid | Grid line colour, a mid-tone from the board surface. The game shows it faintly. |
| squares | The four premium square colours. Keep the families: TW red, DW pink, TL dark blue, DL light blue. Adjust the shade so each stands clearly apart from the board surface. |

---

## 7. Theme icon: `icon.webp`

256 x 256, WebP, under 40 KB. A small version of the centre object on the board colour, for the theme list in Settings. No text.

---

## 8. Sound effects

| File | Moment | Length | Character |
|---|---|---|---|
| `pick.mp3` | picking up a tile | under 0.15 s | soft click or tap |
| `drop.mp3` | a tile landing on the board | under 0.3 s | wooden "tock", soft knock, small chime |
| `bad.mp3` | a word that is not valid | under 0.4 s | low, soft, friendly; never harsh |
| `play.mp3` | a word accepted | under 1 s | two rising notes, a pleasant confirmation |
| `bingo.mp3` | all tiles used | 1 to 2 s | short jingle or fanfare, the best sound in the pack |
| `win.mp3` | winning the game | 2 to 3 s | celebratory, warm |
| `computer.mp3` (optional) | the computer plays | under 0.5 s | neutral blip |
| `lose.mp3` (optional) | losing | 1 to 2 s | gentle, not sad |

**Technical:**
- MP3, 44.1 kHz, mono, 96 kbps.
- Silence trimmed from the start, so taps feel instant.
- No clipping, peaks no higher than -3 dBFS.
- Similar loudness across the set; nothing louder than `bingo.mp3`.
- The whole set under 150 KB.

Sounds should match the theme (wooden knocks for Autumn, steelpan notes for Carnival, sleigh bells for Christmas, water drops for Ocean, soft synth for Space) but stay calm. Players hear `pick` and `drop` hundreds of times per game.

---

## 9. Music loop: `loop.mp3`

| Item | Rule |
|---|---|
| Length | 60 to 120 seconds. |
| Loop | **Must loop without a seam or click**: the end flows into the start. |
| Format | MP3, 44.1 kHz, stereo, 128 kbps, **under 1.5 MB**. |
| Loudness | Quiet and even, about -20 LUFS. It sits behind play; the game plays it at low volume. |
| Character | Calm and unobtrusive: no vocals, no strong beat, no sudden changes. Ambient, acoustic or gentle instrumental in the theme's mood (soft steelpan for Carnival, music box for Christmas, waves and pads for Ocean, warm guitar for Autumn). |
| Rights | Original work, or music the owner has full rights to use in a commercial app. Note the composer in `pack.txt` ("music: original" or the name and licence). |

The player can turn music off and sound effects off separately (both are in Settings).

---

## 10. Animation (later; the game already supports it)

Keep any movement subtle and calming. Every animation is a **sprite strip**: frames side by side in one PNG, left to right, each frame square and the same size, transparent background.

| File | Frame size | Frames | Use |
|---|---|---|---|
| `particle.png` | 64 x 64 | 4 to 8 | One small floating thing (leaf, snowflake, bubble, star). The game drifts 10 to 20 of them slowly around the edges of the screen. |
| `burst.png` | 256 x 256 | 8 to 12 | A short celebration on a bingo and a win. Starts small, ends faded to nothing. |
| `pop.png` | 128 x 128 | 6 | A tiny sparkle where a tile lands. Ends faded to nothing. |

The frames must actually differ: a leaf should turn and a sparkle should grow and fade. Under 150 KB each.

**A moving background is also possible** (tested and working): a looping 720 x 1280 video (H.264 MP4, 10 to 20 s, under 3 MB, the last frame matching the first), or 2 to 3 transparent picture layers that slide slowly. This is a future option, to be decided after the painted themes are finished.

---

## 11. The other screen elements (not yet themed)

Today, besides the board and background, a theme only changes the panel colours, the text colours and the board frame. These parts are **not yet themed** and are future design work:
- Title bar (a theme ornament or texture).
- Buttons (shape, colour, icon style).
- Tiles and rack: possible options are wood (current), ivory, marble, slate, bamboo. They would be offered as a separate player choice, not tied to the theme, and need `tile.svg` (100 x 100, blank tile face, no letter) and `rack.svg` (900 x 150, stretchable in the middle, ends inside the outer 45 units).
- Information line and scratch row styling.

The rule for all of them: they sit on the background's quiet zones and must stay calm and readable.

---

## 12. The ten themes

Status: **Autumn is the benchmark** (keep). Carnival, Christmas, Ocean and Space exist but should be **redesigned** to Autumn's standard. Five are new.

| # | Theme | Board surface | Corner decoration | Centre object (open centre) | Symbols TW / DW / TL / DL | Background | Sounds and music |
|---|---|---|---|---|---|---|---|
| 1 | Autumn (keep) | warm parchment | maple and oak leaves, acorns | maple leaf with a pale heart | maple leaf / acorn / pumpkin / mushroom | burnt orange to brown | wood knocks, warm guitar |
| 2 | Carnival (redo) | cream, faint confetti | peacock feathers, gold swirls | feathered mask without a circle, or a ring of feathers | headdress / mask / steelpan / feather | deep plum | steelpan, soft soca |
| 3 | Christmas (redo) | cream paper, faint snowflakes | pine, berries, baubles | wreath with a red bow | snowflake / bow / bell / holly | pine green, warm lights | sleigh bells, music box |
| 4 | Ocean (redo) | very pale greyish aqua, soft ripples | coral, seaweed, shells | scallop shell or a ring of starfish | coral / scallop / seahorse / starfish | deep teal | water drops, waves |
| 5 | Space (redo) | very pale lavender-grey, faint stars | nebula, small planets | ringed planet circling the centre, or a starburst ring | rocket / planet / shooting star / moon | deep navy and violet | soft synth, shimmer |
| 6 | Tropical (new) | pale leafy cream | monstera, palms, hibiscus | hibiscus with a pale heart, or a flower ring | hibiscus / palm / toucan / leaf | jungle green | steel drum, birds |
| 7 | Football (new) | pale sunlit grass stripes | stadium glow, net hints | laurel wreath with a ball below the centre | trophy / ball / boot / whistle | evening stadium green | whistle, kick, cheer |
| 8 | Classic Luxe (new) | fine-grained charcoal or deep walnut (the one dark board) | thin gold filigree | gold crown arching around the centre | crown / fleur-de-lis / diamond / pearl | near black, gold glow | soft piano, crystal chime |
| 9 | Vintage Travel (new) | old map parchment, faint routes | compass corner, stamps, tickets | compass rose with the star at its hub | compass / plane / anchor / globe | sepia and tan | paper rustle, ship's bell |
| 10 | Zen Garden (new) | pale raked sand in rings around the centre | bamboo, smooth stones | ring of ripples, stones just above the centre | lotus / bamboo / stone stack / ripple | sage and stone grey | wooden block, singing bowl |

**Classic Luxe (dark board):** the inner-board rules flip. The surface is dark and even, so the squares must be bright and the frame gold. The wooden tiles stand out well on dark.

---

## 13. Checklist before delivery

1. Board picture 1280 x 1280 (or 1024), WebP, under 350 KB.
2. Inner board pale and calm; passes the greyscale test; no off-limit colours (section 3.2).
3. Centre object inside the 3 x 3 block, no circle behind it, open light centre, detail off the four diagonal corners.
4. Decoration symmetrical, strongest in the corners.
5. Background 1080 x 2400 (or 720 x 1600), WebP, under 250 KB, board area exactly where specified, quiet zones quiet, theme colour around the board (no grey ring), edges fading to the edge colour.
6. Four symbol SVGs: solid white, bold, readable at 20 px.
7. `pack.txt` complete, with readable panel and text colours.
8. `icon.webp`.
9. No text, logos, watermarks or generator marks anywhere.
10. Sounds and music, if supplied: trimmed, even loudness, seamless loop, sizes met.

**Order of work:** redesign Carnival first to the Autumn standard, check it in the game, then do the others.
