# Introduction
As technology and math has developed over the past century, a new way for math to flourish has opened. Video games has been one of the more prominent successes from the improvement of math and technology. From simple 2D games to very complex 3D game, video games have only improved in what they are capable of doing. One thing to keep in mind is that math in video games is only as complex as the technology available. That is why older video games are a lot more simple compared to newer video games. 2D games involved simpler 2D equations in the XY-plane while 3D games involves more complex equations in the XYZ-plane.
# Math in 2D Video Games
When you think of math in the 2D plane, the first thing you probably think about is the XY-plane. This is exactly how it is thought about and implemented. When creating a 2D video game, developers will use equations like y=mx+b.
## The Basics
### Color
The most overlooked but important bit of math involves how to get color in the game. Game designers use the RGB color model. This combines different amounts of red, green, and blue color to create the desired color. To do this they use the equation Final Color=(red, green, blue). The values of each color range from 0 to 255. This is the back bone to creating color in video games and is the reason we are able to see such different colors in them as well.
### Position
The most important part of creating a video games is having your characters be where you want them to be. Whether that is an enemy on the ground walking side to side, or and enemy in the air flying up and down, it is important to make sure that they are moving how you want them to. "Animators use formulas to speed up and slow down creatures when they animate. These are called easing functions. One of the most commonly used easing functions uses squaring, where you multiply a number by itself. In animations, that number will be based on the time that has passed since the animation started: 
![](https://images.squarespace-cdn.com/content/v1/611c524e2a8d943d6e30ed37/5748d93a-7cc7-4527-8879-292dba69cf6d/equation.png?format=2500w)

`y=x^2`

### Super Mario Bros
This is a 2D game made in 1985. If we put a XY-plane over how Mario moves (like shown in the image below), we can see that his movements are just equations. When he runs left and right, he is moving along the X-Axis. When he jumps, he is moving along the Y-Axis. When he jumps while moving, he jumps in a parabola with the equation y=-x^2. 

![image](https://github.com/user-attachments/assets/450f68b4-f77e-40f9-81b1-325c7b6c980f)

## Math in 3D Video Games
Like with 2D videogames, we think of 3D video games as being in 3 Dimensions. This means the XYZ-plane.
### The Struggles of the 3rd Dimension
Unlike with 2D video games, 3D video games means that you are no longer just looking at the screen as your character moves left or right. Now the person paying the game gets to move in all directions and look all around them. This creates difficulties when trying to implement new math into the game. Take the image below for example.

![A visualization of the OpenGL camera transformation created by Jordan Santell (Pezzi, 2023).](https://pikuma.com/images/blog/math-for-game-developers/camera-transformation.gif)

This shows the difference between camera space and in game world space and how it is all linked together. "In a nutshell, we transform all objects in our 3D world by rotating and translating them so they are all positioned in relation to a camera object. At the end, we want a new coordinate system where the origin (0,0,0) is at the original camera eye-point looking at the z-axis. This camera transformation converts all the points of the 3D scene from one coordinate system (world space) to another coordinate system (camera space)." (Pezzi, 2023)
This is where Linear Algebra comes into play. The reason for this is because
## Math in Virtual Reality
## Conclusion
## References

Denman, S. (2024, July 1). How math is used to build video games. Seattle Universal Math Museum. https://seattlemathmuseum.org/news/how-math-is-used-to-build-video-games 

Pezzi, G. (2023, January 31). Fundamental math for game developers. Pikuma RSS. https://pikuma.com/blog/math-for-game-developers 