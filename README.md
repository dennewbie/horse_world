# 🐴 Horse World

You are a horse. The world goes on forever, there are coins in the grass, and the other horses really want to talk to you.

![A chestnut horse with a red saddle blanket in a sunny meadow](screenshots/hero.jpg)

Horse World is a small 3D game that fits in a single HTML file. You trot through meadows, forests and hills that grow around you while you ride. You collect coins, make friends, race other horses and buy shiny things at the blacksmith. And then you eat some grass, because you are a horse.

## How to start

1. Download `horse-world.html`.
2. Double-click it. It opens in your browser.
3. Click **Start riding** and press **W**.

There is nothing to install and nothing gets downloaded later, so it also works without internet. You need a current browser with WebGL2, on Windows, Mac or Linux. It was tested in Chrome.

## Controls

| Key | What it does |
| --- | --- |
| W | Trot |
| W with Shift | Gallop |
| Q | Walk mode on or off |
| A, D | Turn |
| S | Step back |
| Space | Jump |
| E | Graze |
| R | Neigh |
| F | Talk to a horse or visit a blacksmith |
| 1 to 9 | Pick an answer in a chat, the shop or the menu |
| I | Your tack |
| C | Change the coat |
| M | Big map |
| T | Fast time |
| O | Sound on or off |
| V | Camera stays where it is or follows you |
| H | Hide the help |
| N | New world |
| Esc or P | Pause, save and load |

With the mouse you drag to look at your horse from every side and scroll to zoom. A double-click puts the camera back behind your horse.

## Things to do

**Collect coins.** Gold coins glow in the grass all over the place. Ride through one and it's yours.

**Meet the locals.** Stella waits close to where you start and knows where the next blacksmith is. The other horses all have something on their mind. Some just hand you a few coins. Some lost something and pay you 15 coins if you bring it back. Some want to race you to a flag, and the first win against each of them is worth 10 coins. And some are bored and would love to come along. Don't worry about your friends getting lost, if you gallop too far ahead they catch up.

![Pixie the grey horse wants to come along](screenshots/talking-horses.jpg)

**Go shopping.** Blacksmiths have a horseshoe sign on the map. Press F next to the smith and spend your coins.

| Item | Coins | What it does |
| --- | --- | --- |
| Bridle and reins | 8 | Your horse turns more sharply |
| Leather saddle | 15 | Your horse jumps higher |
| Saddle blanket | 6 | Soft and colourful, and you can change the colour any time |
| Iron horseshoes | 12 | Gallop 12% faster |
| Golden horseshoes | 40 | Gallop 25% faster. And they shine! |
| Lantern | 10 | Lights up the night around you |
| Flower wreath | 5 | Pretty flowers for your horse |

Press I later to put things on or take them off.

![Bruno's smithy with the shop open](screenshots/blacksmith.jpg)

**Pick a coat.** Press C to switch between chestnut, bay, black, grey, palomino and dun. The grey has dapples, the dun has a dark stripe along its back, and some coats come with white socks and a blaze.

![Six horses in a row, one of each coat](screenshots/six-coats.jpg)

**Stay out after dark.** The days go by while you ride. At night the stars come out and a lantern comes in very handy. If you don't feel like waiting for the sunrise, press T.

![A saddled horse at night in the light of its lantern](screenshots/night-lantern.jpg)

**Explore.** There are lakes, forests, hills and snowy mountains, and the map never runs out. If a lake gets deep your horse simply swims. Press M for the big map with all the horses and smithies around you.

![The big map with lakes, mountains, horses and smithies](screenshots/big-map.jpg)

## Saving

The game saves by itself every few seconds and once more when you close the tab. Next time you open the file the button says **Continue riding**, and you are right where you stopped, with your coins, your tack, the time of day and your friends.

Press **Esc** to pause. In the menu you can

- save now,
- save to a file,
- load from a file,
- start a new world and keep your coins and your tack,
- start over, which deletes everything (the game asks first).

The save lives in the browser you play with. Another browser or another computer starts fresh, and a private window forgets everything when you close it. To take your horse along, use **Save to a file** and load the file on the other side. It's also a nice backup.

## Fun with worlds

Every world comes from a number, the seed. You can see it at the bottom of the status panel. To ride in the same world again, put the seed at the end of the file's address:

```
horse-world.html#seed=4242
```

With `#time=18` you start at six in the evening, and `#seed=4242&time=18` does both. A seed in the address takes you to the start of that world, and your coins and tack come with you.

## Under the hood

- Everything is in one file of about 125 KB: HTML, CSS and JavaScript, without libraries and without images.
- The 3D graphics are WebGL2 with hand-written shaders.
- The world is built from the seed, piece by piece while you ride. The same seed always gives the same world.
- The horse is built when the game starts. 52 soft shapes melt into one smooth body, which becomes a mesh and moves with a skeleton of 26 bones. A shader paints the coat, the socks, the blaze and the dapples. The blanket and the saddle are the same skin once more, puffed out a little and cut to shape.
- All sounds are made on the fly with the Web Audio API.
- Saves are plain JSON in the browser's local storage, and a save file is that same JSON.

## Good to know

- Lost? Press M.
- Golden horseshoes make races a lot easier.
- For nice screenshots press H to hide the help, then drag the camera where you like it. Sunset is the best time.
- If the game feels slow, make the browser window smaller.
- The loading screen says it's brushing your horse. It is actually building it.

![A horse grazing at sunset with a flower wreath](screenshots/sunset-grazing.jpg)

Have a nice ride! 🐎
