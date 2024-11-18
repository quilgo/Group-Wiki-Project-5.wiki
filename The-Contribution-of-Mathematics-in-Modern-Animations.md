#  **Introduction**

Have you wondered how do the animators from studios such as DreamWorks and Disney managed to create many magnificent 3D movies using technologies? Mathematics plays a crucial role in the world of animation, and its contributions to our modern animation's visual storytelling have been nothing short of revolutionary. From the creation of lifelike character movements to the generation of stunning visual effects, mathematical principles like geometry, algebra, calculus, and linear algebra are woven into the very fabric of animation technology.



## - **Modeling**

At first glance, most people watching movies like Frozen are focused in the visual, characters' storytelling, seems like a purely creative artistic endeavor. This is especially true to viewers without mathematics background as the process involving math behind the scenes is intimidating, which is understandable.

What if I get to tell you the math behind these animations, we already have access to some of it in high school? Yes, geometry. Geometry is involved in a character's defined shape, characteristics, their background size, their clothes, and so on. The idea is to create a balanced basic shape of a character, before adding more touch for their final design. This process also made the characters' models stay consistent on screen.

![image](https://github.com/user-attachments/assets/88c0d8b3-fa3a-4386-958c-58de20e0212a)

_Geometry behind Lion King's characters, extracted from https://www.ideasanimation.net/top-5-ways-animators-use-math/_


When it comes to 3D modeling, the progress behind is a bit more complicated. It involves between 2 techniques, Polygonal and Nurbs:

**Polygonal:** Uses a mesh of thousands of flat triangles to create a shape, often used in video game creation.

**Nurbs(Non-Uniform Rational B-Splines):**

![image](https://github.com/user-attachments/assets/545d1b7f-77c5-4054-9ada-2ac80fdbd6a8)

_Extracted from_ https://scholarworks.moreheadstate.edu/cgi/viewcontent.cgi?article=1036&context=student_scholarship_posters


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

_Example using Autodesk Maya program, extracted from_ https://scholarworks.moreheadstate.edu/cgi/viewcontent.cgi?article=1036&context=student_scholarship_posters

After applying Catmull-Clark Subdivision, the character's surface is much smoother, better in telling the characteristic and design of their facial. 






## - **Animation and Motion**

Let's say the animators finished the characters' design to their liking, it cannot be called an animation without the characters moving by themselves right? It is certainly very time-consuming to draw every frame by hand without help of computers, and often can be more expensive in development as well. Yes, the original Tom & Jerry created by animators William Hanna and Joseph Barbera were all hand drawn, which still a timeless masterpiece until this day. However, it is not commercially viable given today's standard of how fast studios releasing new movies.


## - **Rendering and Lightning**




## - **Physical Movement and Behaviors of Animated Bodies**


## - **Sources**