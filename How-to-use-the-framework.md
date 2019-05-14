Before even trying to run any files, we must source everything to be able to use ROS in the terminal. Running the following commands will source ROS:

`source /opt/ros/<distro>/setup.bash`

`cd ~/catkin_ws`

`source ./devel/setup.bash`

where `catkin_ws` is the workplace, where ros nodes are located.

where `<distro>` is the name of ROS distribution, like melodic, kinetic, etc.

There are two ways, the framework can be launched. The easiest way is to use the .launch file to run all of the necessary files at the same time, however if requires a .launch file to be created first. The other way is to manually run the files in the terminal. Note: the ethercat_master.cpp requires root to launch.

Easy/fast way:

`roslaunch {package} {name of launch file}`

where:

{package} should be `darwinop_urdf_tester` if downloaded from this repo or used on the original machine.

{name of launch file} for example is `displayDarwin.launch` on the original machine

Inputting `roslaunch darwinop_urdf_tester displayDarwin.launch` to the terminal will run RVIZ and will be waiting for joints to be published to rostopic.


Manual way:

In order to have anything to use ros, we need to run the ros master first with this command in the terminal:

`roscore`

After having the ros master operational, we can run the rest of our files, using this general command:

`rosrun {package} {executable} {optional: parameters}`

For example, inputting `rosrun darwinop_urdf_tester ethercat_master.cpp enp1s0` will run the ethercat master from our node. `enp1s0` is the ethernet socket, connecting the machine and the slave.

This is the list of files needed to work _(for more information on how these files interact with each other, see **The logic of the framework**)_

ethercat_master.cpp

joint_moverDarwin.cpp

displayDarwin.launch

