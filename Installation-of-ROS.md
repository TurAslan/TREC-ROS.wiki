After configuring rt-kernel visit http://wiki.ros.org/ROS/Installation and choose the right distribution of ROS. If you installed Linux 18.04, choose ROS Melodic.

The following is an example to how install ROS Melodic on Linux 18.04:

Open the terminal and run the following commands after each other:

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`

`sudo apt update`

`sudo apt install ros-melodic-desktop-full`

`sudo rosdep init`

`rosdep update`

`echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc`'

`source ~/.bashrc`

For more information, visit: http://wiki.ros.org/melodic/Installation/Ubuntu