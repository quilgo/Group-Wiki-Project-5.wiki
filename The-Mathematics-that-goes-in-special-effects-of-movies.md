
# Introduction
When we watch movies, it’s not just about the story that pulls us in, but also those awesome visuals that seem downright magical. Ever wonder how they make those unreal scenes look so believable? Well, it turns out, a lot of it comes down to some pretty neat math that goes into special effects. Whether it’s jaw-dropping action scenes or intricate animations in indie films, math is a big part of the magic.

## 1. Computer Graphics Basics
So, computer graphics are super important in movies, and they’re all about math. According to Peter Shirley's book, "Fundamentals of Computer Graphics," this whole thing works through something called the graphics pipeline. This is like the factory line where 3D models get turned into the cool images we see on screen. They use things called matrices and vectors to move and tweak these models. Then there’s this awesome technique called ray tracing, which simulates how light bounces around and interacts with objects. It makes scenes super realistic using some smart geometry and algebra tricks (Shirley, et al., 2016).

* Ray Tracing
Ray tracing is a way to make images look incredibly lifelike with effects like reflections and shadows. It’s like tracing the journey of light rays in the digital world to figure out the right color for each pixel.


![(Figure 1: Ray Tracing Basics)](https://d29g4g2dyqv443.cloudfront.net/sites/default/files/pictures/2018/RayTracing/ray-tracing-image-1.jpg)

(NVIDIA. (n.d.). Discover ray tracing. Retrieved October 10, 2023, from https://developer.nvidia.com/discover/ray-tracing)

1. Vector Mathematics:
Ray Representation: Light rays are represented as vectors extending from a point (usually a camera) into the scene, described by the equation R(t) = O + tD. Here, O is the ray's origin, D is its direction, and t is a scalar that moves along the ray.

2. Intersection Calculations:
Geometry Interactions: To find where a ray intersects with objects like spheres, we solve equations like (P-C)·(P-C) - r^2 = 0, where P is a point on the ray, C is the sphere’s center, r is its radius, and · denotes the dot product.
Color and Lighting Calculations:

3. Shadow Rays:
The diagram shows a shadow ray checking if a point is shadowed or lit. A ray is cast from the intersection point to the light source; if it’s blocked by another object, the point remains in shadow.
Recursive Ray Tracing:

4. Reflection and Refraction:
Rays can also reflect or refract at points of contact, governed by the laws of reflection and Snell's law. These secondary rays are calculated using the incident angle and the surface normal.

## 2. How Digital Compositing Works
In Ron Brinkmann's "The Art and Science of Digital Compositing," we learn how filmmakers blend different visuals into a single shot. This process tweaks pixel values using algebra and calculus to pull off effects like creating shadows or making objects appear translucent. Brinkmann explains that mixing these layers smoothly involves math functions like adding and multiplying pixel values (Brinkmann, 2008).

* Blending Modes
Blending modes are like the recipes for deciding how to mix different layers based on math operations like multiply (for making shadows) and screen (for adding highlights).

## 3. Making Visual Effects
Jeffrey A. Okun and Susan Zwerman’s "The VES Handbook of Visual Effects" dives into the complex planning and math that create visual effects. They talk about using projective geometry for tracking camera movements, ensuring that digital elements match up perfectly with live-action footage. Also, they mention using hefty physics equations to simulate natural phenomena like water and fire realistically (Okun & Zwerman, 2021).

* Projective Geometry
Projective geometry is key in visual effects. It helps mimic the real camera’s view in the CGI world, making sure everything lines up just right.

## 4. Math in Computer Graphics
John Vince’s "Mathematics for Computer Graphics" is a treasure trove of the math you need for graphics work. He covers the basics like vectors, which are essential for moving objects around in 3D space, and matrices, which help transform these objects (Vince, 2017).

* Vectors and Matrices
Vectors and matrices are the bread and butter of computer graphics. They help with everything from placing objects in the scene to lighting them correctly.

# Conclusion
The cool blend of math and tech doesn’t just make movies look good; it keeps us glued to the screen. As technology evolves, the math behind it gets even more intriguing, shaping the future of filmmaking. Can’t wait to see where it takes us next!

### References
"Mathematics for Computer Graphics"
* Author: John Vince
* Edition: Often has multiple editions; latest might be 5th
* Year: Latest editions around 2017 (for the 5th edition)

"The Art and Science of Digital Compositing"
* Author: Ron Brinkmann
* Edition: 2nd edition
* Year: 2008

"Fundamentals of Computer Graphics"
* Authors: Peter Shirley, et al. (including Steve Marschner as one of the authors in later editions)
* Edition: The book has multiple editions; the 4th edition was published around 2016

"The VES Handbook of Visual Effects: Industry Standard VFX Practices and Procedures"
* Authors: Jeffrey A. Okun and Susan Zwerman
* Edition: Various editions; ensure the latest edition is used, possibly the 3rd
* Year: Latest editions around 2020 or 2021
***
