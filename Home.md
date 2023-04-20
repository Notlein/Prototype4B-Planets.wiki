# CART315
# PROTOTYPE 4


## Third iterative prototype
2023-04-14

For the last iteration, I will adjust for better lighting and less fog, and I will provide a 2D map accessible with "Tab".

### Gaming Hypothesis

Ultimately, I believe that the last element that was needed to orient the players through the game was the inclusion of a map with 'X' marks for spaceship parts, which I believe will allow a better understanding of the objectives. Therefore, all notes taken for this iteration will be focused around the user interaction with the map. Will the players experience the game more clearly now that this will be added ?

**

The map was added and I tried to push for an artistic style. Also, the lighting is better, the fog has been reduced by 75% and we can see the starry sky 😄 


### After playtesting

In the end, this last game hypothesis proved correct in assuming that the last element needed was the inclusion of a map. It did guide the players through a more linear and step-by-step process. However, it remained cryptic enough that it did not provide additional clues that would make the game easier.

On this last point, it is clear that some players expected a glowing icon to tell them where they were on the map and how far they were from the next part of the spaceship. To them, it didn't make sense that the player couldn't see themselves on a map, probably because of geolocation (Google Maps, Apple maps). However, when I made the map non-interactive, my intention was clearly to provide a feeling similar to a real paper map. This is also why the visual cues on the map are somewhat abstract and loosely integrated like a collage. In fact, one player said that it reminded them of a pirate map, which was kind of the point in the first place.

Another interesting point was that a couple of players were confused by the depiction of the alien on the first planet (on the map), as they thought it was them instead of an alien. Since some of the symbols were misinterpreted on the map, I would have to change some visual elements to make the semantics clearer.

Finally, one last comment was made by two testers, and that was the addition of a chime and/or a glow for the spaceship parts that are scattered around. While not a big deal, it would probably add some satisfaction when picking up the pieces.

Otherwise, the feedback was good and provided enough data to support the latter hypothesis. However, it should be noted that no player managed to complete the game and reach the end. One player did manage to find all 4 pieces before the time was up, though.

To conclude these iterations (for now), the current state of the game could be considered a sort of introduction or tutorial to a much larger game, which would include multiple alien solar systems, hyperspace travel, and probably some laser gun action, although in a limited capacity. The map should be an important element like the game booklet in the game '[Tunic](https://fr.wikipedia.org/wiki/Tunic)', providing clues, secrets and directions to achieve the game objectives without being obvious. That map should also be expansive and provide the player with a giant colorfoul canvas that could be printed on completion.



***


## Second iterative prototype
2023-03-31

For the second iteration, I chose to mainly focus on bug fixing, mood building and NPC interaction.

### Gaming Hypothesis

Will the addition of tunnels provide new ways to explore the planets or travel between them. Will the players get disoriented by the new variable gravity that depends on the planet size. Also, now that NPCs are talking, the spaceship parts pickable and  will the players be encouraged to finish the game rather than just exploring ?

**

I have added texts for all aliens as well as a spaceship part next to them. A starting screen and a final scene once you go back to your spaceship with all 4 parts have been added to provide a sense of completion. Other than that, this week was mostly spent on bug fixes 


### After playtesting

The first observation is that the addition of NPCs, parts and texts adds a lot of life to the game and gives a good sense of semi-linear exploration. However, it's not enough to really engage players in any form of spaceship parts quest. Even with the objective reminder at the top of the screen, about half of the players ended up just wanting to explore the planets, rather than pursue the actual objective. Some players wanted more obvious ways to indicate where to go, such as an arrow-shaped pointer, but I feel like providing obvious ways to guide players would go against the "hide and seek" component of the 360 exploration genre I'm trying to build. One player suggested making the pickup parts shiny. This, along with a help menu that you can look at ('Tab'), would probably be a good solution to the problem of exploration versus goal completion. Also, no player managed to reach the end of the game by collecting all 4 pieces within 7 minutes.

Another interesting observation regarding exploration is that adding a darker tone to the game also added an interesting mechanic around the dark side of planets. I could imagine a later iteration that includes planets orbiting a sun (or several), so the shadowed part could change on some planets depending on their revolution and orbit. This shadow part could be used to hide things, but also as a death mechanic.

In this prototype, the difference in gravity between the planets ended up being overdone, as the small planet had an overpowering jump that ended up disorienting the players. What happens is that the players end up floating in the air for a while after they jump with the small planet's gravity. They have to wait a while before they come down and touch the ground. In this floating state, the player can neither act nor have any control, which makes the experience unpleasant, disorienting but also useless from a gameplay point of view. Different gravities should be tested on each planet to see which one would work best in the context of the planet, regardless of its mass. Therefore, the little planet's gravity, for example, should be toned down, even though the smaller gravity would make it look more 'realistic'.

As for adding tunnels, no player ended up using them naturally in the flow of the game, since no one could get to that point (tunnels are used once you have all 4 parts and are on the high gravity planet. This part of my previous hypothesis has not been answered yet.

In terms of performance, there seems to be some lag between the moment you click 'play' in the home menu and the moment the main scene starts. Another important detail is that placing the restart button next to the camera switch button is not a good idea, as a player may want to switch cameras and end up pressing the restart button, which is more than a slight annoyance.

Another problem is that it is possible to clip through planets if the players get stuck between two converging colliders (the planet's and an object's, such as the spaceship). If the player ends up clipping through the planet, they will be stuck in the centre for a while, but will eventually come up to the surface for some reason. I need to check if there is a way to provide more powerful colliders to prevent this from happening.

Other things to add for the latest prototype: 
- Animations for player movement, more NPCs
- Provide a drawn map of objectives that can be opened with 'Tab'.
- Find a way to unblock the Y-axis of the camera
- If possible, little animation for players who finish the game
- Stronger contrast in lighting and use of shadow fog
- (Maybe) add a death mechanism for the shaded part of a planet (could be done with a line of sight for the sun/light source).



***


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
- Also, I need to normalize the music, since some songs are louder than others.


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


