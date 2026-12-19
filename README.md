# Day of the Tentacle 3D experiment

**[Play on desktop](https://day-of-the-tentacle-3d-experiment.tortora87.workers.dev/)**

**Use Chrome or Brave on desktop.** The tour requires a Chromium-based browser with WebGL 2 and a window at least 960 × 540 pixels. Firefox and Safari are unsupported.

**Would Edison Mansion’s crooked rooms still look right if I moved the camera?** I picked 40 frames from a *Day of the Tentacle* walkthrough and asked Astra 6.3 to coordinate a team of Codex agents. Their job was to turn those drawings into a place you can explore in a browser.

[<img src="screenshots/lobby.jpg" width="66%" alt="Play in the 3D lobby, where Bernard stands under a crooked Welcome banner beside the grandfather clock.">](https://day-of-the-tentacle-3d-experiment.tortora87.workers.dev/)[<img src="media/comparison.jpg" width="33%" alt="Watch the 15.8-second video. Coins spill across the hallway in the Remastered walkthrough above and in 3D below.">](#comparison-reel)

**Table of contents**

1. [The original game vs. the 3D mansion](#the-original-game-vs-the-3d-mansion)
   - [Video (15.8 seconds)](#comparison-reel)
   - [Before and after](#before-and-after)
     - [Hallway](#hallway)
     - [Dr. Fred’s office](#dr-freds-office)
     - [Kitchen](#kitchen)
     - [Honeymoon suite](#honeymoon-suite)
2. [How to play](#how-to-play)
3. [How I built it](#how-i-built-it)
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

Check the download size and choose **Continue**. When the lobby is ready, press **Space** or click the start prompt. Other rooms load as you visit them.

**Try the grandfather clock first.** Click the pendulum to open the passage to the lab. Press **2** to find Hoagie upstairs or **3** to join Laverne at the convention. Press **1** to return to Bernard. Each traveler keeps a separate inventory and stays where you left them. See if you can get all three into the same room.

| Action | Controls |
| --- | --- |
| Walk | Click the floor, use WASD or press the arrow keys |
| Interact | Click an object, character or exit. Right-click to choose an action |
| Look around | Drag to turn, scroll to zoom, **R** to follow your character |
| Find your way | **G** for the guest directory, **I** for nearby actions |
| Manage actions | **Esc** to cancel, **B** to fold or reopen the panel |
| Help, sound, fullscreen | **H** for help, **M** for sound, **F** for fullscreen |

## How I built it

I ruled out flat backdrops. A staircase that looked right from the lobby still had to lead somewhere. I made one Codex agent the supervisor and asked it to split the work into small batches so teams could work in parallel without editing the same files.

The agents wrote Python scripts to model the rooms and characters in Blender, filling in the parts the drawings never showed. Three.js renders the models in real time using WebGL 2. For sound, the game mixes short excerpts from the walkthrough with synthesized effects. You may hear voices or actions from the recording.

Even picking up a flier took two teams. One animated Bernard’s reach. The other built his inventory. They agreed the flier should change hands the instant his fingers touched it. I had separate agents test that in the browser by pressing **Esc** just before contact. The flier had to stay in the rack and out of Bernard’s inventory.

I asked independent reviewers to compare each scene with the original frames and gave them the final call on whether it needed another pass. In the honeymoon suite, one spotted a bare pillow as the guest rolled off the bed. The yellow sweater appeared a beat too late. Now you see it as he rolls, but you can only pick it up once he lands.

## Credits and disclaimer

This free, unofficial fan experiment covers part of the present-day mansion. It has no ads, purchases or monetization. It is not affiliated with, endorsed by or sponsored by Lucasfilm, Disney or Double Fine Productions.

LucasArts created *Day of the Tentacle*. Double Fine Productions developed *Day of the Tentacle Remastered*. *Day of the Tentacle* © & ™ Lucasfilm Ltd. The original characters, artwork, music and other third-party material belong to their respective rights holders.

[Get the official game on Steam](https://store.steampowered.com/app/388210/Day_of_the_Tentacle_Remastered/).

The browser build uses Three.js 0.160.1 and an adapted Reflector helper under the MIT license. That license applies to those components only.
