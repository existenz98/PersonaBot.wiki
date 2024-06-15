Motor sequence: 0-1腰部 2-8右臂 9-15左臂
角度值：  度 （不是弧度）


# Control computer : Enable EtherCAT, Launch nodes

1. Enable EtherCAT driver
```bash
/etc/init.d/ethercat start
ethercat slaves
```

2. Launch ROS2 nodes for motor control and robot control
```bash
source /opt/ros/humble/setup.bash

cd robot_-v4
source install/setup.bash

ros2 launch motor_node motor_node.launch.py
ros2 launch robot_node robot_node.launch.py 
```

3. Start EtherCAT commnication
```bash
sh scripts/start.sh 

# check if it is working properly:
ros2 topic echo /pdo_raw 
ros2 topic list
```

4. Move robot arm by sending commands

```
cd scripts/
```

Enable the motors
```
sh enable.sh
```

Send movement command
```
sh move.sh
```

Disable the motors
```
sh disable.sh
```


How move.sh actually works:
```
# enable
ros2 topic pub /cmdsub interface/msg/RobotCommd "{mode : 3}" -r 1

# move
ros2 topic pub /cmdsub interface/msg/RobotCommd "{mode : 1, joint: [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0], robotvel : [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]}" -r 1

# disable
ros2 topic pub /cmdsub interface/msg/RobotCommd "{mode : -1}" -r 1
```


***

# Upper Computer

### 1. Build ROS2 package for message interface
go to PersonaBot\3rdParty\body_arms\ros\cmdsub_ws

```
colcon build
```

1.1  if you see 'em' related error:
```
pip install empy==3.3.4
```

1.2 if you see other errors
```
sudo apt install python3-colcon-common-extensions
sudo apt install python3-rosdep2
rosdep install --from-paths src -y --ignore-src
rosdep update
```

1.3 if you see 'catkin' related error
```
pip install catkin_pkg
```

1.4 if you see 'lark' related error
```
pip install lark
```

### 2. Send ros message

```
source install/setup.bash
```

Check if you can see the data structure of RobotCommd
```
ros2 interface show interface/msg/RobotCommd
```

Try rotate arm
```
# enable the motors:
ros2 topic pub /cmdsub interface/msg/RobotCommd "{mode : 3}" -r 1      

# rotate right arm joint 1 for 10 degrees:
ros2 topic pub /cmdsub interface/msg/RobotCommd "{mode : 1, joint: [0,0,-10,0,0,0,0,0,0,0,0,0,0,0,0,0], robotvel : [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]}" -r 1

# disable the motors:
ros2 topic pub /cmdsub interface/msg/RobotCommd "{mode : -1}" -r 1
```