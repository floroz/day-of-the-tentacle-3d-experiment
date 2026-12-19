# Day of the Tentacle 3D experiment

I’ve loved LucasArts adventures since I was a kid. The first time I walked Bernard across the lobby in 3D, it was the light coming through the blinds that got me. It felt just like the Edison Mansion I remembered.

It took **less than 24 hours** with **Astra 6.3** in **Codex** to get the first playable version running in my browser. We’ve been tinkering with the mansion ever since.

**[Play on desktop](https://dott3d.danieletortora.com/)** · [Watch the 16-second comparison](#comparison-reel) · [Read the technical article](STORY.md)

**Use a Chromium-based browser such as Chrome, Brave, or Microsoft Edge on a desktop or laptop.** You’ll need WebGL 2 and a window at least 960 × 540 pixels. Firefox and Safari are unsupported.

[<img src="screenshots/hallway-hero.jpg" width="66%" alt="Play the 3D game. Bernard stands beside the candy machine in the Hallway with “Pick up quarters” selected. His inventory holds a crowbar, coffee, a fork and decaf.">](https://dott3d.danieletortora.com/)[<img src="media/comparison.jpg" width="33%" alt="Watch the 15.8-second video. Coins spill across the hallway in the Remastered walkthrough above and in 3D below.">](#comparison-reel)

**Table of contents**

1. [The original game vs. the 3D mansion](#the-original-game-vs-the-3d-mansion)
   - [Video (15.8 seconds)](#comparison-reel)
   - [Before and after](#before-and-after) · [Hallway](#hallway) · [Dr. Fred’s office](#dr-freds-office) · [Kitchen](#kitchen) · [Honeymoon suite](#honeymoon-suite)
2. [How to play](#how-to-play)
3. [How I orchestrated the agents](#how-i-orchestrated-the-agents)
4. [Credits and disclaimer](#credits-and-disclaimer)

## The original game vs. the 3D mansion

<a name="comparison-reel"></a>

In this 15.8-second silent video, the *Day of the Tentacle Remastered* walkthrough plays **on top** and my 3D version plays **below**. [MP4 file (7.6 MB)](media/Edison-Mansion-Comparison.mp4)

https://github.com/user-attachments/assets/5c74a862-840e-49b3-975c-cb168a57933f

### Before and after

The same four rooms appear side by side below, with *Remastered* on the **left** and my 3D version on the **right**.

#### Hallway

![Remastered on the left and 3D on the right. Bernard stands beside a mound of coins spilling from the vending machine onto the checkered floor.](screenshots/hallway.jpg)

#### Dr. Fred’s office

![Remastered on the left and 3D on the right. Bernard passes the desk between a red chair and a high-backed swivel chair, with an open wall safe behind him.](screenshots/office.jpg)

#### Kitchen

![Remastered on the left and 3D on the right. Bernard reaches toward the table between the coffee machine and microwave, with green booths along the back wall.](screenshots/kitchen.jpg)

#### Honeymoon suite

![Remastered on the left and 3D on the right. Bernard stands behind a sleeping guest in striped pajamas on a bed with a heart-shaped headboard.](screenshots/suite.jpg)

## How to play

Explore **18 present-day locations in 20 views** as Bernard, Hoagie and Laverne. You can solve a handful of inventory puzzles and move the camera within each set. The demo leaves out time travel and the full campaign.

The title loads automatically. When you see **Press Space to start**, press **Space** or **Enter**, or click the prompt. The other rooms start downloading in the background as soon as the lobby is ready.

**Try the grandfather clock first.** Click the pendulum to open the passage to the lab. Press **2** to find Hoagie upstairs or **3** to join Laverne at the convention. Press **1** to return to Bernard. Each traveler keeps a separate inventory and stays where you left them. See if you can get all three into the same room.

| Action | Controls |
| --- | --- |
| Walk | Click the floor, use WASD or press the arrow keys |
| Interact | Click an object, character or exit. Right-click to choose an action |
| Look around | Drag to turn, scroll to zoom, **R** to follow your character |
| Find your way | **G** for the guest directory, **I** for nearby actions |
| Manage actions | **Esc** to cancel, **B** to fold or reopen the panel |
| Help, sound, fullscreen | **H** for help, **M** for sound, **F** for fullscreen |

The game mixes short excerpts from the walkthrough with synthesized effects. You may hear voices or actions from the recording.

<a name="how-i-built-it"></a>

## How I orchestrated the agents

I started with a single room. Once Bernard could walk up to a door, it seemed a bit rude to leave him there.

I’d never used Blender or Three.js. I could, however, point to a picture of the lobby and tell you exactly what was wrong with the cactus. We tried a few interpretations of the original artwork. Once I’d picked one, the agents built the lobby walls and props in Three.js, then used Blender to calculate the lighting and model Bernard and the bell.

The one agent I wouldn’t let write any game code was the supervisor. I wanted it to keep track of the whole mansion while teams worked in parallel. Once I’d explained why I liked one version of the lobby better than another, I gave an independent reviewer those same examples and the authority to send a room back.

Deciding which parts of my job as a software engineer I could hand over turned out to be almost as much fun as playing the game.

[From 2D artwork to a playable 3D mansion with Astra 6.3](STORY.md) goes into the room models, pathfinding and how I coordinated the teams in Codex.

## Credits and disclaimer

This free, unofficial fan experiment covers part of the present-day mansion. It has no ads, purchases or monetization. It is not affiliated with, endorsed by or sponsored by Lucasfilm, Disney or Double Fine Productions.

LucasArts created *Day of the Tentacle*. Double Fine Productions developed *Day of the Tentacle Remastered*. *Day of the Tentacle* © & ™ Lucasfilm Ltd. The original characters, artwork, music and other third-party material belong to their respective rights holders.

[Get the official game on Steam](https://store.steampowered.com/app/388210/Day_of_the_Tentacle_Remastered/).

The browser build uses Three.js 0.160.1 and an adapted Reflector helper under the MIT license. That license applies to those components only.
