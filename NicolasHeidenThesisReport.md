# Nicolas Heiden Thesis Report

## Creating the movement System from the Mistborn book series

![Vin](ThesisImages/Vin.jfif)

## 1 Introduction
My name is Nicolas Heiden, and one aspect of games that I really enjoy immersing myself in is their movement systems. Movement is often intended as a means of getting the player from point A to point B, but when depth and complexity are introduced, it can evolve from a simple means of traversal into a pivotal mechanic that elevates the entire game experience. There are some games whose identity is so closely tied to their movement systems, games like Assassin's Creed, Spider-man, Batman Arkham series, or any of the 3D Super Mario games. The creativity and agency these systems give players allow them to solve problems in unique ways, adding another dimension of challenge and skill expression that I find particularly exciting.

I started developing an interest in fantasy literature sometime in 2025. I had heard that Brandon Sanderson's Mistborn series was a good starting point, with its intriguing premise: "What if the dark lord won and then ruled for 1,000 years?" Another appealing aspect was that Sanderson had written several other series that I could explore if I enjoyed his writing style. I started with Mistborn: The Final Empire, the first book in the series, and immediately fell in love with its world, characters, and especially its magic system, called Allomancy. The world was dark and grim, with constant ashfall from giant volcanoes and a mystical mist that would appear at night. What fascinated me most was not only the magic itself, but how the characters used it to traverse and interact with the world around them. For traversal, they primarily used Steelpushing to push against metal objects, propelling themselves or the objects, and Ironpulling to pull metal objects towards themselves or pull themselves towards the objects. An important part of the books' movement is the use of metal coins as anchors for Steelpushing. By placing or dropping a coin and pushing against it, characters can propel themselves through the environment, making coins one of the primary tools used for traversal in the world of Mistborn.

The movement system in Mistborn is distinctive and becomes increasingly intricate as more of the Allomantic powers are combined. Ironpulling can feel similar to web-swinging in Spider-Man, allowing the player to pull themselves towards a target while airborne. Combining this with Steelpushing can further increase their speed and create more dynamic movement, allowing the player to chain these abilities together in creative ways. This is why I find so much potential in this system. The skill expression involved in balancing momentum, looking for anchors, creating your own anchors, and stylishly zipping through the world creates an incredibly satisfying movement experience. It is this combination of freedom, creativity, and mastery that I wanted to explore through the development of my own game.


## 2 Thesis Question
### How can the Magic system from Mistborn be implemented to create a dynamic traversal system in a 3D game?

## 3 Research
When it came to researching the topic, I started by looking for other Mistborn fan games that had been made. There turned out to be very few, with some being 2D games and others not quite matching the kind of gameplay I envisioned for a Mistborn game. I therefore started looking at other games that I wanted my game to take inspiration from, such as Spider-Man (PS4), Batman: Arkham City, and Assassin's Creed. One game that I remember particularly enjoying in terms of game feel was an Attack on Titan fan game made in Unity. The game placed the player in a city filled with enemies and allowed them to learn how to maneuver through the environment using the tools provided. It was brutally difficult, but learning how to control acceleration and where to place your hookshots to navigate the environment was incredibly satisfying. This was something I wanted to capture in my own game as well, creating a movement system where players are rewarded for learning the mechanics, improving their control, and mastering the movement.

The world of Mistborn has a very distinct visual identity, with its dark, gothic atmosphere. Recreating that atmosphere was something I really wanted to attempt. To help achieve this, I looked at concept art, maps, official artwork, and revisited descriptions of the world from the books to get a better understanding of how I wanted my game to look. Bringing this world to life also meant deciding which game engine to use. Unreal Engine was an option if I wanted to prioritize graphical fidelity, but Unity was an engine I was more familiar with from a programming perspective and could still produce the visual quality I wanted. I ultimately decided to use Unity, a choice I am happy with.

One of the most important aspects I wanted to focus on was how the player moved while airborne, both when using the magic abilities and when moving without them. I looked once again at Spider-Man, as it allowed the player to maintain a great deal of control over their movement while in the air. This was something I wanted to replicate in my own game, as I felt that maintaining control of the player while airborne would be important for making the movement feel enjoyable. I wanted the player to retain the ability to influence their movement even when they had no metal anchors to use their magic abilities on, rather than simply carrying too much momentum and being unable to control where they were going.

Through my research, I identified several aspects that I wanted to prioritize when developing my game. I wanted movement to feel fluid and fast, while still requiring the player to learn and master the mechanics. I also wanted the environment to play an important role in traversal, encouraging the player to look for opportunities to use their abilities creatively rather than simply following a predetermined path. Visually, I wanted to capture the dark atmosphere of Mistborn while creating my own interpretation of its world. These ideas would serve as the foundation for the design and development of my game.

![LuthadelCity](ThesisImages/LuthadelCity.webp)
![LuthadelMap](ThesisImages/Luthadel-map.jpg)



## 4 Process
I decided on making a small sandbox city where the player would use the movement system to traverse the city however they pleased. I wanted to really focus on feeling the speed, so I knew having some basic visual cues would work really well. I looked into how the Spider-Man and Batman games did that and there were two main takeaways: FOV (Field of View) change and speed lines.

## 5 Showcase

## 6 Reflection
