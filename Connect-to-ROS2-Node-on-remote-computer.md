ROS code running computer A can connect a ROS node running in the different computer B, as long as A and B are in the same local network.

ROS2 command-line tools that you can use to verify the connection to the node and try sending commands:
Here we use /cmdsub as an example.  This node controls robot body and arm motors.

0. Verify Network Setup
Ping the Remote Machine
Ensure your computer can reach the remote machine where the ROS2 node is running:
```
ping <remote_machine_ip>
```

Check ROS2 Environment Setup
```
echo $ROS_DOMAIN_ID
```

1. Lists all the active nodes in the ROS2 system.
```
ros2 node list
```
If the node is running and accessible, you should see the node name in the output.

1.1 Check Node Info
Get detailed information about a specific node:
```
ros2 node info /cmdsub
```

2. Lists all the available topics in the ROS2 system.
```
ros2 topic list
```
Run this command to see if the topic /cmdsub is listed.  

3. Find information about the specified topic, including the message type and the publishers and subscribers.
```
ros2 topic info /cmdsub
```
It can help you verify if the topic is using the expected message type.
Check Topic Type, Ensure the message type for the topic is correct:
```
ros2 topic type /cmdsub
```

4. Subscribes to the specified topic and displays the received messages in real-time. 
```
ros2 topic echo /cmdsub
```

5. Publishes a message to the specified topic
```
ros2 topic pub /cmdsub std_msgs/msg/Int16MultiArray "data: [1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 500, 500, 500, 500, 500, 500, 500, 500, 500, 500, 500, 500, 500, 500, 500, 500, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 100]"
```
```
ros2 topic pub /cmdsub robot_interfaces/msg/RobotCommand '{enable: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], mode: 3, joint: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], robotvel: [0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1, 0.1], posel: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0], poser: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]}'
```
Adjust the values of the message fields (enable, mode, joint, robotvel, posel, poser) accordingly.

6. Record a Bag File
Record a ROS2 bag file to capture all messages being exchanged. This is useful for offline analysis:
```
ros2 bag record -a
```

***
Firewall settings:
```bash
sudo iptables -A INPUT -p tcp --dport 11311 -j ACCEPT
sudo iptables -A OUTPUT -p tcp --sport 11311 -j ACCEPT
sudo iptables -A INPUT -p udp --dport 11311 -j ACCEPT
sudo iptables -A OUTPUT -p udp --sport 11311 -j ACCEPT
sudo iptables -A OUTPUT -o lo -j ACCEPT
```

***
Windows WSL2 Ubuntu:

You need to let the VM to have use the same IP as Host Windows system.   To do this, is enabling 'mirrored' network mode:

https://learn.microsoft.com/en-us/windows/wsl/networking#mirrored-mode-networking

https://learn.microsoft.com/en-us/windows/wsl/wsl-config#configuration-settings-for-wslconfig

1. shutdown wsl
2. edit .wslconfig file
3. add networkingMode=mirrored
