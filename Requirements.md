* [Install ROS](http://wiki.ros.org/melodic/Installation/Ubuntu)
* [Create catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)
* Install navigation `sudo apt-get install ros-melodic-navigation`
* Install gmapping `sudo apt-get install ros-melodic-gmapping`
* Install rtabmap-ros `sudo apt-get install ros-melodic-rtabmap-ros`
* Install simple4wd
`cd ~/catkin_ws/src`
`git clone https://github.com/hoser21/simple4wd.git`
* Compile catkin workspace 
`cd ~/catkin_ws/`
`catkin_make`
* Update Gazebo to latest 9.X.X and install libgazebo9-dev ([walk-through](http://gazebosim.org/tutorials?cat=install&tut=install_ubuntu&ver=9.0#Alternativeinstallation:step-by-step) use alternative installation)
`mkdir ~/.gazebo/models`
`cp ~/catkin/src/simple4wd/simple4wd_gazebo/models/heightmap ~/.gazebo/models/`