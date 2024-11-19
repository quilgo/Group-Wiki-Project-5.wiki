#  **Introduction**

Have you wondered how do the animators from studios such as DreamWorks and Disney managed to create many magnificent 3D movies using technologies? Mathematics plays a crucial role in the world of animation, and its contributions to our modern animation's visual storytelling have been nothing short of revolutionary. From the creation of lifelike character movements to the generation of stunning visual effects, mathematical principles like geometry, algebra, calculus, and linear algebra are woven into the very fabric of animation technology.



## 1. **Modeling**

### 2D Modeling

At first glance, most people watching movies like Frozen are focused in the visual, characters' storytelling, seems like a purely creative artistic endeavor. This is especially true to viewers without mathematics background as the process involving math behind the scenes is intimidating, which is understandable.

What if I get to tell you the math behind these animations, we already have access to some of it in high school? Yes, geometry. Geometry is involved in a character's defined shape, characteristics, their background size, their clothes, and so on. The idea is to create a balanced basic shape of a character, before adding more touch for their final design. This process also made the characters' models stay consistent on screen.

![image](https://github.com/user-attachments/assets/88c0d8b3-fa3a-4386-958c-58de20e0212a)

_Geometry behind Lion King's characters, source: https://www.ideasanimation.net/top-5-ways-animators-use-math/_

### 3D Modeling

When it comes to 3D modeling, the progress behind is a bit more complicated. It involves between 2 techniques, Polygonal and Nurbs:

**Polygonal:** Uses a mesh of thousands of flat triangles to create a shape, often used in video game creation.

**Nurbs(Non-Uniform Rational B-Splines):**

![image](https://github.com/user-attachments/assets/545d1b7f-77c5-4054-9ada-2ac80fdbd6a8)

_Source:_ https://scholarworks.moreheadstate.edu/cgi/viewcontent.cgi?article=1036&context=student_scholarship_posters


 Uses control points connected by splines to create curves. NURBS modeling is often used in movies, architecture, and product design.

Both approaches have their own drawbacks, such as Polygonal, despite being easy to use, is difficult to create a perfectly smooth curve, not suitable for movie production, while Nurbs' drawback is its complexity in manipulation. Both approaches later on unified under Catmull-Clark Subdivision in 1978 by Edwin Catmull and Jim Clark, used in computer graphics to make smooth surfaces. 

The technique of Catmull-Clark Subdivision starts with a mesh of input polygons. For each polygon P with vertices V in the mesh, we calculate the Face Point - the average of all vertices of the polygon face, and edge point, which is the average of both the end point vertices and the face points of the faces sharing said edge, abides by the formula:

![image](https://github.com/user-attachments/assets/3ec9e77b-77e4-4bfc-b417-0f6c3a4c8947)
 
**v**: vertex

**R:** edge points

**n:** numbers of face points

Here is an example of difference before subdivision and after subdivision:

![image](https://github.com/user-attachments/assets/05da5867-b296-452a-bdba-9abe2c6eee64)
![image](https://github.com/user-attachments/assets/a89caefd-dc08-45d8-b109-7366c1a8650c)
![image](https://github.com/user-attachments/assets/563ff839-bb3b-4fd0-baf0-b6b818cb92f4)

_Example using Autodesk Maya program, source:_ https://scholarworks.moreheadstate.edu/cgi/viewcontent.cgi?article=1036&context=student_scholarship_posters

After applying Catmull-Clark Subdivision, the character's surface is much smoother, better in telling the characteristic and design of their facial. 



## 2. **Animation and Motion**

### Coordinate Geometry

Let's say the animators finished the characters' design to their liking, it cannot be called an animation without the characters moving by themselves right? It is certainly very time-consuming to draw every frame by hand without help of computers, and often can be more expensive in development as well. Yes, the original Tom & Jerry created by animators William Hanna and Joseph Barbera were all hand drawn, which still a timeless masterpiece until this day. However, it is not commercially viable given today's standard of how fast studios releasing new movies.

Since computers don't appreciate art like artists do, only computation will get them to work (literally), and they would like to receive a precise coordinate in order to tell how wide and high the object is, in which we called coordinate geometry.

![image](https://github.com/user-attachments/assets/5fb4425a-d9df-400a-89c0-86cbd5e8785b)

_Source: https://www.geeksforgeeks.org/coordinate-geometry/_

Coordinate geometry acts as a bridge to connect between art and computer technologies, using x to describe how wide a subject is to the right, with y tells how tall that subject. The coordinates will dictate how the subject's location at any given time, and how big or small the subject will display with a simple division or multiplication.

![image](https://github.com/user-attachments/assets/01bfbc38-13dc-412b-9985-356978993005)

_The provided coordinates can tell us and computers both where Woody is at any instant of time. Source: https://ed.ted.com/lessons/pixar-the-math-behind-the-movies-tony-derose by Tony Derose_

But then here come the question: How can a subject move around and rotate its body? That's when _**Trigonometry**_ comes onto the stage. When animating objects or characters, rotations are often modeled using angles, and trigonometric functions describe how objects move along circular arcs. For example, a rotating object can be described by:

                                                                   𝑥(𝑡)=𝑟⋅cos(𝜃(𝑡))

                                                                   y(t)=r⋅sin(θ(t))
                          
Where:


r is the radius (distance from the center of rotation).

θ(t) is the angle of rotation at time.

The sine and cosine functions describe the position of the object along the x and y axes as it moves along the circumference of a circle. This type of motion is often used for animating rotating wheels, planets, and characters performing circular movements (like Woody rotating his body away to act still when Andy comes in).

Let's give an example: Assume Woody's arm has an initial angle of 0∘ and rotate at a constant velocity 30∘ per second. If the provided arm length is 1 meter, the wrist position after 1 second would be:

                                                             x(1)=1⋅cos(30∘)≈0.866

                                                             y(1)=1⋅sin(30∘)≈0.5

After one second, the wrist location will end up at (0.866,0.5) relative to the shoulder. This approach is fundamental to animating objects that rotate around a fixed point, such as wheels, planets, or even the movement of a camera in 3D animation. This process is also an introduction to the math behind character's _**rigging**_, describes how the animators setting up a skeleton for the character, and trigonometry is used extensively to rotate and move the bones of the character’s skeleton, 

Let's give another example: In Toy Story 1995, some of us might remember the scene where Woody and Buzz escaping the chasing Scud by grabbing onto the truck. When Woody rotated his joint to shrug off Scud, the angle between the leg, knee, and ankle joints is calculated using trigonometric functions. This allows the animator to control and simulate realistic joint rotations, gave the viewers a more thriving experience watching Woody frantically trying to shake off Scud. 

![image](https://github.com/user-attachments/assets/b9b7903d-8bf8-4087-b04e-745c6e0c1179)

_A frame captured in Scud chasing Woody and Buzz, Toy Story 1995_

### Trigonometry and Ragdoll

Back to the topic, in order to rotate a limb in 2D space, the rotation matrix is often used, which involves trigonometric functions. If a character's arm is attached to the shoulder and the wrist is being moved to a target location, the rotation of the arm relative to the shoulder can be calculated using:
                                                                 
                                                               x′=x⋅cos(θ)−y⋅sin(θ)


                                                               y′=x⋅sin(θ)+y⋅cos(θ)

where θ is the angle of rotation, and (x,y) are the coordinates of the wrist. 

Going deeper in the concept of _**rigging**_ as previously mentioned, the more common term to describe the behavior of character's skeleton is _**ragdoll physics**_. Jurassic Park: Trespasser (1998) was the first video game to use ragdoll physics. The game was developed by DreamWorks Interactive and was based on The Lost World: Jurassic Park. 

![image](https://github.com/user-attachments/assets/deee8e0c-333b-4532-ae69-2150140c3275)

![image](https://github.com/user-attachments/assets/330d2584-d091-4b63-9f62-3ceec074d458)

![image](https://github.com/user-attachments/assets/b64e04a8-2bc6-403e-9b4f-52b8dbe97888)

![image](https://github.com/user-attachments/assets/4f3047c5-3b0b-43e4-b8ca-dfc81b7e38e9)

_The comparison between a doll with active ragdoll physics and one with normal physics, source:_ https://forums.unrealengine.com/t/batman-arkham-series-active-ragdoll-animation-system/37897

Ragdoll physics enhances the realism of character animations by allowing bodies to react naturally to forces such as gravity, collisions, and impacts. The difference is very significant, as an active ragdoll was more reactive compare to the normal one. This is a significant improvement over traditional methods, where animators would need to manually animate such movements (Tom and Jerry, Looney Tunes, movies that were completely hand drawn ). Instead of manually animating each frame of a character’s fall, collapse, or reaction to an impact, ragdoll physics allows the system to automatically simulate these behaviors based on the environment and physical interactions, saving animators considerable amount of time to animate every single frame of impact(Mulley, G., & Bittarelli, M. (2007)).

_Woody flopping while getting dragged by Scud was a result of ragdoll physics in place. Isn't it interesting?_



## 3. **Rendering and Lightning**

Mathematics plays a crucial role in rendering and lighting in animation by enabling the simulation of how light interacts with surfaces, materials, and cameras to generate realistic images.

### Rendering

Rendering prefers the process of simulating how light interacts with 3D objects in a scene and calculating how these interactions affect the appearance of surfaces, shadows, reflections, and transparencies. This process is computationally intensive and may take from seconds to hours per frame, depending on the complexity of the scene and the quality settings used.

![image](https://github.com/user-attachments/assets/98f033be-7df4-4549-b814-b60d8123395b)

_"Musique non stop" (Kraftwerk, Rebecca Allen, 1988)_ source: https://www.calgran.net/upf/recursos/ima_dig/_2_/estampes/d1_4.html . _This image is the work of art by Rebecca Allen involved the development of facial animation software in order to bring the mannequins to life. It is fascinating to see the amount of polygons managed to capture the personalities of Kraftwerk members and essence of their image on computer software._


In essence, rendering turns a digital 3D model into a visible, realistic image or animation that can be viewed on a screen. The result could be anything from a highly stylized cartoon to a photorealistic scene in a movie or video game.

![image](https://github.com/user-attachments/assets/c6f214d2-1cea-4e0f-b626-cde03e065a7c)

_The road to point Reyes (1983) by Lucasfilm (which later became Pixar), is an example of a high-resolution photorealistic image created using a computer. It marked an important milestone toward the creation of computer-generated digital films. Source:_ https://www.calgran.net/upf/recursos/ima_dig/_2_/estampes/d3_1.html

How does rendering works in 3D actually? It involves breaking down complex shapes in a scene using polygons and squares, simulating how light interacts with 3D objects in a scene. This process is computationally intensive and may take from seconds to hours per frame, depending on the complexity of the scene and the quality settings used, also called _**ray tracing**_.

### Lightning

Ray tracing works by simulating the path of light as it strikes objects and bounces off or passes through them. The method simulates light that behaves very similarly to how light behaves in the real world, resulting in more natural, realistic images. What is the math behind this process actually? _**Linear Algebra**_, our beloved. Linear algebra introduces vector operations (dot and cross product particularly), in which the computers heavily rely on in order to correctly simulate the lightning. 

The dot product is arguably one of the most important operations when it comes to ray tracing, as it is used to calculate light and surface (angle between vectors), while determine the lightning's intensity.

The dot product between vectors a and b can be calculate as: 

                                                           a⋅b=∣a∣⋅∣b∣⋅cos(θ)

Where:

∣a∣ and ∣b∣ are the magnitudes of vectors a and b

θ is the angle between the two vectors.

The result from dot product gives computer software the necessary understanding of how the intense and what direction should the light be. If the result is positive, the vectors point roughly at the same direction, producing a favorable light angle. On the other hand, if the result is zero, the light will be parallel, creating no reflection. Lastly, a negative result, the vectors will be pointing in negative direction. 

Coordinate transformations are also extremely important which means you need to understand coordinate frames and the matrix algebra underneath the transformation. Matrix operations are widely used in ray tracing to transform objects and camera views in 3D space. Common transformations include translation, rotation, and scaling:

![image](https://github.com/user-attachments/assets/0eb90fbd-bda4-44aa-893c-5f387112e6f3)

_An example of matrices, source:_ http://www.c-jump.com/bcc/common/Talk3/Math/Matrices/Matrices.html

This allows objects in the scene to be positioned, oriented, and scaled according to the camera's viewpoint.

![image](https://github.com/user-attachments/assets/5731f0cb-7fd5-46c3-abfe-3102da93058f)

The comparison between ray tracing on and off, it can be a tremendous difference which enhance the viewers' immersion in the movie. Source: https://www.howtogeek.com/ray-tracing-isnt-a-gimmick-its-a-way-bigger-deal-than-you-think/

# **Conclusion**

Math plays a critical and foundational role in modern animation, enabling the creation of realistic, visually stunning, and computationally efficient animated content. The contribution of mathematics significantly reduce the cost and time requirement for animators for them to create all these wonderful animation, while providing a sense of realism, from modeling and rigging to rendering and physical simulations. The use of geometry, linear algebra, calculus, and statistics not only created the visual effects but also optimizing the performance of characters' animation, enhancing both viewers' immersion and animators alike.

## **References**

Benton, A. (n.d.). Ray Tracing - all the maths. Advanced Graphics. https://www.cl.cam.ac.uk/teaching/1718/AdvGraph/1. Ray Tracing - All the Maths.pdf 

Pharr, M., Jakob, W., and Humphreys, G. 2016. Physically Based Rendering: From Theory to Implementation. Cambridge, MA: Morgan Kaufmann.

https://scholarworks.moreheadstate.edu/cgi/viewcontent.cgi?article=1036&context=student_scholarship_posters

GeeksforGeeks. (2024a, April 25). Coordinate geometry - concept, formulas, coordinate plane, examples. https://www.geeksforgeeks.org/coordinate-geometry/ 

Hanrahan, P., and Krueger, W. 1993. “Reflection from layered surfaces due to subsurface scattering,” in Proceedings of the 20th Annual Conference on Computer Graphics and Interactive Techniques (New York, NY). p. 165–74.

Mulley, G., & Bittarelli, M. (2007, April 25). Ragdoll Physics. p. 2-4
https://www.cs.rpi.edu/~cutler/classes/advancedgraphics/S07/final_projects/mulley_bittarelli.pdf 