# Introduction

Computer modeling allows engineers and scientists to better understand a system by providing a visual representation of a system.
The key advantage to computer models, as opposed to any other model type, is the representation of a system as time progresses 
and the ability to simulate a system under different conditions. 
Models are able to depict simple systems, such as an oscillating spring, 
or more complex systems, such as traffic flow. 

## Oscillating Spring 
The obvious example for computer modeling is to pull from physics. 
After all, physics is the study of natural phenomenon and describes the motion of objects. 
For simplicity, take a look at Hooke's Law of Springs and follow the creation of a simulation of a spring moving back and forth.

### Hooke's Law
Hooke's Law is the force of a spring is proportional to 
the opposite of displacement of the spring, compressed or extended, 
and the stiffness of the spring. Written as 

**F = -kx.** (Halliday et al. 2013)
* **F** The force of the spring. 
* **k** The spring constant or stiffness.
* **x** The displacement in space. 

The negative is to indicate the force will act in the opposite direction of the displacement 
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

Phi is included as a phase shift or the motion beginning at a shifted position and omega is called the angular frequency, 
the reciprocal of the time it takes to complete an oscillation multiplied by 2Pi. 

Now imagine a spring hanging from the ceiling with an object attached. What would its motion look like? 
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

### Spring Applications
The spring simulation provides a good teaching tool for an introductory physics or engineering course.
The applications for this are modeling more complex systems such as suspension of a car.

![Car suspension](https://www.bremarauto.com/images/portfolio/4bar-3.gif)
_Ride and Roll Animations: Bremar Automotion modeling the ride and roll characteristics of a 4 Bar Rear Suspension system_ (Training 2024).

Bremar Automotion used Altair MotionSolve, a Multi Body Dynamics (MBD) simulation package to analyze the triangulated 4 bar rear suspension systems to provide some guidelines around the strength of the arms and the loads that go into the chassis for Cartech. 

A link to the article by Bemar Automation: [4 Bar Rear Suspension](https://www.bremarauto.com/case-studies/4-bar-rear-suspension)

This is just another physical system for example, but what about modeling a system that has a sociological component?  How would programmers go about modeling a system like traffic when humans behavior is a component to the behavior of traffic?

## Traffic Flow Models
To create an effective model of traffic flow, a few assumptions must be made.

Planners and engineers use data to create mathematical models that describe how traffic moves 
and predict where congestion might occur. 
By analyzing traffic flow, experts can predict and address traffic issues, optimize designs, 
and improve safety and efficiency on highways and streets.
Traffic flow models are vital for managing traffic flow and reducing bottlenecks. 

### Traffic Flow theory 
Traffic Flow Theory is the study of the movement of vehicles and pedestrians on roadways. 
The study that examines how traffic behaves and moves on roadways. 
It looks at the interactions between vehicles, drivers, and road infrastructure. 
The theory seeks to understand how traffic density, speed, 
and flow interact to form patterns of congestion, free flow, or gridlock.
Traffic flow is typically measured in terms of the number of vehicles passing a point on the road per unit of time. 

**Core Concepts:**
* **Flow** 
The rate at which vehicles pass a point on a road.
* **Density**
The number of vehicles occupying some length of the road.
* **Speed**
The average speed of vehicles on the road.

### Applications

**Traffic Management and Control Systems**

**Highway Capacity Design**

**Public Transit Planning**





## References

-[Macroscopic traffic models ppt](https://web.mit.edu/1.041/www/lectures/L5-traffic-flow-theory-2024sp.pdf)
