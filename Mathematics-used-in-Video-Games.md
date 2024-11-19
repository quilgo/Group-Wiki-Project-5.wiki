# Introduction
As technology and math has developed over the past century, a new way for math to flourish has opened. Video games has been one of the more prominent successes from the improvement of math and technology. From simple 2D games to very complex 3D game, video games have only improved in what they are capable of doing. One thing to keep in mind is that math in video games is only as complex as the technology available. That is why older video games are a lot more simple compared to newer video games. 2D games involved simpler 2D equations in the XY-plane while 3D games involves more complex equations in the XYZ-plane.
# The Basics
### Color
The most overlooked but important bit of math involves how to get color in the game. Game designers use the RGB color model. This combines different amounts of red, green, and blue color to create the desired color. To do this they use the equation Final Color=(red, green, blue). The values of each color range from 0 to 255. This is the back bone to creating color in video games and is the reason we are able to see such different colors in them as well.
### Position
The most important part of creating a video games is having your characters be where you want them to be. Whether that is an enemy on the ground walking side to side, or and enemy in the air flying up and down, it is important to make sure that they are moving how you want them to. "Animators use formulas to speed up and slow down creatures when they animate. These are called easing functions. One of the most commonly used easing functions uses squaring, where you multiply a number by itself. In animations, that number will be based on the time that has passed since the animation started:" (Denman, 2024)

<img width="631" alt="Screenshot 2024-11-19 020328" src="https://github.com/user-attachments/assets/97c5676d-3ed5-4bd6-b5cb-03f16b22b790">

By adjusting each parameter in the equation, designers can "tailor the motion of objects to suit the needs of the game design and art direction" (Denman, 2024). This can also be used in conjunction with color to create a color changing effect over time. This simple equation creates the backbone for how objects move in a game.

### Difficulty
Difficulty creates challenge for the player. Developers don't want to make a game to easy because then people would find it boring, but they don't want to make it too hard because then people aren't going to want to play it. This situation becomes easy to solve using math. With games that use a leveling system, as the player progresses and gets stronger, so too should the enemies they encounter along the way. A simple way around this is from this equation:

<img width="629" alt="Screenshot 2024-11-19 021850" src="https://github.com/user-attachments/assets/0a5d7de8-9bfd-434b-ae09-69b0af48d8fd">

This equations helps developers figure out how to scale enemies and items to where the player is. While difficulty can be achieved in a number of ways, this equation has created a starting point for designers to create a rewarding experience for the player. 

# Math in 2D Video Games
When you think of math in the 2D plane, the first thing you probably think about is the XY-plane. This is exactly how it is thought about and implemented. When creating a 2D video game, developers will use equations like y=mx+b to create paths and movement for the characters in the game.

### Simple Line Equations
Simple line equations are equations that are in the form y=mx+b or some variant of that equation in the XY-plane. An easy way to see how these are used is if we look at a game called Super Mario Bros. This is one of the most popular video games ever made. Because it is a 2D game, we can look at it on the 2D plane. If we put a XY-plane over how Mario moves (like shown in the image below), we can see that his movements are just equations. When he runs left and right, he is moving along the X-Axis. When he jumps, he is moving along the Y-Axis. When he jumps while moving, he jumps in a parabola with the equation y=-x².

![image](https://github.com/user-attachments/assets/450f68b4-f77e-40f9-81b1-325c7b6c980f)

### Trigonometry
The Pythagorean Theorem, which is a² + b² = c² is vitally important when it comes to 2D games because it helps determine distance. Is the character close enough to the enemy to get hit? Is the character close enough to the "finish line" to complete the level? These are important questions that simple trigonometry can help solve. 
 
![](https://cdn-jbaml.nitrocdn.com/TslETkoQPZQfqKchqmbgIbVlJeZplxgv/assets/images/optimized/rev-bffe884/gamedesignskills.com/wp-content/uploads/2024/01/image3.png) 
_The distance between two cartesian points is the [hypotenuse](https://en.wikipedia.org/wiki/Hypotenuse) of a right triangle._

This one equations provides developers with important information about the characters placement on the screen relative to the things surrounding them. Without it, the game wouldn't know where anything was and in turn, the game would be a mess of everything going through each other. 

# Math in 3D Video Games
Like with 2D videogames, we think of 3D video games as being in 3 Dimensions. This means the XYZ-plane. This extra added plane creates a lot more problems when trying to make a game. With an extra variable added, there can be more errors in the math behind the game, but now the room for new math has increased and in turn adds more equations and depth to what designers are able to create.

### Linear Algebra
Unlike with 2D video games, 3D video games means that you are no longer just looking at the screen as your character moves left or right. Now the person paying the game gets to move in all directions and look all around them. This creates difficulties when trying to implement new math into the game. Take the image below for example.

![A visualization of the OpenGL camera transformation created by Jordan Santell (Pezzi, 2023).](https://pikuma.com/images/blog/math-for-game-developers/camera-transformation.gif)

This shows the difference between camera space and in game world space and how it is all linked together. "In a nutshell, we transform all objects in our 3D world by rotating and translating them so they are all positioned in relation to a camera object. At the end, we want a new coordinate system where the origin (0,0,0) is at the original camera eye-point looking at the z-axis. This camera transformation converts all the points of the 3D scene from one coordinate system (world space) to another coordinate system (camera space)." (Pezzi, 2023)
This new coordinate system is what the player of the game will see. We are looking at the world through the first person point of view. This is vital to understanding how first person games see the environment.

This is where Linear Algebra comes into play. The reason for this is because if we want to find this new coordinate system, we will have to transpose the matrix. We can do this by swapping the row and columns. That's it, we have now found the new coordinate system for what the first person view sees. This is the cornerstone to creating a first person game in a 3D environment.

### Physics
One of the most important math subject in 3D video games is physics. Without it, everything would just be flying around without any control. A few notable things that physics helps with is:
1. Velocity - This is how fast you are moving and in what direction you are moving.
    - In a game, this would be a bullet firing out of a gun. How fast is the bullet moving and where is it going towards.
2. Acceleration - This is how your velocity is changing.
    - In a game, this would be if the wind was pushing your character forwards.
3. Gravity - This is the force that keeps us grounded.
    - In a game, without gravity acting on your character, they would just be floating around in the space they are in.
4. Momentum - This is what happens when the player stops moving.
    - In a game, this is how quickly your character will stop moving and how far they might travel when they do stop moving.

These 4 things will effect everything that is put into the video game. Whether it is the play you are controlling, another player, an enemy, or the environment, these create a more earthlike and realistic feel to the game. Without it, the game would be all over the place and wouldn't be able to function. Even one small change to one of these could completely mess up the whole game. If the gravity is too high, then the character wouldn't be able to move. If it is too low, then they would just float away. If the velocity is too high, then you wouldn't be able to track what is happening. That is why these are so important to what a video game plays and feels like to the player.

# Conclusion
Math has played am important roll in the creation and improvement of video games. Without math, video games would not exist. Technology also plays a factor in how much math has been able to achieve in this field. As math advances, technology advances. As technology advances, the ways math can be used advances. This creates newer and better ways to make videogames. The future looks very promising for videogames because technology has only increased. This means that more and more advanced math will be able to be used to create marvelous works. The future looks bright for the evolution of math in video games.

## References

Brazie, A. (2024a, September 28). How does video game physics work. Game Design Skills. https://gamedesignskills.com/game-development/video-game-physics/ 

Brazie, A. (2024, September 28). How video game math works in game development. Game Design Skills. https://gamedesignskills.com/game-development/video-game-math/ 

Denman, S. (2024, July 1). How math is used to build video games. Seattle Universal Math Museum. https://seattlemathmuseum.org/news/how-math-is-used-to-build-video-games 

Pezzi, G. (2023, January 31). Fundamental math for game developers. Pikuma RSS. https://pikuma.com/blog/math-for-game-developers 