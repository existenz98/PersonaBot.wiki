# Easy way: RoboStack + Conda + Mamba
Reference: https://medium.com/@sseongha11/ros-robot-operating-system-setup-636b29eeca26
1. Install Conda
2. Install Mamba
3. Create python environment using Mamba
4. mamba install ros-humble-desktop   (ROS2)
5. mamba install ros-noetic-desktop   (ROS1)
Note: Must install ROS2 first then install ROS1.   The reverse order won't work.

Test: run python,   import rospy,   import rclpy
(rospy is ROS1 interface for Python,   rclpy is ROS2 interface)


# Hard way: Build ROS1 from source code
https://gist.github.com/Meltwin/fe2c15a5d7e6a8795911907f627255e0
The process is pretty similar to the standard [installation from source](http://wiki.ros.org/noetic/Installation/Source) except for some fixes that you will have to make during the installation.

# Standard way of Intalling ROS2
https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html
Standard way of installing Debian packages for ROS 2 Humble for on Ubuntu Jammy (22.04).
Note:
1. Only supports Python 3.10
2. after installation, run before running python:
```bash
source /opt/ros/humble/setup.bash
```
test:  import rclpy   

3. If you see Error 'libstdc++.so.6: version `GLIBCXX_3.4.30' not found'
```bash
ln -sf /usr/lib/x86_64-linux-gnu/libstdc++.so.6 ${CONDA_PREFIX}/lib/libstdc++.so.6
```
reference: https://askubuntu.com/questions/1418016/glibcxx-3-4-30-not-found-in-conda-environment
