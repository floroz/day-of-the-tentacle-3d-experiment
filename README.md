# Day of the Tentacle 3D experiment

I used **Astra 6.3** to orchestrate teams of **Codex agents** that turned 40 reference frames from *Day of the Tentacle* into a 3D mansion you can explore in your browser. I designed the workflow so teams could build rooms in parallel, but only an independent reviewer could approve each scene.

**[Play on desktop](https://dott3d.danieletortora.com/)** · [How I orchestrated the agents](#how-i-orchestrated-the-agents) · [Watch the comparison](#comparison-reel)

**Use a Chromium-based browser such as Chrome, Brave, or Microsoft Edge on a desktop or laptop.** You’ll need WebGL 2 and a window at least 960 × 540 pixels. Firefox and Safari are unsupported.

[<img src="screenshots/hallway-hero.jpg" width="66%" alt="Play the 3D game. Bernard stands beside the candy machine in the Hallway with “Pick up quarters” selected. His inventory holds a crowbar, coffee, a fork and decaf.">](https://dott3d.danieletortora.com/)[<img src="media/comparison.jpg" width="33%" alt="Watch the 15.8-second video. Coins spill across the hallway in the Remastered walkthrough above and in 3D below.">](#comparison-reel)

**Table of contents**

1. [How I orchestrated the agents](#how-i-orchestrated-the-agents)
2. [The original game vs. the 3D mansion](#the-original-game-vs-the-3d-mansion)
   - [Video (15.8 seconds)](#comparison-reel)
   - [Before and after](#before-and-after)
     - [Hallway](#hallway)
     - [Dr. Fred’s office](#dr-freds-office)
     - [Kitchen](#kitchen)
     - [Honeymoon suite](#honeymoon-suite)
3. [How to play](#how-to-play)
4. [Credits and disclaimer](#credits-and-disclaimer)

<a name="how-i-built-it"></a>

## How I orchestrated the agents

I wanted to see whether I could run several teams in parallel and still make the mansion feel like one place. A staircase had to match the drawing from the lobby, lead to the right room upstairs and let you walk back down. I divided that work among four kinds of agents.

| Role | Responsibility |
| --- | --- |
| **Supervisors** | Split the work into small assignments, decide which teams can work in parallel, and give each team its own files to change. |
| **Executors** | Build the sets, characters, animation, controls and sound. Capture each scene from the same angle as the reference so another agent can judge it. |
| **Reviewers** | Compare the original frame, the proposed scene and the browser result. Accept the current stage, request a specific correction or put the decision on hold if evidence is missing. |
| **Testers** | Play through the assembled mansion in a browser. Check all 40 door crossings, move the camera, interact with props and listen for sound cues. |

**Approval applied to one stage at a time.** Once a reviewer approved a still, the executors used it as the reference for the 3D build. The reviewer then checked a fresh browser capture against both the still and the original frame. If the scene needed work, the executors made the correction and sent back a new capture.

The file room shows why I kept gameplay tests separate. The light over a table looked right, but clicking the table did nothing. The 3D cone of light was catching the clicks. Shortening it made the table usable again.

The executors wrote Python scripts to model the mansion and its characters in Blender. Three.js renders the models in real time using WebGL 2. For sound, the game mixes short excerpts from the walkthrough with synthesized effects. You may hear voices or actions from the recording.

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

## Credits and disclaimer

This free, unofficial fan experiment covers part of the present-day mansion. It has no ads, purchases or monetization. It is not affiliated with, endorsed by or sponsored by Lucasfilm, Disney or Double Fine Productions.

LucasArts created *Day of the Tentacle*. Double Fine Productions developed *Day of the Tentacle Remastered*. *Day of the Tentacle* © & ™ Lucasfilm Ltd. The original characters, artwork, music and other third-party material belong to their respective rights holders.

[Get the official game on Steam](https://store.steampowered.com/app/388210/Day_of_the_Tentacle_Remastered/).

The browser build uses Three.js 0.160.1 and an adapted Reflector helper under the MIT license. That license applies to those components only.
