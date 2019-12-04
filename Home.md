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

# How to run it

```
cd ~
. ros_ee_catkin_ws/devel/setup.bash
roslaunch ....
```

# How to run a primitive


