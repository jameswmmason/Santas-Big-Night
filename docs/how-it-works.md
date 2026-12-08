# How Santa's Big Night works

A tour of [`game/index.html`](../game/index.html) for anyone who wants to read or change the code. Everything lives in that one file: the HTML at the top, a `<style>` block, then a single `<script>`.

## The big picture

- The game draws onto one `<canvas>` with a fixed **960 × 540** coordinate space (16:9). The canvas is resized to fit the screen and the drawing is scaled, so all game maths uses those fixed numbers.
- A fixed-timestep loop runs the game at **60 updates a second**, whatever the screen's refresh rate (`frame()` → `step()` → `draw()`).
- There are no image or sound files. Every picture is drawn with small helper functions, and every sound is a short Web Audio tone.

## Scenes

The variable `scene` says which part of the night we are in. Each scene has an `init…`, an `upd…` (update) and a `draw…` function.

| `scene` | What happens | Functions |
|---|---|---|
| `title` | Sleigh flies over UK rooftops; any key or tap starts | `drawTitle` |
| `fly` | Side-scrolling flight to the target chimney | `initFly`, `updFly`, `drawFly` |
| `chimney` | Vertical platformer down the inside of the chimney | `initChimney`, `updChimney`, `drawChimney` |
| `room` | Living room: walk to the sack, later watch the presents land and leave | `initRoom`, `updRoom`, `drawRoom` |
| `sack` | Platform level inside the sack, collecting wish-list presents | `initSack`, `updSack`, `drawSackScene` |
| `up` | Short whoosh back up the chimney, then the next country | `initUp`, `updUp`, `drawUp` |

The room scene has its own phases in `RM.ph`: `in` → `play` → `jump` (into the sack) → `out` (back out) → `gifts` (presents fly under the tree) → `leave`.

The order for one house is:

```
title → fly → chimney → room → sack → room → up → fly (next country) → …
```

## Countries, children and presents

- **`C`** is the list of eight countries. Each entry sets the sky colours, house style (`brick`, `siding`, `stone`, `timber`, `adobe`, `tiled`, `beach`), wall/roof/door/chimney colours, whether it snows, the landmark, light colours, extra decorations (wreath, candles, star, papel picado, palm trees, northern lights), the wallpaper and floor inside, the treat, and eight children's names.
- **`TREAT`** holds the message shown when Santa walks past the treat in the living room.
- **`ITEMS`** is the list of 22 presents. Each is a name and a small drawing function. `drawItem()` draws one at any position and size.
- **`newHouse()`** picks the next country (`idx`), chooses one to three children (more at higher levels) and gives each one present, or two from level 2 up. The leftover presents in `house.pool` become decoys in the sack.

To **add a country**, add an entry to `C`. Reuse an existing `style`, `land` and `treat`, or add new cases to `drawHouse`, `drawLand` and `drawTreat`, plus a line in `TREAT`.

To **add a present**, add `['Name', () => { …drawing… }]` to `ITEMS`. Draw it centred on (0, 0) and about 30 pixels across. It appears in the sack and in the list under the game automatically.

## Flying

`initFly()` builds a row of 16 houses with random widths and heights and picks the target house from `level`. In `updFly()`:

- the sleigh scrolls forward at a speed set by `→`/`←` and the level;
- `↑`/`↓` (or dragging a finger, through `tY`) push the sleigh up and down, with some drag;
- the sleigh can't sink through rooftops;
- geese spawn from the right and bump the sleigh down if they touch it, with a short spell of invincibility after;
- stars add to the `★` count in the corner;
- flying low enough within 30 pixels of the target chimney triggers the landing animation, where Santa hops out, shrinks and drops into the chimney.

If the target chimney goes off the left of the screen, the world loops back so you can try again.

## Platform physics

`phys(p, plats, lads, minX, maxX, speed)` is shared by the chimney, the room and the sack. It handles:

- walking, with gentle slowing down when you let go;
- jumping (only from the ground) and gravity, with a top falling speed;
- landing on platforms from above only, so you can jump up through nothing but always land on top;
- **ladders**: press `↑` or `↓` while in front of one to climb. Jumping or walking sideways gets you off;
- **candy-cane poles**: a pole is a ladder with `pole: 1`. You can only go down, and you whizz down it automatically;
- **knock-backs**: `knock()` bounces Santa away from a spider or elf and stuns him briefly. He flashes while stunned.

## Tap to walk

On touch screens, tapping in the chimney, room or sack sets a target `TT`. Every update, `auto()` works out which virtual keys (`AK`) to press to get there:

- **Room:** walk to the tap. Tapping the sack walks over and jumps in. After delivering, tapping the fireplace walks over and goes up.
- **Chimney:** walk towards the tap and jump if it was above Santa.
- **Sack:** the sack has five floors (`TIERS`). `auto()` finds which floor you tapped, then picks the cheapest ladder up, or the cheapest ladder, pole, gap or the slide down, and walks to it. It jumps small gaps on the way. Once the rope is out, tapping near the top climbs out.

A pulsing gold ring shows where you tapped. Pressing any real key or button cancels the tap target.

## The chimney

`initChimney()` stacks 5 to 11 floors of brick (deeper at higher levels), each with an 80-pixel gap placed so gaps don't line up. From level 1, some bricks are crumbly: once Santa stands on one it shakes and falls away. Spiders bob up and down on threads. The camera follows Santa down, and a gauge on the right shows how deep he is. Reaching the fireplace floor ends the scene.

## Inside the sack

`initSack()` builds a fresh level every time:

- five floors with one or two gaps each;
- two ladders between each pair of floors, placed so they always stand on solid ground at both ends;
- two candy-cane poles;
- a **giant slide** from the top floor to the bottom, either a wavy slide across the sack or a **spiral slide** in one corner. Walking off the top floor at the slide's end sends you down it;
- the wish-list presents plus 3 to 6 decoys, spread over the floors and kept clear of ladders and the slide;
- one to three busy elves walking back and forth on wide platforms.

The wish list in the corner ticks off each present as you collect it. Decoys say "Not on the list!". When the last wish-list present is found, a golden rope drops from the opening at the top. Climbing it back to the room starts the present delivery.

## Controls code

- **Keyboard:** `keydown`/`keyup` fill `K` (held keys) and set `jumpHit`, `upHit` and `anyHit` (pressed this frame).
- **On-screen pad:** shown when the device has a coarse pointer (a touch screen). It tracks each finger separately, so you can slide a finger from one button to another and hold an arrow while tapping Jump.
- **Full screen:** `fsOn()` adds the `fs` class to the page, asks the browser for real full screen and tries to lock landscape. In portrait it shows a hint to turn the phone. `✕` or `Esc` leaves.

## Sound

`snd(frequency, duration, wave, volume)` plays one short beep through the Web Audio API. `jingle()` plays the opening of *Jingle Bells*. The audio only starts after the first key press or tap, because browsers block sound before that. The **Sound** button mutes everything.

## The tally board

- **Your own totals** (`me.presents`, `me.children`, `me.houses`) are saved in the browser's `localStorage` under `santa-stats-v1`. They go up each time a delivery finishes in the room.
- **Everyone's totals** use the Claude artifact runtime (`claude.use('db')` and `claude.use('user')`). Each signed-in player has one record at `players/<their id>`, and the page listens to the whole `players` collection to add up everyone's presents and children live.
- If the game is opened outside claude.ai, or the viewer isn't signed in, or the link is view-only, the note under the board says so and the game just counts your own deliveries.
- The world meter divides everyone's children by `WORLD` (2.4 billion). Very small shares are shown with enough decimal places to see them move.

## Handy numbers to tweak

| What | Where |
|---|---|
| Canvas size, ground height, sleigh position | `W`, `H`, `GY`, `SX` at the top of the script |
| Number of children in the world | `WORLD` |
| Flying speed | `sp` in `updFly()` |
| Jump height, gravity, walk speed | `p.vy=-9.5`, `p.vy+.5`, `sp=3.2` in `phys()` |
| Chimney depth | `n` in `initChimney()` |
| How long crumbly bricks last | `pl.t>40` in `updChimney()` |
| Number of decoys and elves | `decoys` and `nm` in `initSack()` |
