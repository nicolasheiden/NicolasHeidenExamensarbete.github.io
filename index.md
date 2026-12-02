# Nicolas Heiden Thesis Report

## Creating the movement System from the Mistborn book series

![Vin](ThesisImages/Vin.jfif)

## 1 Introduction (Inledning)
My name is Nicolas Heiden, and one aspect of games that I really enjoy immersing myself in is their movement systems. Movement is often intended as a means of getting the player from point A to point B, but when depth and complexity are introduced, it can evolve from a simple means of traversal into a pivotal mechanic that elevates the entire game experience. There are some games whose identity is so closely tied to their movement systems, games like Assassin's Creed, Spider-man, Batman Arkham series, or any of the 3D Super Mario games. The creativity and agency these systems give players allow them to solve problems in unique ways, adding another dimension of challenge and skill expression that I find particularly exciting.

I started developing an interest in fantasy literature sometime in 2025. I had heard that Brandon Sanderson's Mistborn series was a good starting point, with its intriguing premise: "What if the dark lord won and then ruled for 1,000 years?" Another appealing aspect was that Sanderson had written several other series that I could explore if I enjoyed his writing style. I started with Mistborn: The Final Empire, the first book in the series, and immediately fell in love with its world, characters, and especially its magic system, called Allomancy. The world was dark and grim, with constant ashfall from giant volcanoes and a mystical mist that would appear at night. What fascinated me most was not only the magic itself, but how the characters used it to traverse and interact with the world around them. For traversal, they primarily used Steelpushing to push against metal objects, propelling themselves or the objects, and Ironpulling to pull metal objects towards themselves or pull themselves towards the objects. An important part of the books' movement is the use of metal coins as anchors for Steelpushing. By placing or dropping a coin and pushing against it, characters can propel themselves through the environment, making coins one of the primary tools used for traversal in the world of Mistborn.

The movement system in Mistborn is distinctive and becomes increasingly intricate as more of the Allomantic powers are combined. Ironpulling can feel similar to web-swinging in Spider-Man, allowing the player to pull themselves towards a target while airborne. Combining this with Steelpushing can further increase their speed and create more dynamic movement, allowing the player to chain these abilities together in creative ways. This is why I find so much potential in this system. The skill expression involved in balancing momentum, looking for anchors, creating your own anchors, and stylishly zipping through the world creates an incredibly satisfying movement experience. It is this combination of freedom, creativity, and mastery that I wanted to explore through the development of my own game.


## 2 Thesis Question (Frågeställning)
### How can the Magic system from Mistborn be implemented to create a dynamic traversal system in a 3D game?

## 3 Research
When it came to researching the topic, I started by looking for other Mistborn fan games that had been made. There turned out to be very few, with some being 2D games and others not quite matching the kind of gameplay I envisioned for a Mistborn game. I therefore started looking at other games that I wanted my game to take inspiration from, such as Spider-Man (PS4), Batman: Arkham City, and Assassin's Creed. One game that I remember particularly enjoying in terms of game feel was an Attack on Titan fan game made in Unity. The game placed the player in a city filled with enemies and allowed them to learn how to maneuver through the environment using the tools provided. It was brutally difficult, but learning how to control acceleration and where to place your hookshots to navigate the environment was incredibly satisfying. This was something I wanted to capture in my own game as well, creating a movement system where players are rewarded for learning the mechanics, improving their control, and mastering the movement.

The world of Mistborn has a very distinct visual identity, with its dark, gothic atmosphere. Recreating that atmosphere was something I really wanted to attempt. To help achieve this, I looked at concept art, maps, official artwork, and revisited descriptions of the world from the books to get a better understanding of how I wanted my game to look. Bringing this world to life also meant deciding which game engine to use. Unreal Engine was an option if I wanted to prioritize graphical fidelity, but Unity was an engine I was more familiar with from a programming perspective and could still produce the visual quality I wanted. I ultimately decided to use Unity, a choice I am happy with.

One of the most important aspects I wanted to focus on was how the player moved while airborne, both when using the magic abilities and when moving without them. I looked once again at Spider-Man, as it allowed the player to maintain a great deal of control over their movement while in the air. This was something I wanted to replicate in my own game, as I felt that maintaining control of the player while airborne would be important for making the movement feel enjoyable. I wanted the player to retain the ability to influence their movement even when they had no metal anchors to use their magic abilities on, rather than simply carrying too much momentum and being unable to control where they were going.

Through my research, I identified several aspects that I wanted to prioritize when developing my game. I wanted movement to feel fluid and fast, while still requiring the player to learn and master the mechanics. I also wanted the environment to play an important role in traversal, encouraging the player to look for opportunities to use their abilities creatively rather than simply following a predetermined path. Visually, I wanted to capture the dark atmosphere of Mistborn while creating my own interpretation of its world. These ideas would serve as the foundation for the design and development of my game.

![LuthadelCity](ThesisImages/LuthadelCity.webp)
<img src="ThesisImages/Luthadel-map.jpg" alt="Luthadel map" width="600">



## 4 Process (Kunskapsförmedling)
After deciding on a game engine, I began by setting up a GitHub repository to keep track of my progress and creating the project in Unity. I started with a 3D environment and Unity's Third Person Controller, which provided basic movement functionality, including walking, looking around, jumping, and some basic animations. The controller also provided a starting point for implementing my own movement mechanics, as its scripts could be modified to adjust variables and physics to better suit the needs of my game.

One important aspect of Mistborn is the Allomantic line, which connects an Allomancer to the metal objects they can manipulate with their abilities. In the books, these lines are depicted as thin blue lines extending from the user towards nearby metal objects. To recreate this visual, I decided to use Unity's Line Renderer. Each metal object that the player can interact with was given a Line Renderer component.

I created a list called nearbyMetalObjects to keep track of metal objects within the player's range. When an object on the "Metal" layer enters the player's spherical trigger collider, it is added to the list. When it leaves the collider, it is removed. The Line Renderer then draws a line between each nearby metal object and the player. The line's width and color are controlled by variables in the player's AllomancyMovement script, making the appearance of the Allomantic lines consistent and easy to adjust through Unity's Inspector.

<img src="ThesisImages/BasicLine.png" alt="Allomancy line" width="376">

After finishing the Allomantic line system, it was time to start working on the main movement abilities: Steelpushing and Ironpulling. I began with Steelpushing, as I expected it to be the more complicated ability and the one the player would use most frequently. My initial approach was to have the system continuously check the player's movement direction and determine the opposite direction. This would be used to find a suitable metal object to push against.

I also needed to account for situations where the player was not moving or was jumping. If the player was standing still, the movement direction would be treated as pointing straight upwards. When jumping, the direction would also point upwards, but if the player was moving horizontally at the same time, the direction would become diagonal to account for both vertical and horizontal movement. I used a yellow debug arrow to visualize this calculated direction, making it easier to understand and adjust the system during development. The AllomancyMovement script would then go through the nearbyMetalObjects list and compare the direction of each metal object relative to the player with the calculated opposite movement direction. The object that best matched this direction would be selected as the anchor, allowing the player to Steelpush against it. To make the selected anchor easier to identify, I changed its Line Renderer color from light blue to dark blue.

<img src="ThesisImages/LineandYellowArrow.png" alt="Yellow Arrow debug" width="376">
<img src="ThesisImages/SteelPushExample.gif" alt="Steel Push example">


Moving on to Ironpulling, my approach was similar to Steelpushing in that I used the nearbyMetalObjects list to determine which objects the player could interact with. However, instead of selecting the object that best matched the opposite direction of the player's movement, Ironpulling would use the metal object the player was currently looking at. When the player activated Ironpulling, that object would be locked in as the pull anchor and remain selected until the player released the input.

To make it clear which object was being targeted, I changed the Line Renderer color to purple when the player was looking at a valid metal object. When Ironpulling was activated, the line would change to green to indicate that the object had been locked in as the pull anchor.

<img src="ThesisImages/IronPullGif.gif" alt="iron pull example">

Coins are an important part of Mistborn, serving as currency, weapons, and a means of traversal. I wanted to use them in my game as an easily accessible resource for Steelpushing and Ironpulling. To achieve this, I created a function called SpawnCoin, which spawns a coin at the player's feet. The player can then Steelpush against the coin or Ironpull towards it.

During development, I encountered an issue where spawned coins did not inherit the player's velocity. This meant that if a coin was spawned while the player was airborne, it would have no initial velocity and simply fall straight down. This was not the behaviour I wanted, as I wanted coins to feel like an extension of the player's movement. I decided to launch each spawned coin in the opposite direction of the player's movement, using the direction indicated by the yellow debug arrow and a velocity based on the player's current speed. This allowed coins to be used as a way to control momentum, either by spawning one in front of the player to slow down or by spawning one behind the player to accelerate further.

Another feature from Mistborn I wanted to implement was retrieving the coins that had been dropped. I made a function called SuckCoins which would shoot all the nearby coins towards the player and then be added to their coint count. The coins needed to fly fast because otherwise if the player was moving faster than the coins they would never reach the player and get destroyed. I set their speed to a high number which worked fine.
<img src="ThesisImages/SpawnAndSuckCoin.gif" alt="spawn and suck coin example">
<img src="ThesisImages/SuckCoinFunction.png" alt="Suck Coin code">

In Mistborn, the ability to push or pull on metal objects is affected by their weight and whether they are anchored to something. If an object weighs less than the Allomancer, pulling on it would cause the object to move towards them, while pushing against it would cause the object to move away rather than propel the Allomancer. However, I felt that implementing these rules would clash with the movement system I wanted to create. It would also add considerable complexity, both in terms of implementation and in how the player would need to learn and use the mechanics. I therefore decided to simplify the system so that Steelpushing and Ironpulling would always move the player, regardless of the object's weight or whether it was anchored. This allowed me to focus on creating a more fluid and accessible movement system.

After implementing the main movement abilities, the next step was to refine the movement system and make the world feel more like Mistborn.

I started with the mist, which is described in the books as white to light blue in colour and swirling around Allomancers as they use their abilities. I wanted to recreate this effect in my game. Unity has a built-in fog system, but it did not provide the kind of mist effect I was looking for. I first experimented with a particle system that covered the entire map, but I was not satisfied with the result. I eventually settled on creating a shader that surrounded the player and followed them as they moved. This worked well, and I added several variables that could be adjusted through the Inspector to fine-tune its appearance.

However, the shader alone did not make the mist swirl around the player. To achieve this, I created a new script attached to the player called MistPlayerInteraction. This script sends the player's position and velocity to the shader, allowing the mist to swirl around the player based on their movement speed. This helped create the effect of the mist reacting to the player's movement and Allomantic abilities.

I also wanted to recreate the ashfall that is so integral to the world of Mistborn. I approached this in a similar way to the mist, creating a shader that generates small ash flakes around the player and follows them as they move through the environment. However, due to the high speeds the player could reach, the ash flakes would often move off-screen before they could be seen clearly. To address this, I increased their size and adjusted their spawn position so that they would appear further ahead of the player. This made the ash more visible during fast movement, and I was happy with the result.

<img src="ThesisImages/MistTwirl.gif" alt="Mist Twirls">

One of the first things that comes to mind when thinking about Mistborn is the Mist Cloak, the iconic cloak seen flowing behind Mistborn as they fly through the city. I wanted to recreate this look for my player character.

My initial approach was to create a segmented cloak using constraints and a fully physics-based system. However, this caused several problems, including frequent glitches and flickering. I decided to try Unity's Cloth component instead. By applying it to a plane, I could assign different weights to its vertices, controlling how freely each part of the cloth could move. I locked the vertices at the top of the cloak in place and gradually gave the lower sections more freedom to move. This resulted in a single, solid cloak that behaved much more naturally. Adding capsule colliders to the player character, which the cloth could collide with, improved the result further. Finally, I scaled down the cloth, duplicated it, and arranged the pieces across the player's shoulders to create the layered appearance of a Mist Cloak.



<img src="ThesisImages/VinMistcloak.jpg" alt="Vin's Mistcloak"> <img src="ThesisImages/MistCloakingame.png" alt="My Mistcloak">

With the main movement mechanics and visual elements implemented, the core of the game was in place. The different systems were brought together to create a Mistborn-inspired traversal experience, combining Steelpushing, Ironpulling, and the visual atmosphere of the world.

## 5 Showcase
<img src="ThesisImages/KredikShaw.png" alt="Kredik Shaw">
<img src="ThesisImages/SpeedLines.png" alt="Some Speed lines">
<img src="ThesisImages/CloakandJump.gif" alt="CloakMovement">
<img src="ThesisImages/AllomanticLineToCoin.png" alt="LineToCoin">
<video controls><source src="ThesisImages/ObstacleCourseVid.mp4" type="video/mp4">Your browser does not support the video tag.</video>

## 6 Reflection
During this project, I hoped to create something that, when shown to someone familiar with Mistborn, would make them say, "Hey, isn't that Mistborn?" I believe I may have achieved that. I feel that Steelpushing and Ironpulling work really well individually, but they could have better synergies. Currently, it often feels like the player uses one ability or the other, when there should be opportunities to use both at the same time. Looking back, I think focusing more on how the abilities interact with each other could have made the movement system feel even more dynamic and creative.

I am quite proud of the speed lines and the mist, as I think they look good and help sell the feeling of moving at high speed. The Mist Cloak, however, still jitters more than I would have liked when the player is flying. I managed to make it less distracting, but if I were to continue working on the project, I would like to investigate how to improve the cloth simulation and make it behave more consistently during fast movement. I am not an artist and I feel that having a dedicated artist would go along way for a project like this.

If I continued developing the game, one feature I would especially like to add is the ability to lodge a coin into the side of a building and pull myself towards it. I believe this would open up a lot of creative possibilities and give the player more control over how they navigate the environment. Adding combat and enemies would also be exciting. Using coins as projectiles is an important part of Mistborn, and characters who specialize in this technique are known as Coinshots. I would also love to introduce weapons such as the protagonist's obsidian daggers and the antagonist's obsidian axes.

Allomancy is not the only magic system in Mistborn, so exploring other forms of magic, as well as expanding the range of Allomantic abilities beyond Steelpushing and Ironpulling, would be an interesting direction for future development. Looking back, I think the project has given me a good foundation for exploring how a fictional magic system can be translated into a movement-focused game, while leaving plenty of room for further experimentation.

<img src="ThesisImages/VinAndKelsier.webp" alt="The Gang">