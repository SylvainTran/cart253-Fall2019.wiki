Welcome to the cart253-Fall2019 wiki! I'll keep a log of my progress as a developer here.

## 2019-09-15
I noticed during Exercise 1 that ECMA6 (2015+) added some syntatic sugar for classes. I had to re-learn (or de-learn) about prototypes and move on to the class and constructor functions. Not sure at this point if I will pick up Typescript. Noticed the usefulness of trigonometry in animation (learned how to use a sine wave function to oscillate an image -- using the p5.js reference). Will make an effort to learn more maths. And physics. Bought a new book on Javascript -- Reliable Javascript. Reading Eloquent Javascript too. Feeling more motivated to learn again. Looking forward to apply new techniques and concepts in a bigger project. I also noted that I forget to commit after making some changes. Gotta re-learn how to integrate git to my workflow...

# Project 1
I went with an adventure game relying on a metaphoric layer juxtaposed over the concrete idea of men and women being attracted to each other. This gave credence to the idea of using perlin noise based movement and its direct inverse, that of movement based on another person's movement. These were mapped to pre-fall and post-fall stages in the Garden of Eden creation accounts of Genesis 1-2.

## 2019-19-10
I decided to continue in my journey to make games out of the bible. I am amassing a series of short narrative experiences which I hope will become more cohesive in the end.
The challenge is to find a good gameplay link to the concept.

# Project 2
For this project, we will have three weeks. The class is also going to go over the subject of arrays.
I intend to avoid the problems that I encountered with RPG Pong.

(I ended in a series of rabbit-hole if statements which did not work because the code ran sequentially, which did not make it easy to do something about concurrent function calls.)

The solution should be to use a more flexible data structure as well as OOP.
The primary question, still, is what to do.

For Project 1, I had a mental picture of what would be similar to the movement of the preys. I subverted the idea of predators eating preys with a theological one, that of the natural attraction of woman and men. But I recall having simply thought of, what reminds me of "attraction"? There was definitely an observation on what the movement on screen looked like and what concepts behind could be used.

Similarly to Project 1, then, I should search for a mental picture of what the template game looks like. Having reverse-engineered my iterative process for Project 1, let us try to reconstruct this iterative process in a similar project with an added layer of complexity, that of concurrent game objects on the screen.

What could evoke a good number of figures on the screen? For Project 1, I definitely wanted to see animals and vegetation in the Garden. It was a blessing in disguise to not have them, because I think the concept of man and woman was strengthened through the blank background which allowed the metaphoric layer of the human heart to be more perceivable.

Still, if it is true that the number of visual information on a game canvas is negatively correlated with the effectiveness of the perception of metaphoric layers in the player, which is the intention here, then I should have the least amount of visual information on my scenes as possible. 

The design intention would be... To let us explore the depth of the human heart according to the Theology of the Body as well as with concurrent psychological theories. 

If the evocation of such truths hidden inside the heart is relevant, then such evocation should be made apparent from the interaction of gameplay elements. But are these necessarily to be played, or witnessed by the player?

The idea of backgrounds telling a story as in 5 centimeters per second and etc. is the reverse of KIDS, the indie game. I like that idea. There are a couple of experimental narrative games that exploit background elements, and some that give the player control of these natural elements--snow, leaves, stars. 

If we assume the feasibility of a game which uses such an element as a star or a snowflake... It would be interesting that the game play relied not on the preys versus predators, but on the background context surrounding them. We could make a game about the journey of a young star across the galaxy, the wind itself, or one snowflake lonely and in an existential crisis.

I keep thinking of a narrative where there are intermission cinematic scenes where a story would be told in Twine-fashion, then a series of metaphoric intermissions in which the character goes through some dilemma.

The young man, wondering where the snow comes from, stares at the sky outside the window. He comments that the night sky is filled with snow. The death of some, the life of others. As it happens, his own parents leave the world, and the man is still unmarried. Is he a single snowflake in an empty star field? He does not know, but he must go to work today again.

(His journey takes him into the exploration of the Song of Songs, and the Hosea/Micah passages where God restates his fidelity to an undeserving nation, which he calls his "bride". This idea of intense love is worth exploring further...)

But what if, we put puzzles in the game? So with our intermission scenes, our character would attempt to create meaning through ... Or what if we saw him simply stare up at snow at work (he sells ice cream, ice cubes or something) during these scenes? The game would resist the player's attempt to intervene in the young man's life. Offering the illusion of control--to avoid seeing him make terrible decisions--but then respecting his free will. On a side note, for animations... the character must blink.

Haiku poetry during this phase?

...The question now is: which data structure should allow me to do this the most efficiently?

- Queues for scene management
- Lists for keeping track of stuff.

Let's also think of how to make the game interesting gameplay wise. If I make some kind of tile system, this could allow more organized movement.

22-10-2019
Okay, we've got some primitive tile map system in the game, along with some nice walls around the canvas.
Running into some issues with the background drawing over the borders -- we'll see what we can do with this, and how the image background is going to play with this etc.

Tomorrow I'll look into cutting the canvas into sections using the Tile map system. This way we'll know where to spawn settlement build points and crop + livestock checkpoints.

The overall idea so far is to create a continuity to the biblical Genesis time period by showing how settlements evolved over time, and how certain tribes started perhaps warring with each other. The game would be a settlement management simulator kind of game, with some adventure c-rpg-like exploration features.

Project 2 was handed in on 2019-11-07 around 12:00 (2019-11-08). However, I made a typo in the name of the conclusion scene in index.html and did not test before pushing, so the game did not load until I fixed it this morning (10:30 am) along with other careless things like removing unused variables in main.js.
Somehow, the avatarPics load in the scenes without a reference to the actorFactory. I still changed it but I think there's something about inheritance in JS that I didn't quite grasp, as well as just what happens exactly at the lower level.
I'll shelf this aside for now.

## The main highlights of this project were:
- Changing design / implementation focus routes midpoint through the project (around end of week 2 out of 3).
The consequences of this were palpable. For example, I went from having the need of using a specific mechanic to being true to a concept in mind, and a general visual picture of the game. I found that having both inclinations in the prototyping phase is a good mindset.
- Using almost exclusively OOP to deal with scene management and everything else.
Really neat, but slightly confusing.
- Feeling uncertain about passing string literals as checks back-and-forth between p5.js native functions like mousePressed and keyPressed and their custom versions inside each different scene. 
- The overwhelming use of switches / conditionals to deal with this.
- The high probability of failure and errors with more complex scenarios.
- The importance of good visuals and sound was not emphasized enough.
- Overall liking the OOP thing.
- The huge realization that basic interactivity mechanics are more than enough if meshed well with the concept and narrative, as well as good array use.
# For Project 3:
I plan to re-use code from P2 and its scene system to create a more extensive final project. The title planned for this one is "The Kindness Game", and I want to use extensive point-and-click around keyboard inputs to create a mechanically interesting game with its concept. Art style inspired from KIDS. A stretch feature would be to have a lot of animations in. Experimental UI design as well -- '90s file browser style.

# Exercise 7: Design document for P3

Melansuko: The Decades Day Album

Genre: Slice of life. Supernatural/Surrealism/Kafkaesque
Style: Flat 2D Images for cinematics (V-novel), 2D side-scroller + point-and-click adventure.
Target Audience: 13+
Controls: Mouse
Thematic Setting: Strangely Beautiful Other World.
Comparative Titles: Aggretsuko, Dropsy, Cibele, Houdini: Temple of the Serpent
Tech stack: Adobe Illustrator, Something for animations

Core Gameplay Overview
MVP Game Moment: Seeing the stuff move, trying to escape from a looping demonic album.

Player Experience:
Reflect on daughter-mother/son-father relationships.
Some eccentric humor.

Core Mechanic:
Point and click certain objects on the scene to trigger events and advance the story.

Core game loop:
Walk around, try to figure out what's going on, trigger dialogues, avoid enemies, solve puzzles

Central Story Theme:
Relationship strangeness/estrangements.

Design Pillar: Making the player feel intrigued and uncomfortable in his role/avatar.

Remarkability: It's a crazy story

Anticipated Launch Date: End of session
Viewport ratio? 1k by 1k.

Assets needed:
World tiles
Character Sprites
Enemy Sprites
UI Sprites
OST
Color Palette: blue, orange, gold

Planned classes:
Singleton GameObject for handling global game logic
Specific Singletons for handling each subsystems (object handlers)
Decoupled subsystems using events and external data (JSON)
Constraints and Y axis movement to create a platformer