# Gazebo

Issues with starting gazebo?
```sh
killall gzserver # remove any zombie gzserver processes
killall gzclient # for good measure
```

# Model Format
### Issue: What format should be used?
+ Gazebo's preferred model format is [SDF](http://sdformat.org/spec).
+ ROS's preferred (and only?) robot description format is [URDF](http://wiki.ros.org/urdf). URDF must be used to set up [ros_control](http://gazebosim.org/tutorials/?tut=ros_control) with robot models.
+ Gazebo supports URDF by converting it to SDF under the hood.
### Decision:
Use URDF for moving parts (specifically those that will be controlled via ros). Use SDF for static models in the world (for example, the tape court).

#### Useful tutorials:
http://wiki.ros.org/urdf/Tutorials