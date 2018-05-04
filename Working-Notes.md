# URDF
## types of joints:
+ continuous: joints without limits in motion (can these spin forever in one direction?)
+ revolute: joints with specified limits in motion (ex: jaws of life; can only open a fixed amount)
+ prismatic: move in one dimension (ex: hydraulic press)
## useful tools:
http://wiki.ros.org/urdf#Getting_Started
## xacro features
http://wiki.ros.org/xacro#Math_expressions

## how do I control a robot in gazebo from ros?
http://wiki.ros.org/urdf/Tutorials/Using%20a%20URDF%20in%20Gazebo
by specifying two things: **Plugins** and **Transmissions**
### Plugins
To link Gazebo and ROS, we specify the plugin in the URDF, right before the closing </robot> tag:
```xml
<gazebo>
  <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
    <robotNamespace>/</robotNamespace>
  </plugin>
</gazebo>
```
### Transmissions
For every non-fixed joint, we need to specify a transmission, which tells Gazebo what to do with the joint.
