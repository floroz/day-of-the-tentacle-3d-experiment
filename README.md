# Day of the Tentacle 3D experiment

Would Edison Mansion’s crooked rooms still look right if I moved the camera?

I used Codex and Astra 6.3 to find out. I picked frames from a walkthrough of *Day of the Tentacle* and asked the agents to build a mansion I could walk through in a desktop browser. I ruled out flat backdrops. I wanted to see the rooms from angles the original frames didn’t show.

I split the work across parallel Codex sessions and gave each one a specific job. I made one agent the supervisor, responsible for assigning small batches of work and keeping teams from editing the same files.

The agents wrote Python scripts to model the rooms and characters in Blender. Three.js renders the exported geometry in real time using WebGL 2.

Take the flier in the lobby. One team animated Bernard reaching for it. Another built his inventory. They had to agree on when the flier should leave the rack and appear in his inventory. I had separate agents test the interaction in the browser. They pressed Escape just before he touched the flier and checked that it stayed in the rack.

I gave independent reviewers the authority to accept work or send it back without waiting for me. In the honeymoon suite, a reviewer spotted a bare pillow. The yellow sweater appeared a beat too late, after the sleeping guest had rolled off the bed. The agents fixed the timing. Now you see the sweater as he rolls, but you can only pick it up once he lands.

## Inside the mansion

The original game frame gave each team a starting point. The first test was how closely the browser view matched it. The next was what happened when the camera moved.

## Credits and disclaimer

This free, unofficial fan experiment covers part of the present-day mansion. It has no ads, purchases or monetization. It is not affiliated with, endorsed by or sponsored by Lucasfilm, Disney or Double Fine Productions.

LucasArts created *Day of the Tentacle*. Double Fine Productions developed *Day of the Tentacle Remastered*. *Day of the Tentacle* © & ™ Lucasfilm Ltd. The original characters, artwork, music and other third-party material belong to their respective rights holders.

[Get the official game on Steam](https://store.steampowered.com/app/388210/Day_of_the_Tentacle_Remastered/).

The browser build uses Three.js 0.160.1 and an adapted Reflector helper under the MIT license. That license applies to those components only.
