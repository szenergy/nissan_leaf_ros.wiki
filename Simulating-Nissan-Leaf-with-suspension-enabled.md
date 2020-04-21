# Used suspension model
Our vehicle simulation uses the widespread full-vehicle model used in dynamic simulation of automobiles.

# Gazebo and suspension
Gazebo uses ODE as default physics engine.
 
Regarding spring models, this is bad news. ODE is prone to be numerically unstable when suspension model is calculated.

Fortunately there are other physical engines supported by Gazebo that are capable of simulating suspension, like Bullet, OpenSIM, and DART. These are a little more recent implementations and more robust to numerical instabilities.