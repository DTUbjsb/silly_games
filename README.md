# silly_games
Small silly js/html games for kids. Mainly in Danish or teaching Danish->English

Page: https://dtubjsb.github.io/silly_games/unicorn-adventure/

## Unicorn Adventure

`unicorn-adventure/` is an unfinished browser-based educational RPG built with Phaser 3. Run it from a local HTTP server (rather than opening the HTML file directly), because the game loads ES modules and JSON data.

Before playing, both players enter their names and choose their ages, genders and hair colors on the landing page. Gender and hair color select the matching player sprite throughout the world and mini-games. These choices and game progress are stored in the browser in save-file version 2; resetting progress returns to the landing page with the player choices retained.

Opened guardian gates and the story victories remain open across browser sessions. Resetting clears this progress and generates a new seeded terrain layout and collectible arrangement; landmarks, region boundaries and guarded routes stay in place so the story remains playable. A saved layout remains the same until the next reset.

Question difficulty follows the active player's age: ages 4–6 use level 1, 7–8 level 2, 9–10 level 3, 11–12 level 4, and 13–18 level 5.

To run the game-rules regression checks, start the same server and open `tests/index.html` beneath the game URL. The tests use the same Phaser CDN as the game.

For hands-on testing without story progression, open `tests/minigames.html` beneath the game URL. Choose a mini-game and player age, then start or restart it directly. This launcher uses test characters and equipment and does not change saved adventure progress.

### Current gameplay

#### World and progression

- Explore the original 128 × 96 tile world and a new 32-tile-wide western region behind a solid wall. Forest walls and water are blocked.
- Investigate the lava-filled ravine in the western wall with **MELLEMRUM**. Bring two rescued unicorns, two collected saddles, and two collected pairs of wings, then answer an age-appropriate question to open the flight. Press **MELLEMRUM** to begin and climb; survive for 20 seconds, avoiding lava and flying pterodactyls with the leading rider while the second rider follows safely. Five hits end the attempt, switch players, and leave the question unfinished. Winning takes both riders to the other side. The solid wall remains closed, so crossing back requires another question and flight.
- A boat on the south shore of the starter-zone lake leads to an island. Answer a question and steer with **WASD** or the arrow keys, avoiding jumping fish and a lake monster for 18 seconds. Three hits end the attempt, switch players and leave the question unfinished. On success both players reach the island, where they can pick up a flashlight. Use the boat on the island to return to the shore.
- A hole in the northern wall leads through a cave to a darker, tree-filled northern region. The flashlight from the island is required instead of unicorns or equipment; each crossing still requires a question. In the cave, move with **A/D** or the arrow keys and jump with **MELLEMRUM**, **W** or the up arrow. Cross the full distance, jumping between platforms and avoiding ghosts and skeletons. The leader can lose five lives; falling returns the pair to the last landing. Losing switches players and leaves the question unfinished.
- Three dark-brown unicorns and twelve dark accessories await in the north. A troll guards a closed forest containing one unicorn and a complete accessory set; the others are scattered outside. Every 30–60 seconds of northern exploration, a witch appears with a question and one of four rotating maze layouts: move with **WASD** or the arrow keys and reach the exit before she catches you. A black cat also pursues you; if it catches you, alternate left and right five times each to escape and make it flee temporarily. If the witch catches you, the other player takes a turn and the question remains unfinished. The encounter clock pauses during other interactions and starts over when leaving the north.
- An evil wizard guards the southern wall and a grassy region. Bring one unicorn from each of the original, rainbow, dark and volcanic groups, plus four each of stickers, wings, hats and saddles. Answer an age-appropriate question, then play together: one player fires the four unicorns' beams using **1–4**, with at most two beams in flight at once, while the other moves both girls with **WASD** or the arrow keys to dodge the wizard's stars. The unicorns wear a random selection of collected accessories without changing their stable equipment. Seven hits defeat the wizard; five shared hits on the girls lose the attempt. Victory opens the passage in both directions across reloads until the game is reset.
- A warrior princess wanders in the south. Answer her question, then practice with wooden swords: move with **A/D** or the left/right arrows, jump with **W** or the up arrow, and swing with **MELLEMRUM**. Five hits win; five hits on the player lose the attempt and switch turns. On victory she follows the players, including into the stable, and two bow-and-arrow sets appear in the southern region with their own tool counter. Unlocked and collected bows persist across reloads; like the red cat, the princess must be befriended again after reloading.
- In the southern dragon's den, bring the warrior princess and both bow-and-arrow sets. Answer one age-appropriate question each in maths, English, logic and reading before the cooperative fight. Use the mouse to aim from between the archers in the left corner and press **MELLEMRUM** to fire alternating, parallel arrows at the moving head; arrows do not damage the paws. The other player moves the princess with the arrow keys, automatically striking the head or paws with her sword when close. Together deal 50 hits while avoiding 15 fireball hits on the princess. Winning rescues the prince, who returns to the queen near the stable; the den is empty and celebrates their happy ending. The rescue survives reloads until reset. Losing switches players and leaves the questions unfinished.
- Near the stable, an old queen tells the players about her abducted son, the dragon's lair to the south, and the warrior princess who can help.
- Ten little guide gnomes stand near the starting area, crossings and later regions. They offer progression-aware hints for finding the unicorns, tools, wizard, princess and dragon, followed by a joke. After each victory, the gnome near the wizard or dragon offers a replay of that battle without changing story progress.
- With two collected saddles and two white and/or rainbow unicorns, press **MELLEMRUM** away from an interaction to ride the qualifying unicorns and move 50% faster for 2 seconds. Two dark unicorns instead give 50% faster movement for 4 seconds; two volcanic unicorns give 100% faster movement for 4 seconds. The strongest qualifying pair wins. All tiers require the two collected saddles, not equipped saddles. A bar at the bottom of the map shows the riding pair and boost duration, empties during the boost, and refills over the remaining 8 or 6 seconds; it glows when ready. A 10-second cooldown starts on activation; boost and cooldown timers pause during dialogue and other scenes. Interactions take priority over the boost, which only applies on the world map.
- East of the wall lies a volcanic region with three red-orange unicorns and twelve accessories. Find two pairs of lava-resistant boots south of the troll's bridge in the western region; the lava crossing gives directions when the boots are missing. Bring both pairs to the crossing, answer a question and gather five bridge pieces while avoiding embers; reach the exit to cross. The return journey requires another question and crossing. Two guardians protect separate enclosures with questions followed by a crystal hunt or an ordered rune challenge. Every 30–60 seconds of exploration the volcano erupts: answer a question and avoid embers for 15 seconds. Three hits end an attempt and switch players. The eruption clock pauses during interactions and resets on leaving the region.
- A little red cat wanders the volcanic region. Talk to her and answer her question, then use **WASD** or the arrow keys to catch her in one of four rotating maze layouts before she reaches the exit. If she escapes, the other player takes a turn and she reappears far away in the volcanic region for another attempt. Once caught, she follows the players, including into the stable, and meows every 10–15 seconds. Her encounter and companionship reset with the other world interactions on reload.
- West of the wall, discover three long-horned rainbow unicorns and twelve matching accessories. Iris guards a forest with one unicorn and four accessories, and a troll guards a river leading to another unicorn and four accessories; the rest are scattered around the region. Both guardians use the same question and minigame rules as the other fairies and trolls.
- A troll guards each river crossing. Answer its question, then collect seven apples while dodging rocks to open the bridge. Move with the arrow keys or **WASD**; three rock hits end the attempt, switch players, and leave the question and bridge unfinished.
- The fairies Flora and Luna each guard the only entrance to a forest containing an accessory. Answer a randomly selected question suited to the active player's age, then play the mosquito chase to open the entrance. Aim the wand with the mouse and press **MELLEMRUM** for one star at a time. Hit 10 mosquitoes to win; if more than 20 get through, the other player takes a turn and must answer another question. Luna's forest is across the troll's bridge.

#### Controls and turns

- Move the active child with the arrow keys or **WASD**. Press **T** to switch the leader; the other child follows. Walk up to an NPC and press **MELLEMRUM** to interact.
- Turns switch automatically at four points: each correctly completed question counts as two points, and each collected accessory counts as one. Manual switches preserve each player's unfinished count; an automatic switch resets the outgoing player's count. A brief pop-up announces each change.
- Above the game window, the reset and turn controls are on the left, the four unicorn-family counters are in the middle, and accessory and tool counters are on the right. The flashlight, pairs of lava boots, and bow-and-arrow sets have separate counters; accessories are counted separately as stickers, saddles, wings, and hats.

#### Sound and atmosphere

- Correct answers, footsteps on the map, approaching NPCs, troll and fairy interactions, unicorn encounters, every accessory pickup, equipping accessories, and all minigames have sound effects. The lake crossing has its own music, paddling, fish splashes, monster and outcome sounds; mosquitoes buzz while present, and the troll and flight games also have music. Browser audio may require a click or keypress before it starts.
- The starting area has cheerful background music, while the northern and volcanic regions have their own ominous themes. Music follows the active player and pauses when the world is paused for a question, minigame, or stable visit.

#### Collections, stable, and saving

- Find fifteen unicorns and 60 accessories around the map: fifteen hats, fifteen saddles, fifteen stickers, and fifteen pairs of wings. Each unicorn encounter starts a challenge; answer correctly to add it to the collection. Pick up accessories by walking over them. The HUD tracks both collections.
- Visit the stable in the upper-left corner near the starting area by walking up to it and pressing **MELLEMRUM**. Walk up to a rescued unicorn and press **MELLEMRUM** to see its portrait. Choose a category to equip or remove collected stickers, saddles, wings, or hats and crowns. Equipped items are also visible on the unicorns in the stable. Each accessory can be worn by one unicorn at a time; choosing it on another unicorn moves it. Close the panel with **ESC** or the button. Return to the world through the stable exit.
- Rescued unicorns, accessories, the flashlight, lava boots, and equipped assignments are saved in the browser's local storage across reloads and new playthroughs on the same browser and origin. They do not reappear as pickups; clearing browser site data removes the collection.
- Use **Nulstil spil** in the upper-left corner of the world to start over. After confirmation, the saved collection and equipment are cleared and the world, gates, and quests reset. Paths, flowers and scattered northern trees change, and outdoor unicorns and accessories are reshuffled within their existing progression regions; forest contents remain in place. The layout is saved across reloads. Existing collections without a saved layout retain their original positions until reset.

#### Challenges and difficulty

- Challenges are presented as story events and include age-scaled reading, math, English, and logic questions. Answer choices are rotated for each presentation, giving each position an equal chance of containing the correct answer.
- Minigame opponents and moving hazards are 10% slower for the active player under seven, unchanged at seven, and 10% faster from age eight. Player controls and fixed-duration objectives are unchanged. In the rune puzzle, avoid sparks launched from the small volcano while collecting the runes in order; three hits lose the attempt.
- Levels 1 and 2 each have 24 reading, 24 math, 24 logic, and 12 English questions. Some questions are reserved for specific guardians, so the mix in randomly selected encounters differs from these totals.
- Unicorn and fairy encounters choose randomly from challenges suited to the active player's age, avoiding previously solved questions when possible. Fairies also avoid their most recent question when possible. Troll challenges remain fixed; suitable questions can repeat if the available pool is exhausted.

### What is not finished yet

- This is a small prototype with a test map and sample characters, NPCs, quests, collectibles, and challenges.
- Challenge history, unfinished quests, and companion state are held in memory and reset when the page is reloaded. Opened gates, their completed guardian quests, the southern passage and the dragon rescue are saved and restored. Gates opened before gate persistence was added were not recorded and must be opened again.

### To-do:

- Accessory manager for each player. Accessories are not shared, so the player picking up an accessory can decide whether to use it on a unicorn. Unicorns should maybe stay shared?
- Accesories to decorate Stable?
