# Introduction

Computer modeling allows engineers and scientists to better understand a system by providing a visual representation of that system.
The key advantages to computer models, as opposed to any other model type, 
are the representation of a system as time progresses and the ability to simulate a system under 
different conditions that are cost effective and immediately controllable. 
Models are able to depict simple systems, such as an oscillating spring, 
or more complex systems, such as the suspension of a car. 

## 1. Oscillating Spring 
The obvious example for computer modeling is to pull from physics. 
After all, physics is the study of natural phenomenon and describes the motion of objects. 
For simplicity, take a look at Hooke's Law of Springs and follow the creation of a simulation of a spring moving back and forth.

### 1.1 Hooke's Law
Hooke's Law is the force of a spring is proportional to 
the opposite of displacement of the spring, compressed or extended, 
and the stiffness of the spring. The magnitude is written as 

$F = kx$. (Halliday et al. 2013)
* **F** The force of the spring. 
* **k** The spring constant or stiffness.
* **x** The displacement in space. 

The vector form is written with a negative to indicate the force will act in the opposite direction of the displacement 
which means the spring will resist changes to itself.
Note the force may be written as the second time derivative of position by the mass (m) like so,

![Hooke's Law](https://th.bing.com/th/id/R.ae4a7d2c5c248f1e7224a038dbd4ef1a?rik=GLeyUlOFxFMWHg&riu=http%3a%2f%2fspiff.rit.edu%2fclasses%2fphys211%2fworkshops%2fw13b%2feqn_a.gif&ehk=xg5xHo7kDt%2bWQvwG7bdoGCKj3EU%2f8rghAbQJq%2bRLCt4%3d&risl=&pid=ImgRaw&r=0)
(Richmond).

Also note, the displacement is written as a vector as it is the difference of positions in a given direction. 
This differential equation obviously gives a sinusoidal solution since the position is 
proportional to its own negative second derivative with some constants mixed in for flavor. 
Renaming k over m as omega squared and only focusing on the simple general solution, the position can be written as such, 

![Oscillatory solution](http://spiff.rit.edu/classes/phys211/workshops/w13b/eqn_c.gif)
(Richmond). 

So $\phi$ is included as a phase shift or the motion beginning at a shifted position and $\omega$ is called the angular frequency, 
the reciprocal of the time it takes to complete an oscillation multiplied by $2\pi$. 
$\overrightarrow{A}$ vector is some amplitude in some direction. Making the oscillation either bigger or smaller. (Halliday et al. 2013)

### 1.2 Spring Simulation

Now imagine a spring hanging from the ceiling with an object attached. 
What would its motion look like? 
From the position we can tell it is oscillating, so a programmer only needs to define variables in some software and let it run like so,

![Spring Motion](https://upload.wikimedia.org/wikipedia/commons/2/25/Animated-mass-spring.gif)
(Svjo 2023).

As can be seen, the motion of the spring is simulated providing a visual understanding of 
the spring's oscillations in a controlled manner as time progresses. 
Altering a condition such as increasing the spring constant, or 
decreasing the mass allows an increase in the angular frequency making the spring go faster like so,

![Faster Spring](https://upload.wikimedia.org/wikipedia/commons/archive/2/25/20130423173748%21Animated-mass-spring.gif)
(Svjo 2023).

A slower spring would have its angular frequency decrease. 

## 2. Car Suspension

The spring simulation provides a good teaching tool for an introductory physics or engineering course.
The applications for this modeling can extend to the suspension of a car. 
Such an animation provides a safe way to view a car's suspension and insightful depiction to engineers 
allowing them to understand how the suspension operates in real time, reacts to stress, and more.

### 2.1 Suspension

As Harris states in a How it Works Article, a car's suspension is supposed "to maximize 
the friction between the tires and the road surface,
to provide steering stability with good handling and to ensure the comfort of the passengers." 
Imperfections, such as bumps, cracks, or rocks, on the road apply forces to the wheels. 
A bump causes the wheel to move up and down in the normal direction of the road (Harris 2005).

![norm](http://citadel.sjfc.edu/faculty/kgreen/vector/Block1/plane/plane_cont.gif) 
(Green 2012).

The magnitude depends on how large the bump is.
The wheel experiences an change of momentum in the road's norm direction as 
it passes over the imperfection.
"Without an intervening structure, all of energy is transferred to the frame, 
which moves in the same direction" as the wheel. 
This can cause the tires to completely lose contact with the road. 
And according to Newton, what comes up, must come down with the force of its weight due to gravity, 
$F_{w}=mg$ (Harris 2005). 

Like so,

![Bump](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExcTdjcXFqcGFyNWNhaGVscmNjYnd5dGY5MWZkMGFvZXZwd3FhbW55cSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/xTiTnLJ2x3f2Q6LhCw/giphy.webp) (Car 2018).

A Suspension system absorbs the energy caused by the bump (Harris 2005).

The study of the forces at work on a moving car is called **vehicle dynamics**.
Most automobile engineers consider the dynamics of a moving car from two perspectives:

* **Ride** A car's ability to smoothly.
* **Handling** A car's ability to maneuver.

These two characteristics can be further led into road isolation, road holding and cornering.

![](https://media.hswstatic.com/eyJidWNrZXQiOiJjb250ZW50Lmhzd3N0YXRpYy5jb20iLCJrZXkiOiJnaWZcL2Nhci1zdXNwZW5zaW9uLXRhYmxlLnBuZyIsImVkaXRzIjp7InJlc2l6ZSI6eyJ3aWR0aCI6ODI4fX19)
(Harris 2005)

We won't delve too deep into suspension as this wiki is about math in computer modeling. 
Here is a link to the How it Works Article if you're interested: 
[Car Suspension](https://auto.howstuffworks.com/car-suspension.htm)

### 2.2 Suspension Simulation

Take a look at a specific case of when modeling was used. 

Bremar Automotion used Altair MotionSolve, a Multi Body Dynamics (MBD) simulation package to 
analyze the triangulated 4 bar rear suspension systems to provide some guidelines 
around the strength of the arms and the loads that go into the chassis for Cartech (Training 2024).

The MBD normally uses either equations of motions are derived from the Newton-Euler equations or Lagrange’s equations.

Newton-Euler equations are
 $`\overrightarrow{F} = m\overrightarrow{a} = m\dot{\overrightarrow{v}} = m\ddot{\overrightarrow{x}} = \dot{\overrightarrow{p}}`$, 
with the dot indicating a time derivative and p is the momentum.
The Lagrangian is the difference of the energies, 
$`\mathcal{L} = K-U`$, 
and to find a solution 
$`\frac{\partial \mathcal{L}}{\partial x}-\frac{d}{dt}\frac{\partial \mathcal{L}}{\partial \dot{x}} = 0`$ 
must be solved.

Bremar Automotion first modeled the ride and roll characteristics of a 4 Bar Rear Suspension system (Training 2024).

![Car suspension](https://bremarauto.com/wp-content/uploads/2024/09/4bar-3-1-1024x410.gif)

_Ride and Roll Animations_ (Training 2024).

Followed by modeling the rest of the car and analyzing the suspension under varying condition such as cornering and taking a ramp (Training 2024).

![Car moving](https://bremarauto.com/wp-content/uploads/2024/09/4bar-5.gif)

_Low Speed Ramp Animation_ (Training 2024).

A link to the article by Bemar Automation for more detail: 
[4 Bar Rear Suspension](https://www.bremarauto.com/case-studies/4-bar-rear-suspension)

Bremar ran different simulations multiple times, each time varying parameters and conditions, 
and observing the suspension reaction as time progress.
Computer modeling allowed Bremar to analysis the suspension system in a way 
that was cost effective and controllable without needing to build a full-scale model (Training 2024).

# Conclusion

Computer models are able to depict simple systems, such as springs, 
to more complex systems, such as the suspension of a car. 
The advantages to these simulation
are a cost effective and immediately controllable representation 
of a system as time progresses and the ability to simulate a system under 
varying conditions. 
Computer modeling allows engineers, scientists, and anybody with an interest of some system, 
to better understand a system by providing a visual representation of that system.

# References
Car crash gif. (2018).
 Retrieved November 18,2024, from https://giphy.com/gifs/crash-accident-car-xTiTnLJ2x3f2Q6LhCw 

Green, K. (2012). 
Retrieved November 18,2024, from http://citadel.sjfc.edu/faculty/kgreen/vector/Block1/plane/node6.html 

Halliday, D., Resnick, R., & Walker, J. (2013). 
Fundamentals of physics extended. New York, New York: Wiley. 

Harris, W., & Hall-Geisler, K. (2005). How car suspensions work. 
Retrieved November 18,2024, from https://auto.howstuffworks.com/car-suspension.htm 

Richmond, M. (n.d.). Theory of damped harmonic motion. 
Retrieved November 18,2024, from http://spiff.rit.edu/classes/phys211/workshops/w13b/damped_theory.html 

Svjo. (2023). 
Retrieved from https://commons.wikimedia.org/wiki/File:Animated-mass-spring.gif 

Training, R. (2024). 4 Bar Rear Suspension. Retrieved November 18,2024, 
from https://www.bremarauto.com/case-studies/4-bar-rear-suspension 