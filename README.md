# Day of the Tentacle 3D experiment

[<img src="screenshots/hallway-hero.jpg" width="100%" alt="Play Day of the Tentacle 3D. Bernard stands beside a pile of quarters in the hallway with “Pick up quarters” selected.">](https://dott3d.danieletortora.com/)

<h1 align="center"><a href="https://dott3d.danieletortora.com/">Play the game</a></h1>
<p align="center">
  <strong><a href="https://dott3d.danieletortora.com/">https://dott3d.danieletortora.com/</a></strong><br>
  Desktop or laptop · Chrome, Brave or Edge · <a href="#how-to-play">Controls and requirements</a>
</p>

I wanted to see how far I could push Astra 6.3 in Codex by giving it several teams of agents to coordinate. I gave the agent in charge one restriction. It couldn’t write any of the game code.

I picked Day of the Tentacle because I know the Edison Mansion well enough to be incredibly picky about it. In less than 24 hours we had a first playable 3D version running in the browser. We’ve kept refining it since.

**[How I orchestrated the agents](#how-i-orchestrated-the-agents)** · [Technical post](https://github.com/floroz/day-of-the-tentacle-3d-experiment/blob/main/STORY.md) · [Watch the 16-second comparison](#comparison-reel) · [Before and after](#before-and-after)

<a name="how-i-built-it"></a>

## How I orchestrated the agents

<p align="center">
  <strong><a href="https://github.com/floroz/day-of-the-tentacle-3d-experiment/blob/main/STORY.md">Read the full technical post</a></strong><br>
  <em>From 2D artwork to a playable 3D mansion with Astra 6.3</em>
</p>

We started with the lobby. The agents pulled frames from a walkthrough and tried a few interpretations of the room. I could point to the light coming through the blinds and explain why one version felt closer to the original. I also had quite a bit to say about the cactus.

The agents built the lobby walls and props in Three.js and used Blender to work out the lighting and model Bernard and the bell. Once I could walk Bernard around the room, we had something concrete to work from.

I wanted one conversation where I could keep track of the whole mansion. I’d play the latest build, take screenshots and give the supervisor a batch of feedback. It decided which changes depended on each other and sent the rest to separate teams in parallel. Each team lead could bring in its own specialists.

Then I realised I’d given several teams the ability to work at once, only to have them queue up for me to approve each room.

So I gave independent reviewers the original frames, the artwork I’d picked and my reasons for picking it. They could compare a screenshot from the browser with those references and send a room back for another pass while I carried on testing.

Each team had its own Git worktree. At one point teams were telling me they’d finished changes I still couldn’t see in the build I was playing. So the supervisor took on integration too. It checked the branches, grouped changes that needed to land together, assigned one agent to integrate them and had another play through the combined build.

## The original game vs. the 3D mansion

<a name="comparison-reel"></a>

In this 15.8-second silent video, [Sup3rSaiy3n’s *Day of the Tentacle Remastered* walkthrough](https://www.youtube.com/watch?v=fdOlalvqXfc) plays **on top** and my 3D version plays **below**. [MP4 file (7.6 MB)](media/Edison-Mansion-Comparison.mp4)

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

**Use a Chromium-based browser such as Chrome, Brave, or Microsoft Edge on a desktop or laptop.** You’ll need WebGL 2 and a window at least 960 × 540 pixels. Firefox and Safari are unsupported.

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

## Credits and disclaimer

This free, unofficial fan experiment covers part of the present-day mansion. It has no ads, purchases or monetization. It is not affiliated with, endorsed by or sponsored by Lucasfilm, Disney or Double Fine Productions.

LucasArts created *Day of the Tentacle*. Double Fine Productions developed *Day of the Tentacle Remastered*. *Day of the Tentacle* © & ™ Lucasfilm Ltd. The original characters, artwork, music and other third-party material belong to their respective rights holders.

[Get the official game on Steam](https://store.steampowered.com/app/388210/Day_of_the_Tentacle_Remastered/).

The browser build uses Three.js 0.160.1 and an adapted Reflector helper under the MIT license. That license applies to those components only.
