1. Create a ROS 2 workspace and place the exercise files in it:
  mkdir -p ~/ros2_ws/src
  mkdir -p ~/ros2_ws/bags
  cd ~/ros2_ws
  source /opt/ros/humble/setup.bash
  colcon build
  source install/setup.bash
2. Determine how many topics are in the bag:
  ros2 bag info ~/ros2_ws/bags/rosbag2_2024_11_22-00_32_31
Ci sono 5 topics nella bag:
/imu/acceleration;
/imu/angular_velocity;
/imu/data;
/zed2i/zed_node/left_gray/image_rect_gray;
/system_info
4. Determine the Hz of the topic image
Nel primo terminale eseguo:
  ros2 bag play  ~/ros2_ws/bags/rosbag2_2024_11_22-00_32_31  -l
Nel secondo terminale:
  source ~/ros2_ws/install/setup.bash
  ros2 topic hz /zed2i/zed_node/left_gray/image_rect_gray
Risulta: 29.36 con dev=0.002
5. Determine the Hz of the topic system
Sempre nel secondo terminale eseguo:
  ros2 topic hz /system_info
Risulta: 2 Hz con dev: 0.0004 (anche se successivamente tende a diminuire sui 1.7; 1.64)
6. Determine what does the topic system return
  ros2 topic echo /system_info
  ros2 interface show sysmonitor_interfaces/msg/Sysmon
Ritorna 6 campi float64 :
- cpu_usage: percentuale di utilizzo della CPU (15.4)
- cpu_temp: temperatura della CPU (55.78)
- ram_usage: utilizzo della ram (9.7)
- gpu_usage: percentuale di utilizzo della GPU (62.6)
- gpu_temp: temperatura della GPU (51.12)
- gpuram_usage: (1179.0)
