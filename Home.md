# CART315
# PROTOTYPE 4

## First iterative prototype
2023-03-24

I chose my fourth prototype to pursue further iterations. I have corrected some of the problems, such as the angle of the camera (30->40). The lava planet now kills the player properly and reloads the scene. I also have corrected some minor bugs with gravity shifting.

### Gaming Hypothesis

Are players going to want to stay on a planet depending on the mood/music they are exposed to? Also, by distributing the NPCs scarcely, can the game become some form of 'hide and seek'? Finally, which camera angle would work better for spherical exploration?

**

I will be adding 3 different camera angles to provide the players with choices : the standard third person view, the first person view and a view from the top which follows the player around. Also, the NPCs will be meticulously placed in more or less hidden spots, so that it provides some sort of goal (the npcs could provide spaceship parts in a future iteration).

### Before playtesting

Each camera angles were adjusted to provide comfort in the spherical exploration. The player can switch between the three camera modes with 'T'. They can also now reset the scene with 'R'. The soundtracks were assigned to each planet and switch depending on which planet you're on. There is one NPC per planet, hidden within the environment. The goal will be for the players to find them. 

**

### After playtesting

Interestingly, there was a wide range of responses when I asked each player near the end of the playtest which planet they liked or identified with the most. The first planet was chosen for its small crashed spaceship, to which I have yet to add a collider. Another player chose the second planet for its soothing lofi music. This player also mentioned that a small planet feels safer, while a large planet feels more hostile. Another player preferred the third planet (the rocky desert) for its alien flora. Even the giant, hostile city ended up being the favorite of one of the testers. This means that I should consider each planet equally in terms of quality and interactions to offer something for everyone.

Finding the NPC on each planet was enough in most cases to keep the players entertained while providing some form of challenge with the spatial orientation. However, I should add a side menu that can be opened/closed with a key ('Tab' for example), as this would provide a good way to keep track of the current objectives and the NPC that was found. It can also be an opportunity to add more objectives in the menu. By the way, one of the problems is that most players seem to quickly lose sight of the objectives and prefer to explore the planets freely, so this "sidebar" could be useful to guide them.

This iteration of the game also revealed how multiple camera angles could be used depending on the context. Of the three camera angles, the most oppressive was the first-person view. Perhaps it can be useful in tunnels, where both the third-person view and the overhead views are inappropriate for the situation. Otherwise, the initial third-person view seems to be the preferred angle, especially when jumping to a new planet, since distance can sometimes be difficult to gauge. As for the top view, it has proven to be useful for scanning the surroundings, as it allows the players to have a more general view of what is around them. For now, all 3 camera angles can be used as there is no overlap in their respective usefulness, so there is no need to remove them.

In the end, I would need to fix some things for the next iteration, as mentioned by the players: 
- One important detail is to reduce the camera damping by a factor of 2 to 1.5. 
- The spherical gravity should be attached to a gravity field, rather than the planet's collider. One solution would be to add a second, slightly larger collider (trigger) around the sphere. This would also increase the distance between each planets.
- NPCs **absolutely** need a way to interact with the player for the next iteration. There is no way around.
- Also, many objects need mesh colliders, so this needs to be added on almost every prefabs to avoid clipping.
- One annoyance is that some players really want to be able to look up and down on the Y-axis, so providing about 20-30 degrees of freedom vertically would probably do the trick.
- Orbiting planets could also be a form of mechanism to add. To be tested.

Interestingly enough, there was a lot of different answers when I asked each player, towards the end of playtest, which planet they liked the most or to which they identified the most. The first planet was selected for its little spaceship that crashed, and which I still need to add a collider to. Another player chose the second planet for its calming lofi music. Also, this player mentionned that a smaller planet feels more secure, while a larger planet feels more hostile. The third planet (the rocky desert) was another player's preferred vibe because of the alien flora. Even the giant hostile city ended up being the favourite of one of the testers. This means that I should consider each planets equally in terms of quality and interactions so I can provide something for everyone.

Finding the NPC on each planet was enough in most cases to entertain the players while providing some form of challenge with the spatial orientation. However, I should be adding a side menu that can be opened/closed with a key ('Tab' for example), since this would provide a nice way to keep track of current objectives and which NPC was found. This can also be an opportunity to add more objectives within the menu. On this note, one problem is that most players seem to rapidly loose focus of the objectives and would rather explore the planets freely, so having this 'Sidebar' could be useful.

This iteration of the game also revealed how multiple camera angles could be used depending on the context. Between all 3 camera angles, the most opressive one was the first person view. Perhaps it can be useful in tunnels, where the third person and the top view are both inappropriate for the situation. Otherwise, the initial third person view seemed to be the preferred angle, especially when came the time to jump on a new planet since distance can sometimes be hard to evaluate. As for the top view, it proved useful to scan for things around, since it provided the players with a more general view of their surroundings. For now, all 3 camera angles can be included as there is no overlap in their respective utility.

Ultimately, I would need to fix some things for the next iteration, as mentionned by the players : 
- One important detail is to reduce the damping of the camera from a factor of 2, down to 1.5. 
- The spherical gravity needs to be attached to a gravity field, rather than the planet's collider. A solution would be to add a second collider (trigger) that is slightly larger around the planet. This would also allow more distance between planets.
- The NPCs **absolutely** need a way to interact with the player for the next iteration. No going around.
- Also, a lot of objects need mesh colliders, so this needs to be added on almost all components to prevent clipping.
- One annoyance is that some players really want to be able to look around on the Y-axis, so providing about 20-30 degrees of freedom vertically would probably do the trick.
- Orbiting planets could also be some form of mechanic to be added. To be tested.



***

## Exploration prototype
2023-03-17

For this prototype, I am going for an 'over-the-shoulder' camera that follows the player smoothly. I will also explore gravitational forces with tiny planets like the 'Mario Galaxy' game.

### Game Hypothesis

Will a mechanic of going around little planets and switching the gravity give a sense of wonder for the players? Will they be inclined to explore the subtleties of each planet (micro-exploration) or will they be attracted to exploring different planets (macro-exploration)? And very importantly, will the camera movements be smooth enough so that most players can enjoy the game without feeling nauseous in a 360 spatial environment?


First of all, the system of spherical gravity needs to be implemented and then reproduced so that the gravity switches when colliding with a new planet.
Also, different elements of mystery should be integrated into each planets, either to unlock a new planet or to provide other types of interactions.

The music should be different depending on the planet you're on.

Damping will be put on the camera with Cinemachine to test the smoothness.

For the prototype, 3 or 4 planets should be enough.

### Before playtesting

The gravity system works great and is explained both [HERE](https://www.youtube.com/watch?v=TicipSVT-T8) and [HERE](https://www.youtube.com/watch?v=UeqfHkfPNh4). The mechanic to switch planets is a bit simple but works flawlessly and while the player's character might get unbalanced on the occasion, it's nothing too distracting.
Five environments were done with more or less overlaps so that gravity can be switched while jumping on another planet. The addition of a tree bridging the gap between two planets has been provided. Only one song has been added. Each planet has its own environment : the 'giant' city on the hidden face of the big planet, the rocky desert with extraterrestrial flora, the molten lava natural satellite, the tiny planet with a forest, the snowy field with a crashed vessel (very possibly the main character's). No other interactions were added as of before playtesting.

### After playtesting

After playtesting, I can say that this prototype succeeded in both entertaining the players and answering most of the gaming hypothesis'.

First of all, the 360° spatial movements were greatly facilitated by the damping of the camera (Cinemachine) which follows the character smoothly, as not all players felt nauseous, only slightly disoriented in some cases. However, some players felt a certain degree of anxiety just by looking at the empty space and jumping towards it, for fear of falling into the void (L'appel du vide?). I think this is due to the camera angle, so it should be tilted a bit more towards the ground for the next iteration. Or maybe the camera should be reoriented entirely, since the top view could also work. To be explored further.

Also, the sense of wonder was there as all testers enjoyed the ability to smoothly change planets, explore small worlds, get lost in the futuristic city, watch the spaceship burn, etc. The only thing that was missing was some kind of interaction, as most of the time the players spent time on the gravity mechanics. When I asked the players (towards the end of the playtest) if they thought the game should include more fast-paced elements, the playtesters generally replied that it was not necessary. The sense of exploration is there and it just needs a little more life, like NPCs who would have parts for your spaceship so you can repair it, or maybe some combat-oriented elements, but it doesn't need much. The exploration is done mostly via all the details that appear on the player's path and it seems enough to engage the player's curiosity. However, for now, almost all players seemed to be done exploring around the 3-4 minute mark. So it definitely needs more content and probably more planets.

The game's pastel aesthetic and other textures were also appreciated and received good reviews. The low poly style works. When exploring the large planet with the city, a shadow reflection on the outer sphere that contains the game looks good, like another world behind a fog of war, or distorted clouds. The use of lighting and shadows in this compact world could provide another dimension to explore. Ultimately, the game needs more assets for the next iteration; might as well start to create my own. Also, the soundtrack needs to be changed for something more upbeat. The character's animation also need to be completed, although one player strangely liked that the character was just floating around.

One player said it reminded him of _Journey_, another _Grow Home_. But the best comment came from a player who said it reminded her of _The Little Prince_ story, which is a theme I could explore further.

For the next iteration, more interactions (as mentioned above) should be added so that players can really feel like they can explore and move through a story. NPCs should be scattered all over the place. Different types of quests (quest, delivery, combat) can be added depending on the planet. Also, since the player evolves into alien worlds, I could also use 'extraterrestrial' language which looks like nothing the player could remotely recognize to provide a sense of alienation. 


Comments from the playtest : 
- "I do not know what is happening, but this is cool!"
- "I feel like a goldfish."
- "Oh dear. Oooooohhh deaaaaaaarrr!" _*that person has a mild form of vertigo_
- "That is huuuuuuge."
- "Can I climb on these?"
- "Maybe a list of planets to explore would be a good idea."


