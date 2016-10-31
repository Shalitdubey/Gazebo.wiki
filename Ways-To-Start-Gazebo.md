### ROS Ways To Start Gazebo
There are several rosrun commands for starting Gazebo:

•	Launch both the server and client together

        rosrun gazebo_ros gazebo

•	Launch the Gazebo server only

        rosrun gazebo_ros gzserver

•	Launch the Gazebo client only
 
        rosrun gazebo_ros gzclient

•	Launches the Gazebo server only, in debug mode using GDB

        rosrun gazebo_ros debug

•	Additionally, you can start Gazebo using roslaunch

        roslaunch gazebo_ros empty_world.launch





### Block Diagram
![](https://cloud.githubusercontent.com/assets/23021684/19843098/20aea2b0-9eed-11e6-9edf-a636b8450547.png)
