# ROS 2 Humble Getting Started Guide

## System Prerequisites and CUDA Setup

### NVIDIA Driver and CUDA Installation
The following steps will install the NVIDIA driver and CUDA toolkit necessary for GPU acceleration in ROS 2 applications.

#### System Update
First, ensure your system is up to date:
```bash
sudo apt update && sudo apt upgrade -y
```

#### Driver Installation
Install the NVIDIA driver 535, which provides optimal compatibility with CUDA 12.2:
```bash
sudo apt install nvidia-driver-535
```

#### CUDA Toolkit Installation
Install the CUDA toolkit and specific CUDA version:
```bash
sudo apt install nvidia-cuda-toolkit
sudo apt install cuda-12-2
sudo reboot
```

### CUDA Verification and Configuration

#### Basic Verification
After reboot, verify the CUDA installation:
```bash
nvcc --version
nvidia-smi
```

#### Initial CUDA Path Configuration
Set up the basic CUDA environment variables:
```bash
export PATH=/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
export CUDA_HOME=/usr/local/cuda
source ~/.bashrc
```

#### Version Verification
After configuration, you should see this output when checking CUDA version:
```bash
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Tue_Aug_15_22:02:13_PDT_2023
Cuda compilation tools, release 12.2, V12.2.140
Build cuda_12.2.r12.2/compiler.33191640_0
```

### Advanced CUDA Configuration

#### Permanent Path Configuration
For consistent CUDA detection across builds and sessions:
```bash
export CUDA_HOME=/usr/local/cuda-12.2
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

#### Environment Verification
Confirm environment variables are set correctly:
```bash
echo $CUDA_HOME
echo $PATH
echo $LD_LIBRARY_PATH
```

#### Build Configuration
When building ROS 2 packages with CUDA support:
```bash
rm -rf build/ install/ log/
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release -DCUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda-12.2
```

## ZED Camera Integration

### Workspace Setup

#### Create ROS 2 Workspace
Initialize the workspace structure:
```bash
mkdir -p ~/ros2_ws/src/
cd ~/ros2_ws/src/
```

#### Clone ZED Wrapper
Get the ZED ROS 2 wrapper source:
```bash
git clone https://github.com/stereolabs/zed-ros2-wrapper.git
cd ..
sudo apt update
```

#### Install Dependencies
Use rosdep to handle dependencies:
```bash
rosdep install --from-paths src --ignore-src -r -y
```

#### Build Wrapper
Compile the ZED wrapper:
```bash
colcon build --symlink-install --cmake-args=-DCMAKE_BUILD_TYPE=Release
```

#### Environment Setup
Configure the ROS 2 environment:
```bash
echo source $(pwd)/install/local_setup.bash >> ~/.bashrc
source ~/.bashrc
```

### ZED SDK Installation

#### Prerequisites
Install required compression library:
```bash
sudo apt install zstd
```

#### SDK Installation Steps
1. Download the SDK from [Stereolabs Developer Portal](https://www.stereolabs.com/en-de/developers/release)
2. Make the installer executable and run it:
```bash
chmod +x <file>.run
sudo ./<file>.run
```

### ZED Examples and Tools

#### Clone Examples Repository
```bash
cd ~/ros2_ws/src/
git clone https://github.com/stereolabs/zed-ros2-examples.git
```

#### Build Examples
```bash
cd ~/ros2_ws/
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --cmake-args=-DCMAKE_BUILD_TYPE=Release
```

#### Source Environment
```bash
source ~/ros2_ws/install/setup.bash
source /opt/ros/humble/setup.bash
source ~/ros2_ws/install/setup.bash
```

### ZED Camera Operation

#### Basic Camera Launch
Launch the ZED camera node:
```bash
ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zed2i
```

#### Visualization
Launch RViz2 with ZED configuration:
```bash
ros2 launch zed_display_rviz2 display_zed_cam.launch.py camera_model:=zed2i
```

#### Available ZED Tools
The following tools are installed in `/usr/local/bin/ZED_`:
- ZED_Calibration: For camera calibration
- ZED_Diagnostic: System diagnostic tool
- ZED_Sensor_Viewer: Raw sensor data viewer
- ZED_Depth_Viewer: Depth map visualization
- ZED_Explorer: File and stream explorer
- ZED_SVO_Editor: Recording editor

## Navigation Setup

### Package Installation

#### Navigation Stack
Install Nav2 packages:
```bash
sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup
```

### TurtleBot3 Configuration

#### Environment Setup
Configure TurtleBot3 and Gazebo:
```bash
source /opt/ros/humble/setup.bash
export TURTLEBOT3_MODEL=waffle
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/opt/ros/humble/share/turtlebot3_gazebo/models
export GAZEBO_RESOURCE_PATH=/usr/share/gazebo-11:$GAZEBO_RESOURCE_PATH
export USE_SIM_TIME=true
source ~/.bashrc
```

### Navigation Stack Launch

#### Launch Sequence
Launch required components in separate terminals:
```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=True
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=True
ros2 run rviz2 rviz2 -d /opt/ros/humble/share/nav2_bringup/rviz/nav2_default_view.rviz
ros2 run turtlebot3_teleop teleop_keyboard
```

## Advanced Configuration and Troubleshooting

### DDS Implementation

#### FastRTPS Installation
Install FastRTPS DDS implementation:
```bash
sudo apt install ros-humble-rmw-fastrtps-cpp ros-humble-rmw-fastrtps-shared-cpp
```

#### CycloneDDS Configuration
Set CycloneDDS as default:
```bash
echo "export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp" >> ~/.bashrc
source ~/.bashrc
```

### Alternative Navigation Methods

#### All-in-One Launch
Launch navigation stack with simulation:
```bash
source /opt/ros/humble/setup.bash
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False
```

### Gazebo Troubleshooting

#### Basic Reset
For simple Gazebo issues:
```bash
killall -9 gzserver gzclient
ros2 daemon stop
ros2 daemon start
source /opt/ros/humble/setup.bash
source ~/.bashrc
export USE_SIM_TIME=true
```

#### Complete Reset
For persistent Gazebo problems:
```bash
source ~/.bashrc
source /opt/ros/humble/setup.bash
source /usr/share/gazebo/setup.sh
killall gzserver gzclient
ps aux | grep gz
sudo pkill -9 -f gz
ps aux | grep gz | awk '{print $2}' | xargs sudo kill -9
for id in $(ipcs -m | awk '/arman/ {print $2}'); do sudo ipcrm -m $id; done
ps -eo pid,ppid,cmd | grep gz | grep -v grep | awk '{print $2}' | xargs -r sudo kill -9
ros2 daemon stop
ros2 daemon start
rm -rf ~/.gazebo
```

### Common Issues and Solutions

#### CUDA Integration Issues
- Verify CUDA paths are correctly set in `.bashrc`
- Check for conflicting CUDA versions
- Ensure NVIDIA driver compatibility

#### ZED Camera Troubleshooting
- Check USB 3.0 connection
- Verify camera firmware version
- Monitor GPU memory usage
- Check camera serial number recognition

#### Navigation Stack Issues
- Ensure correct TurtleBot3 model is exported
- Verify simulation time synchronization
- Check for conflicting transform frames
- Monitor CPU usage during SLAM operations

#### Performance Optimization
- Consider using different DDS implementations for different scenarios
- Adjust QoS settings for better performance
- Monitor network bandwidth usage
- Use appropriate compression settings for image topics
