Last updated: 2020.04.19

# Launch file description
This page describes the launch file descriptions found in the __nissan_bringup__ package.

## Folder organization
In the _launch_ folder, launch files are organized as the following:
- __low_level__: launch files to bringup low-level vehicle control related drivers.
- __sensory__: launch files to bringup sensors.
- __test__: launch files for test purposes only.
- __tf_setup__: launch files to bringup direct-GPS localization in UTM absolute frame. WARNING! Always use RTK-capable sensor for these launch files.
- __obsolete__: don't care about it, this folder contains reference launch files to create new launch files.

## Launch file description
The following launch files are the top-level launch files:
- __nissan.leaf.bringup.2020.A.launch__: most recent version containing every sensor and actuator required for data-acquisition and stanadard operation (camera, LIDAR, CAN interface)
- __nissan.leaf.bringup.launch__: all sensors, without the camera
- __nissan.leaf.staticbringup.ref.launch__: launch static TF publishers. It adds the static transformation of all sensors, relative to the rear axle midpoint.

# Nomenclature
We follow the ROS and SAE standard denotation regarding coordinate systems, and transformation namings.

Some remarks, on transformation frames:
- __world__: if a proper localization method is used (e.g. NDT) it is the absolute global frame, originated by geocoordinates.
- __map__: global frame of localization. It may be absolute or relative (i.e. originated in a local reference frame), depending on the used localization method (direct-GPS, NDT, SLAM).
  - If direct-GPS localization is used, this is the absolute global frame.
  - Depending on the localization method, this is the relative global frame.
- __base_link__: local frame of the vehicle, originated in the rear-axle of the vehicle. All sensors are relative to this frame.