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
For static models in world, use SDF.

For moving parts (specifically those that will be controlled via ros), use URDF. Preferably, make Blender models for the visual and collision description of robots when applicable and link to them in the URDF (see [this example from team hector](https://github.com/tu-darmstadt-ros-pkg/hector_quadrotor/blob/474d3e81063d05928b4ebf97e513565bc83909f9/hector_quadrotor_description/urdf/quadrotor_base.urdf.xacro)).  for static models in the world (for example, the tape court).

#### Useful tutorials:
http://wiki.ros.org/urdf/Tutorials