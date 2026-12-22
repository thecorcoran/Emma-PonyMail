# Pony Express: Frontier Mail

**Designed by Emma.** A pony express riding game set in 1860. Pick a rider and a horse, deliver letters to the people of the frontier, dodge bandits, and follow the trail from one map to the next.

**[Play it here](https://thecorcoran.github.io/Emma-PonyMail/)** on a phone, tablet or computer.

![A rider leaving Dusty Gulch as a painted wagon rolls by](assets/preview.webp)

## Two ways to ride

- **Beat the Sundown:** deliver enough letters before the clock runs out to open the trail to the next map.
- **Free Ride:** no timer, and every map is open.

You can switch in the middle of a ride from the Menu.

## The maps

| | Map | Landscape | Weather | Hazards |
|---|---|---|---|---|
| 1 | Dusty Gulch | Rural desert | Dust storms | Rattlesnakes |
| 2 | Copper Canyon | Mining town | Thunderstorms and lightning | Rockslides, a few rattlesnakes |
| 3 | Pinecrest | Forest village | Rain and fog | Bears, mud, logs floating down the river |
| 4 | Willow Landing | River town | Floods and fog | Steamboats, rafts and rowboats, rising creeks, mud |
| 5 | Snowcap Pass | Mountain pass | Blizzards | Ice, snowslides, deep snow |

After Snowcap Pass the trail loops back to Dusty Gulch. Each time around there are more bandits and more letters to deliver, and the pay is better.

Roads differ too: wagon roads, railroad tracks, plank and cobblestone roads, sandy washes and narrow switchback trails. Wide roads are faster. Your horse can swim any river, so crossing without a bridge is allowed. Just watch for boats.

## Controls

| | Computer | Phone or tablet |
|---|---|---|
| Ride | Arrow keys or WASD | Thumbstick |
| Spur the horse | Shift | SPUR |
| Fire | Space | FIRE |
| Go inside | E | Tap the button that appears |
| Menu | P | Menu |

## How it works

- **Shots:** you carry three. Delivering mail is the only way to get more.
- **Health:** bandits and hazards cost hearts. Look for a red heart sign in town: a saloon or kitchen (1 heart, $3), a doctor (2 hearts, $5), or a hotel (all your hearts, $8). If you are short on money, they give you one heart free.
- **Money:** deliveries pay more the farther you ride, with a tip if you arrive without a scratch. Outfits cost $40 to $130.
- **Upgrades:** the store has 14, from faster horses to snake boots and swimming lessons. Each has three to five levels, and every level you buy is yours to keep. New maps unlock new upgrades and higher levels.
- **Listen:** the chapel bell rings when you are close, wagon families sing, steamboats blow their horns, and rattlesnakes rattle.
- **Saving:** your money, outfits and maps are saved in the browser you play in. Nothing is sent anywhere.

## Run it yourself

The whole game is one file, `index.html`. Download it and open it in a browser. It needs no internet connection and nothing installed.

## Changing the game

Open `index.html` in a text editor and search for these names:

| Search for | To change |
|---|---|
| `const MAPS` | Towns, roads (`roads` for paths, `looks` for width and surface), the people and what they say, bandits, timers, weather |
| `const UPGRADES`, `const OUTFITS` | The store, prices, and which map unlocks each upgrade |
| `const SHOUTS` | What riders and bandits holler |
| `const SONG` | The tune the wagon families sing |
| `const SERVICES` | What healing costs |
| `const WEATHERS` | How each kind of weather looks and feels |
| `const BEASTS` | The animals |

## Credits

Game idea, design and first version by Emma, built with Gemini. Expanded to her plans by her dad with Claude.
