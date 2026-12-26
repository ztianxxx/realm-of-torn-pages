# 残页之境 · Realm of Torn Pages

An open-world browser adventure inside a living ancient book. The wind has torn a poem
into scattered golden characters; you are the gilt-brush spirit who must gather them,
knock on the Character Gate, sail an ink-boat to the Ink Waterfall, and climb the Book
Pagoda to make the poem whole again.

A single self-contained `game/index.html` (inline CSS/JS, canvas 2D, no external assets,
no network — fully offline). Keyboard + mouse, desktop.

## How to play

Follow the five-chapter main quest （主线）:

1. **谒见守页人** — Meet Keeper Wen in the paper village.
2. **寻回散字** — Gather 3 lost glowing characters （山 / 水 / 月） scattered outside the village.
3. **叩响字门** — Bring them to the Character Gate, whose pillars are stacked calligraphy.
4. **墨瀑听泉** — Sail the ink-boat (or ride the paper crane) south to the Ink Waterfall
   pouring off the torn-page cliff into the ink sea.
5. **登临书塔** — Travel north-east to the Book Pagoda — a tower of stacked giant books
   among snow peaks — and restore the poem. Win screen shows the completed poem,
   characters found and your time.

The gold dotted route in the world, the compass diamond and the minimap route line always
point to your current objective. There are 14 glowing characters to collect in total.

## Controls

| Input | Action |
|---|---|
| WASD / Arrow keys | Move |
| Shift | Sprint (uses 气 stamina) |
| E | Talk / board the ink-boat / ride the paper crane / step ashore / land |
| Mouse click | Walk to a point; click the minimap to set a waypoint |
| Mouse wheel | Zoom |
| M | Full map （残页舆图） with landmarks and route |
| P / Esc | Pause |
| H | Help |
| N | Sound on/off (WebAudio synth: ambient pad, chimes, quest fanfares) |
| Enter / Space | Start from the title screen |

## The world

One large scrolling page-island (4400×3300) floating on a dark ink sea, painted as
watercolour washes on xuan paper with manuscript grid lines, red margin rules, paper
fibres, vermilion seal stamps and a bright torn-paper rim:

- **Biomes** — celadon pine forest （林）, flowering meadow （原）, farm fields by the village,
  an ink lake and ink river, ochre desert with broken steles （漠）, and white snow peaks （雪）.
- **Landmarks** — 字门 Character Gate (stacked-character pillars, a great glowing 字）,
  墨瀑 Ink Waterfall on the torn-page cliff, 书塔 Book Pagoda (stacked books, glowing 书）,
  残崖 Torn-Page Cliff with strata script and a red seal, a character-flag bridge over the
  ink lake, a dock （渡口）, and a lantern-lit paper village with market stalls.
- **Traversal** — cross the world on foot, by **ink-boat** on lake/river/sea (sail under the
  bridge, down the river to the waterfall), or by **paper crane** in the air. Both vehicles
  are much faster than walking; E boards/leaves them.
- **Life** — 9 named NPCs （守页人， fisher, gate warden, monk, poet…) who wander and talk,
  sheep, deer, foxes and cranes, drifting ink mist, birds, butterflies/petals.
- **Day cycle** — dawn, day, golden hour and night with stars, moon, aurora ribbons,
  glowing lanterns/windows and fireflies; shadows and warm gold light throughout.
- **HUD** — hearts + stamina, quest tracker with distance, compass with objective diamond,
  clock with sun/moon arc and daypart, character counter, vehicle indicator, minimap
  （残页舆图） with gold route line, landmark markers and collectible dots, context prompts,
  toasts and dialogue boxes. Title screen, pause, help, full map and win screens included.
- **Sound** — fully synthesized WebAudio (ambient pad, birdsong, collect chimes, quest
  fanfares, splashes); toggle with N. Starts on first interaction.

## Screenshot mode

`game/index.html?shot=1..4` jumps to staged scenes (deterministic seed):

1. `?shot=1` — Title / hero vista: golden hour at the torn-page cliff and Ink Waterfall,
   brush spirit + paper crane + ink-boat, glowing characters, minimap route.
2. `?shot=2` — Village gameplay: Keeper Wen dialogue, quest tracker, compass, minimap route.
3. `?shot=3` — Ink-boat crossing the ink lake under the character-flag bridge.
4. `?shot=4` — Night at the Book Pagoda: aurora, stars, glowing characters, snow pines.

Without parameters the game starts at the title screen over the village at morning.

## Run locally

```sh
node serve.ts        # then open http://localhost:8080
# or simply open game/index.html in a desktop browser (works from file://)
```
