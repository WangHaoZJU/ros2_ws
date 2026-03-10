##0 依赖
```
  sudo apt install libopencv-dev python3-opencv
  sudo apt-get install ros-$ROS_DISTRO-tf-transformations
```

##1 启动相机节点 
```
  ros2 launch realsense2 rs_launch.py
```
##2 启动机械臂控制程序
```
  bash can_activate.sh can0 1000000
  ros2 launch piper start_single_piper.launch.py can_port:=can0
```
   启动moveit 控制机械臂
```
  ros2 launch piper_no_gripper_moveit demo.launch.py (no gripper)
```
##3 启动相机识别
```
  ros2 launch aruco_ros single.launch.py
```

##4 启动相机标定
```
  #ros2 run handeye_calibration_ros handeye_calibration --ros-args -p piper_topic:=/piper_ctrl_node/end_pose -p marker_topic:=/aruco_single/pose  -p mode:=eye_in_hand
  ros2 run handeye_calibration_ros handeye_calibration --ros-args \
    -p piper_topic:=/end_pose \
    -p marker_topic:=/aruco_single/pose \
    -p mode:=eye_in_hand
```
