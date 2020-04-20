# System requirements
Ensure that your computer is equipped at least with the following:
- NVIDIA GTX 9x. It should be NVIDIA: unfortunately, everything nowadays is implemented in CUDA.
- At least 4-cores on your CPU
- 16 GB memory at least

Also, Autoware (autoware.ai) is useful as ever.
# Preliminaries
The launch files are named in the following convention:
- __ABS__: global frame is defined in the UTM frame. Useful when a precise GNSS source is available.
- __REL__: relative to starting point. Useful when no reliable GNSS source is available.

# Start Nissan leaf in simulation
Ensure that you have downloaded __szenergy-gazebo__ in your workspace. After you have built your workspace, issue the following commands (all in a separate terminal):
```bash
rosrun gazebo_ros gzserver
roslaunch szelectricity_description nissan.leaf.3d.gen.launch
roslaunch nissan_sim_bringup test.localtrajectory.abs.launch
```
Enjoy your very own Nissan Leaf test vehicle in simulation!

# Issues
The simulation CPU usage is considerably high. The collision geometry is currently low-poly.

The problem is traced back to the update model of the simulation plugin. Hopefully, this problem will be fixed soon.