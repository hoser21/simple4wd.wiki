## Prerequisites 
- Ubuntu 18.04

## Installation
```
sudo apt-get install python3-rosdep python3-rosinstall-generator python3-wstool python3-rosinstall build-essential

sudo rosdep init

rosdep update

mkdir ~/ros_catkin_ws

cd ~/ros_catkin_ws

rosinstall_generator ros_comm --rosdistro melodic --deps --tar > melodic-ros_comm.rosinstall

wstool init -j8 src melodic-ros_comm.rosinstall

export ROS_PYTHON_VERSION=3

rosdep install --from-paths src --ignore-src --rosdistro melodic -y

./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release
```