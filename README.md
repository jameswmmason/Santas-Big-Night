# 🎅 Santa's Big Night

A family Christmas Eve game that plays in the browser. You are Santa. Fly the sleigh from country to country, land on the glowing chimney, shrink down it, jump into the sack to find each child's presents, leave them under the tree, then whoosh back up to the sleigh for the next stop.

It works on a computer with a keyboard and on a phone or tablet with touch. There are no ads and no tracking.

The whole game is one file: [`game/index.html`](game/index.html). Open it in a browser to play.

---

## How to play

Each delivery has four stages.

| Stage | What you do | Keys |
|---|---|---|
| **1. Fly the sleigh** | Fly over the rooftops, dodge the geese, grab stars and swoop low over the chimney marked **Land here**. If you miss it, you go round again. | `↑` `↓` climb and dive · `→` faster · `←` slower |
| **2. Down the chimney** | Santa shrinks. Run and jump down through the gaps. Look out for dangling spiders and crumbly bricks. The glowing embers are just for show and can't hurt you. | `←` `→` run · `Space` jump |
| **3. Into the sack** | In the living room, walk to the sack and press `↑` to jump in. Inside, collect only the presents on the **wish list**. Climb ladders, whizz down candy-cane poles, ride the giant slide and mind the busy elves. | `↑` `↓` ladders and poles · `←` `→` walk · `Space` jump |
| **4. Deliver and away** | When everything is found, a golden rope appears. Climb out of the top of the sack, watch the presents pop under the tree, then press `↑` at the fireplace to zoom back up to the sleigh. | `↑` at the fireplace |

`W` `A` `S` `D` also work for the arrows, and `Z` or `Enter` also jump.

### On a phone or tablet

- Tap the game to go full screen. It is best turned sideways.
- **Tap to walk:** in the chimney, the room or the sack, tap where you want Santa to go. He finds his own way there, climbing ladders, sliding down poles and jumping gaps. In the chimney, tap above him to make him jump.
- Or use the on-screen arrow pad and the big gold **Jump** button.
- When flying, drag a finger up and down on the picture to steer.
- Tap **✕** to leave full screen.

### Getting harder

Each house you finish moves you up a level. As the levels go up:

- there are more houses to fly past and more geese;
- the chimney gets deeper, with more spiders and more crumbly bricks;
- more children live in each house (up to three), and some want two presents;
- the sack has more decoy presents that are not on the list, and more elves.

---

## Where Santa goes

The sleigh visits eight countries in turn, then starts round again. Each has its own houses, landmark, greeting, decorations and a treat left out for Santa.

| Country | Greeting | Landmark | Houses | Treat left out |
|---|---|---|---|---|
| United Kingdom | Merry Christmas! | Big Ben and Parliament | Brick | Mince pie and a carrot for Rudolph |
| United States | Merry Christmas! | City skyline | Clapboard siding | Milk and cookies |
| France | Joyeux Noël ! | Eiffel Tower | Stone | Shoes by the fire |
| Germany | Frohe Weihnachten! | Church spire and castle | Timber-framed | Advent candles |
| Sweden | God Jul! | Pine forest, northern lights | Red timber | Straw Yule goat |
| Mexico | ¡Feliz Navidad! | Stepped pyramid and cacti | Adobe, papel picado | Star piñata |
| Japan | Merii Kurisumasu! | Mount Fuji and pagoda | Tiled roofs | Strawberry Christmas cake |
| Australia | Merry Christmas, mate! | Opera House and Harbour Bridge | Beach houses, palm trees | A fan, because it's summer |

Snow falls in the northern countries. Mexico and Australia have no snow, and Australia has a summer sunset sky.

Each country has eight first names for the children (for example Amelia and Oliver in the UK, Sofía and Mateo in Mexico). Their names appear on the stockings over the fireplace and on the gift tags under the tree.

## What's in the sack

22 presents, all drawn in code: Ball, Bat and ball, Tennis racket, Teddy bear, Bike, Box with a box, Puppy, Kite, Robot, Rocking horse, Train set, Drum, Guitar, Skateboard, Dinosaur, Paint set, Roller skates, Rocket, Kitten, Toy car, Storybook and Snow globe.

---

## The tally board

Under the game, a tally board counts deliveries:

- **Presents you've delivered** and **children you've delivered to.** These are kept in the browser on your device.
- **Presents delivered by all players**, **children reached by everyone**, and a meter showing what **share of the world's children** everyone has reached together. The world figure uses about 2.4 billion children under 18 (a UNICEF estimate).

The shared totals only work when the game is opened as a Claude artifact on claude.ai by someone signed in. Anywhere else the game still plays normally and counts your own deliveries on your device. See [docs/how-it-works.md](docs/how-it-works.md#the-tally-board).

---

## Running it

The game is a single HTML file with no build step and no dependencies to install.

- **Easiest:** download [`game/index.html`](game/index.html) and open it in any modern browser.
- **Local server (optional):**
  ```sh
  cd game
  python3 -m http.server 8000
  ```
  then go to <http://localhost:8000>.
- **GitHub Pages (optional):** in the repo's **Settings → Pages**, publish from the `main` branch. The game will then be at `…/Santas-Big-Night/game/`.

It needs an internet connection only for the two Google Fonts (Mountains of Christmas and Fredoka). Without them it falls back to system fonts and still plays.

---

## Repository layout

```
Santas-Big-Night/
├── README.md            this file
├── game/
│   └── index.html       the complete game: markup, styles, drawing, sound and logic
└── docs/
    └── how-it-works.md  a tour of the code for anyone who wants to change it
```

## Made with

Built in conversation with Claude, as a Claude artifact. Everything you see, from Santa and the reindeer to the houses and every present, is drawn with the HTML canvas. The sound effects and the *Jingle Bells* tune are made on the fly with the Web Audio API, so there are no image or sound files.
