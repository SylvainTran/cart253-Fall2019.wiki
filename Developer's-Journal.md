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