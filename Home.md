Welcome to the ROS EndE-ffector wiki!

# How to compile

Using a catkin workspace:

```
cd ~
mkdir -p ros_ee_catkin_ws/src
cd ros_ee_catkin_ws/src
catkin_init_workspace
git clone https://github.com/ADVRHumanoids/ROSEndEffector.git
cd ..
catkin_make
````

# How to run a two fingers gripper example

```
cd ~
. ros_ee_catkin_ws/devel/setup.bash
roslaunch ros_end_effector two_finger_ee_startup.launch
```

# How to run a more complex end-effector example

```
cd ~
. ros_ee_catkin_ws/devel/setup.bash
roslaunch ros_end_effector test_ee_startup.launch
```

# How to run a primitive

For a Grasp primitive just publish on the **/ros_end_effector/grasp** a _ros_end_effector/EEGraspControl_ message, for example:

```
rostopic pub /ros_end_effector/grasp ros_end_effector/EEGraspControl "seq: 0
stamp:
  secs: 0
  nsecs: 0
percentage: 0.7" 
```

For a Pinch primitive just publish on the **/ros_end_effector/pinch** a _ros_end_effector/EEPinchControl_ message, for example:

```
rostopic pub /ros_end_effector/pinch ros_end_effector/EEPinchControl "seq: 0
stamp: {secs: 0, nsecs: 0}
finger_pinch_1: 'finger_1'
finger_pinch_2: 'finger_3'
percentage: 0.5" 
```

In the above example it is assumed that the end-effector in use contains "finger_1" and "finger_3" chains.
In a future work we will automatize the selection of the Pinch fingers.

