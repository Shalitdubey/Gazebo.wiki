ROS Indigo

* Indigo is using the gazebo 2.x series, start by installing it:

  _sudo apt-get install -y gazebo2_

* Download the source code from the gazebo_ros_pkgs github repository:

 _ cd ~/catkin_ws/src_
  _git clone https://github.com/ros-simulation/gazebo_ros_pkgs.git -b indigo-devel_

* Check for any missing dependencies using rosdep:

  _rosdep update_
  _rosdep check --from-paths . --ignore-src --rosdistro indigo_

* You can automatically install the missing dependencies using rosdep via debian install:

 _ rosdep install --from-paths . --ignore-src --rosdistro indigo -y_