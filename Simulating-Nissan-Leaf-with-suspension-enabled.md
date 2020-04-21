# Used suspension model
Our vehicle simulation uses the widespread full-vehicle model used in dynamic simulation of automobiles.

# Gazebo and suspension
Gazebo uses ODE as default physics engine.
 
Regarding spring models, this is bad news. ODE is prone to be numerically unstable when suspension model is calculated.

Fortunately there are other physical engines supported by Gazebo that are capable of simulating suspension, like Bullet, OpenSIM, and DART. These are a little more recent implementations and more robust to numerical instabilities. To enable this, you have to install Gazebo from source (http://gazebosim.org/tutorials?tut=install_from_source&cat=install) and ensure that all engines are available.

To change physics engine for a simulation session, start Gazebo with the following argument (in the following example to Bullet engine):
```
rosrun gazebo_ros gzserver -e bullet
```

## Load Nissan Leaf with suspension
As you have a Gazebo running with the proper physics engine, you can load it now:
```bash
roslaunch nissan_gazebo_sim nissan.leaf.3d.gen.suspension.launch
```