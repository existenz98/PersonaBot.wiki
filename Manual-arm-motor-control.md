Turn on low level ROS2 nodes on the control computer


1. Enable EtherCAT driver
```bash
/etc/init.d/ethercat start
ethercat slaves
```

2. Launch ROS2 nodes for motor control and robot control
```bash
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


***


How move.sh actually works:
```
ros2 topic pub /cmdsub interface/msg/RobotCommd "{mode : 1, joint: [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0], robotvel : [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]}" -r 1
```
Motor sequence: 0-1腰部 2-8右臂 9-15左臂
角度值：  度 （不是弧度）
