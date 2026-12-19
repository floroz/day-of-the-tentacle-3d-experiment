# From 2D artwork to a playable 3D mansion with Astra 6.3

*By [Daniele Tortora](https://www.danieletortora.com/)*

I wanted to see how much of a 3D room Astra 6.3 could reconstruct from a single frame of *Day of the Tentacle*. The room had to match the drawing from the original camera angle. I also wanted to turn the camera, see the furniture from the other side and walk Bernard around it.

I chose *Day of the Tentacle* because it was one of my favourite childhood games. I knew those rooms well enough to be quite particular about the result.

I started with the lobby of Edison Mansion. Once I could walk around it, the next question was how to get several teams of agents in Codex to build the rest of the mansion in parallel and have the rooms work together as one game.

![The same pile of quarters spills out of the candy machine in the Remastered hallway on the left and the 3D version on the right.](screenshots/hallway.jpg)

The video compares four scenes from a *Day of the Tentacle Remastered* walkthrough (top) with the 3D version (bottom). [Silent MP4, 15.8 seconds](media/Edison-Mansion-Comparison.mp4)

https://github.com/user-attachments/assets/5c74a862-840e-49b3-975c-cb168a57933f

You can inspect the geometry in [the browser build](https://dott3d.danieletortora.com/). In Dr. Fred’s office, drag to turn the camera and click on the floor on the far side of the desk. You can see how Bernard finds a way round it.

Use a desktop or laptop with a Chromium-based browser such as Chrome, Brave or Microsoft Edge. You’ll need WebGL 2 and a window at least 960 × 540 pixels.

## Building the lobby from one frame

In my first planning session with Astra, we limited the scope to the present-day mansion. For the first iteration, all I wanted was to be able to move the camera around the empty lobby.

We chose Blender for modelling and Three.js to render the scenes in the browser. I’d never worked with either. I could describe the lighting I wanted and how important it was to keep the odd angles of the original artwork. I couldn’t have told you how to achieve that in Blender.

So I asked the agents to extract a frame from a walkthrough and generate a few interpretations of how the lobby might look in 3D. After two or three images I could point to a particular one and explain what I liked about it and what felt wrong in the others.

I’d initially thought of that as a quick way of deciding on the visual direction before investing time in modelling. The reasons I gave for choosing one image over another turned out to be useful much later, when several teams were making those decisions at once.

In the first browser prototype I could turn the camera and zoom in. The agents had built the lobby walls and props directly in Three.js. In the next pass they used Blender to calculate how light bounced around the room, then saved the result for eleven surfaces, including the banner, doors and floor. As I moved the camera, the light stayed put on the walls and the reflections on the tiles moved.

The agents used Python scripts to build Bernard in Blender, exported the pieces and animated him in the browser. When I first saw him walk across the lobby, what struck me was how closely the lighting through the blinds matched what I’d had in mind.

![An early playable browser build. Bernard stands under the Welcome banner between the cactus and the bell. The only navigation label is Stairs.](story/early-lobby.jpg)

*An early playable browser build. Bernard could walk over to the desk, ring the bell and comment on the service. His walk ended at the doors or the foot of the stairs.*

It took less than 24 hours to get to the first playable version of the mansion in my browser. We continued to refine it afterwards. The later build covers 18 present-day locations in 20 views, with three playable characters and a handful of inventory puzzles. We left out time travel and the full campaign.

![A later playable lobby with a carved clock, the familiar verbs, five inventory items and all three travellers’ portraits.](screenshots/lobby.jpg)

*The same lobby in a later build. Each character has a separate inventory and can be in a different room when you switch between them.*

## How I organised the work in Codex

The work on the lobby had given me a pretty good idea of what Astra could do with a visual reference. I wanted to see if I could get the same quality across several rooms without having to repeat that whole conversation for each one.

I made one agent the supervisor and gave it a constraint in our conversation. It was never to do any of the implementation itself.

I had quite a bit of feedback on the cactus in the lobby. I didn’t particularly want the details of how to model a cactus in Blender filling up the supervisor’s context window.

I wanted one conversation where I could come back after trying a build, share screenshots and discuss what to change. The supervisor needed to remember why we’d made certain decisions, who was working on what and which changes depended on each other.

It broke my feedback into small assignments and decided which could run in parallel. Each assignment went to a lead in a separate Codex session. That lead could bring in specialists of its own. A specialist could spend a whole conversation getting a walk cycle right. What needed to come back to the supervisor was the change, how it had been tested and anything that still depended on it.

Routing work through one agent probably limited how far I could scale this. I was happy with the trade-off. I could follow what was happening across the project without keeping up with every conversation.

### Reviewing rooms against the same visual references

Once we started expanding beyond the lobby, we wrote down how to approve a room. This is an excerpt from an early version of the game’s `AGENTS.md`. I’ve added line breaks to the instructions here and below for readability.

```text
Iterate until the user
explicitly confirms
that version.
Only then use it as the
baseline for Blender
and browser work.
A reviewer cannot approve it
on the user's behalf.
```

That last sentence became a problem as soon as several teams had images ready for me at the same time. They were waiting for my approval before they could start modelling.

By then we had the original frames, examples I’d accepted, examples I’d rejected and my reasons for both. I asked an independent agent to use those to make the call. Here’s what replaced that rule in `AGENTS.md`.

```text
The user delegates routine
approval to this agent.
Only an accepted still can
serve as the baseline for
Blender and browser work.
```

The instructions on how to reach a verdict live in `scene-reviewer.toml`, the configuration for that reviewer. The ellipses mark where I’ve left out other instructions.

```text
Look at the actual evidence
before reading the
builder's verdict.
Do not review work
you authored.
…
Never infer a live pass
from a still.
…
Return ACCEPT, REVISE or HOLD
for this stage only.
```

An **ACCEPT** on a picture meant the team could start modelling. Once the room was running in the browser, the reviewer compared a fresh capture with *both* the approved still and the original frame.

The distinction between the other two verdicts came in handy outside the mansion. An early navigation prototype had a sunset garden with a shortcut through a glasshouse. The reviewer could say quite confidently that the garden was wrong. It couldn’t tell the team what the front yard *should* look like from a picture of the parking lot. The garden got a **REVISE**. The replacement yard got a **HOLD** until there was a frame of the yard.

That let teams start modelling approved rooms while the others were still collecting references. I could try each room in the browser and ask for changes.

## Modelling the office and finding a path around the desk

![Dr. Fred’s office in Remastered and in the rebuilt 3D room. The angled desk sits between a red visitor’s chair and a swivel chair, with an open safe behind it.](screenshots/office.jpg)

*Dr. Fred’s office. The original view is on the left. The room on the right is the result of a second approach to building the set.*

The agents had extracted 40 reference frames from the walkthrough. At one stage we had 19 new views built by projecting artwork onto 3D sets. From the camera position we’d used to judge the artwork, they could look remarkably convincing.

I sent back close-ups of the office and the parking lot. I wanted to be able to turn the camera and see the furniture from an angle the original artist had never drawn. We reopened the rooms.

The agents rebuilt the office with 426 objects in Blender. To work out how to get Bernard round the desk, the browser uses a much simpler description of the same room.

The exporter supplies the limits of the floor and a set of rectangles that Bernard can’t walk through. The browser checks whether he has a straight run to his destination. If he hasn’t, it can use the corners of those obstacles to find a way round. The desk can have as many drawers as it likes.

## Integrating the rooms into one game

Each team had its own Git worktree, a separate checkout where it could edit files and run the game without disturbing another team’s build. There were occasions when I’d be told something was finished, go back to the game and find absolutely no sign of it.

The changes were sitting on separate branches. I’d found a way for several teams to work independently and given myself the job of chasing them all up afterwards.

I asked the supervisor to take responsibility for getting those changes integrated. We added a shared queue and a handoff for each assignment. This excerpt from the later workspace `AGENTS.md` describes what had to come back.

```text
Include the repository, exact
worktree path and branch, full
baseline SHA, ordered commit
SHAs, tests and independent
review results, dependencies,
conflicts and remaining or
uncommitted work.
```

The supervisor could now compare the queue with the latest commit on each branch. If someone forgot to report back, there was still a way to find the work. And when two teams touched the same part of the game, one integrator had the job of putting the pieces together in the right order.

The rooms also had to work together at runtime. Clicking on the office door had to get Bernard across the lobby, load the office and put him in the right place on the other side.

The browser loads the opening and the lobby first, then starts fetching the other rooms in the background. If you send Bernard into the office while its assets are still downloading, the game waits for that same download. Three.js builds the scene when you first enter the room.

### Testing every doorway in both directions

We had two ways of getting Bernard to another room. You could click on an exit in the scene or pick a destination in the guest directory and have him walk there. A test that used the directory could pass even if a player couldn’t click on a particular door.

In the hallway, the team tested all five exits individually in a browser window 980 pixels wide. For each one, they clicked the exit, waited for Bernard to reach the next room and checked that he could get back.

For the whole mansion, the agents used the map to calculate a single route that crossed every doorway in both directions. A browser test followed that route using the directory, waiting for each room change before choosing the next destination.

After 40 crossings, Bernard was back in the lobby with all 20 views marked as visited.

## What the experiment showed

Dr. Fred’s office is probably the best answer to the question I started with. From the original camera angle, I could check the shape, colour and position of the desk against the drawing. Turn the camera and you’re looking at a side of the desk the artist never had to draw. Astra 6.3 had to infer how the rest of it might look and build the geometry to support that view.

What surprised me was how far we could take the work we’d done on a single room. The examples I’d picked in the lobby, and my reasons for picking them, gave an independent reviewer enough information to make similar decisions while several teams modelled the other rooms in parallel.

The first time I walked Bernard across the lobby, he stopped at the office door. Now I can walk him through it, turn the camera and send him round to the side of the desk that was never in the drawing.

---

*This is a free, unofficial fan experiment with no ads, purchases or monetisation. It is not affiliated with, endorsed by or sponsored by Lucasfilm, Disney or Double Fine Productions.*

LucasArts created *Day of the Tentacle*. Double Fine Productions developed *Day of the Tentacle Remastered*. *Day of the Tentacle* © & ™ Lucasfilm Ltd. The original characters, artwork, music and other third-party material belong to their respective rights holders. [Get the official game on Steam](https://store.steampowered.com/app/388210/Day_of_the_Tentacle_Remastered/).

The browser build uses Three.js 0.160.1 and an adapted Reflector helper under the MIT licence. That licence applies to those components only.
