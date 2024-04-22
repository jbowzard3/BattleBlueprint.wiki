# Welcome to the BattleBlueprint wiki!
**Team Members: John Bowzard, Bobby Pesch, Mason King, Samuka Jabateh, Aftan Bhai, Alexander Blackburn**

# Table of Contents
  * [Introduction](#introduction)
  * [Objective](#objective)
  * [Materials](#materials)
  * [Methods](#methods)
  * [Results](#results)
  * [Conclusion and Future Work](#conclusion-future-work)
  * [References](#references)
  * [Code Appendix](#code-appendix)

# Introduction

### Problem

Many SWAT and military operations face challenges in unknown or poorly informed environments, requiring extensive planning for success​. Additionally, delays in response time have led to loss of lives and mission failures. Cutting-edge systems like large unmanned robots and aerial drones exist but are costly and require additional logistical planning and training to fully maximize their benefits.

**We aim to develop a product that can effectively gather and relay useful position data to lower scale law enforcement agencies at an affordable price.**

### Proposed Solution

The "BattleBlueprint" is a navigation device for high-stakes law enforcement missions.​

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/Intro_1_25.png)

Its base structure is a tactical drone equipped with a 360 LIDAR sensor and live video feed, providing real-time 2D-floor plans of building interiors. By swiftly and non-intrusively gathering spatial data, it enhances situational awareness and operational effectiveness, enabling informed decision-making for tactical teams.

This product fills the need for an intuitive, low-cost alternative to highly advanced military technology that typically requires additional resources, training, and logistical setup. An example of the product's application could be an active shooter situation. If an active shooter were to be in a building, it would be critical for the police on the scene to respond quickly and strategically. This product would enable real-time mapping of the active shooter environment while supplying supplementary camera footage to identify the hostile target. Once this information is recorded, the response team could immediately plan out their mission and take out the active shooter.  


# Objective

The primary objective of the "BattleBlueprint" project is to develop a low-cost mapping device tailored for critical missions, particularly in scenarios where virtual scouting would prove beneficial. By combining Google Cartographer open-source software with a 360 LIDAR sensor on a tactical stealth drone, the system aims to provide real-time 2D models of building interiors, enhancing cognitive understanding and pattern recognition for law enforcement agencies. The system will include inputs and outputs consisting of the RPLidar, drone controller, live camera feed, and simulation views as outputs. 

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/2_75.png)

Implementation of this product will reduce stress and the need for in-person real-time adaptation. Its affordable build and low learning curve increase the market potential and end-user population size, encouraging widespread installation.​ The stakeholder diagram below highlights the possible end-users for the BattleBlueprint depending on the needs and resources available.

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/3_50.png)

Additional design specifications were defined to accurately produce a robust physical control interface with active monitoring software.

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/4_3_75.png)

Three primary constraints to be considered are:​

   1. Interoperability with existing police technical architecture.​
   2. Visualization must be accessible on both Windows and Mac.​
   3. The collected LIDAR and video data must be secure and follow privacy laws.

Finally, the BattleBlueprint must meet all requirements desired by the end-user.

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/5_1_75.png)

# Materials

The BattleBlueprint can be broken down into three primary subsystems: software, mechanical, and electrical. ​

**Software:** This system is responsible for consistently monitoring the LIDAR measurements to ensure valid data portrayed by the modeling software. An open-sourced software known as Google Cartographer will be assume this responsibility. As seen in the outlined software architecture diagram below, the Raspberry Pi microcontroller and RPLidar will communicate through the robot operating system (ROS Melodic) and configuration files to produce interpretable distance values that the cartographer packages can process.  

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/6_2_99.png)

Using visualization libraries such as RViz, the ROS can launch executables that process the raw LIDAR data according to the user defined configuration. Variables that noticeably change the accuracy and speed of 2D map creation include sampling rate, range, and publishing period.

**Electrical:** The system's electronics are critical to the control and operation of the drone and ensuring long-range data communications. The electronics on the drone will consist of a power PCB to regulate the supply voltages for the digital electronics and an embedded microcontroller (MCU), Raspberry Pi 3B, to interface with the LIDAR sensor.

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/7_1_99.jpg)

**Mechanical:** The main purpose of the mechanical subsystem is to allow the drone to fly. The mechanical subsystem primarily consists of the plastic frame, the motors, and the propellers. The frame’s main purpose is to physically connect all elements and transfer lift from the propellers to the rest of the drone. The drone uses four motors, which pull power from the batteries and power subsystem. By controlling the speed of each propeller individually, one can control the drone’s movement in the three linear and three rotational directions.

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/9_1_17.png)

# Methods

Using the aforementioned materials, each subsystem was built modularly and tested individually prior to full system integration.

### **Mechanical:** 
The main focus when testing this sub-system was maintaining balance during flight. The flight test progressed incrementally, adding components after each successful navigation to the overall mounted structure to easily diagnose the bottleneck.​ An intermediate trial with all but the LIDAR attached can be viewed below:

[![Intermediate Trial](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/10_1_99.png)](https://youtube.com/shorts/SQF-WRPYxxY?feature=share) 

### **Electrical:** 
The custom PCB will supply the Raspberry Pi power while onboard the drone. The Pi will then power the LIDAR and read its measurements. To simplify the system, the software installed on the Raspberry Pi will be displayed via SSH on a local machine for ease of monitoring. This parallels the highlighted use case since law enforcement would want to observe surroundings virtually.​

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/12_1_88.png)

### **Software:**
This portion of the project was by far the most rigorous and demanding. Google Cartographer, an open-source mapping software was chosen as the modeling platform to view the 2D floorplan. A prerequisite to its installation is the incorporation of the Robot Operating System (ROS Melodic). The interfacing between these two networks allows efficient communication between the Raspberry Pi and the RPLidar, accurately relaying the distance values to the map display.​ The general installation flow is highlighted at a high level below and in more detail in the code appendix.

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/13_3_15.png)

One of the primary libraries for data visualization is RViz, which when paired with implementation-specific configuration files produced fluid, real-time depictions of the BattleBlueprint's surroundings. By utilizing SSH capabilities, there is no need for data transmission from the drone-mounted Raspberry Pi as the cartographer software can be accessed locally on a laptop terminal. ​

The on-drone system (Raspberry Pi and RPLidar) requires explicitly defining the master and slave device so that the measurement data is processed correctly. Without this instantiation, the ROS on the Pi would not know the larger scope relationship and an error would be thrown upon RViz launch.​

# Results
After concluding the build phase, each sub-system was tested individually before full product integration. On the software end, the Raspberry Pi 3B and the local machine (laptop) communicate with each other by assigning the Pi as the master of the system. When connected with the LIDAR, the Pi receives data from the BattleBlueprint's surroundings. However, this data comes in the form of raw distance measurements and thus must be converted by the cartographer software at runtime to laser scans. These scans are then plotted in a manner that accurately depicts the current environment. Below is a link to a sample trial conducted in a team member's frat house.

[![Sample Laser Scan](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/14_1_99.png)](https://youtu.be/KVDUdjTgoBk)

The final prototype of the BattleBlueprint is seen below, the blue piece being the mount that centralizes the drone's center of gravity.​

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/24_1_99.jpg)

After full integration testing:

  * The custom PCB connected to the battery and effectively regulated 22V to 5V for the Raspberry Pi.
  * Maximum capacity was achieved, and in-air control was maintained.

When technically compared to the initial design specifications, most categories were satisfied except for the sound output. A value of less than 60 decibels was an ambitious goal, especially with the use of a commercial racing drone. In the long term, with larger funding, a stealthier model with built-in noise suppression could be a viable avenue to pursue.​

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/16_1_16.png)

In efforts to provide substantial supporting evidence towards the outlined use cases in the objective, a summarized view including the following is combined into a tri-view interface:
  1. A third person perspective of the drone​
  2. Live first-person video footage​
  3. Real-time 2D laser scan floor plan​

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/17_99.png)

The full project walkthrough and demo video can be found at: [BattleBlueprint Demo](https://youtu.be/7OjaVzg-PlE?si=PS0C8QM36QA08Xyo)

# Conclusion and Future Work

The LIDAR can obtain real-time information of its surroundings and use that data as laser scans. Moreover, it can detect people and objects and display such as red dots capable of movement. The mapping can interact with unknown terrain and is easy to use which gives weight to its accessibility.

Regarding the design specs, the drone project met most constraints except for low sound output. Originally, it was supposed to be less than 60 decibels, but the output ended up at around 75 decibels.

Regarding the software, there was an inability to convert the 2D rendering into a 3D depiction. Due to time constraints and inexperience with the robotic operating system, implementing a 3D visual from a bi-directional LIDAR was unattainable. Moving forward, either a dedicated tri-dimensional software or a combination of an IMU with more complicated SLAM libraries must be used. Additionally, the map itself seems to reset when the surroundings change rather than keeping track of everything in the area. The map is based on what the LIDAR "sees" in 360 degrees and up to 12 meters. When the field of view surpasses that 12 meters, the laptop displays the new surroundings while forgetting the previous. An example of a possible 3D visual is seen below:

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/22_50.jpg)

Additionally, creating a modular LIDAR system that could be attached to other devices, not just a drone is within reach. The designed mounting frame that holds all hardware components for the BattleBlueprint is flexible and can be scaled to fit the needs of the system.

![](https://www.simpleimageresizer.com/_uploads/photos/1653ec84/23_50.png)

# References

Since the primary functionality of the BattleBlueprint relied heavily on existing open-source software, many of the Google Cartographer documentation pages were frequently utilized: https://google-cartographer-ros.readthedocs.io/en/latest/index.html

Similar projects were also referenced to gauge how complex the BattleBlueprint could be given the three-month time constraint:
https://medium.com/robotics-weekends/2d-mapping-using-google-cartographer-and-rplidar-with-raspberry-pi-a94ce11e44c5

# Code Appendix

This section is a detailed step by step walkthrough of the software code and progression. The first step is to obtain a Raspberry Pi 3 or 4 and flash a microSD card with an Ubuntu 18.04 image. Set up the wifi via mobile hotspot or secure LAN network. All of the following installation steps must be done on both the Pi and local machine (VM Ubuntu 18.04).

**ROS Melodic:**
This version of the Robot Operating System is the only one compatible with Ubuntu 18.04. Other iterations must be used for different Ubuntu versions.

    // Setup sources.list
    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

    // Setup Keys
    sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

    // Update packages
    sudo apt update

    // Install full version
    sudo apt install ros-melodic-desktop-full

    // Initialize rosdep
    sudo rosdep init
    rosdep update

    // Setup & source environment
    echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
    source ~/.bashrc

    // Ensure all dependencies are installed
    sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential

**Google Cartographer:**

    // Install dependencies
    sudo apt-get update
    sudo apt-get install -y \
      cmake \
      g++ \
      git \
      google-mock \
      libboost-all-dev \
      libcairo2-dev \
      libeigen3-dev \
      libgflags-dev \
      libgoogle-glog-dev \
      liblua5.2-dev \
      libprotobuf-dev \
      libsuitesparse-dev \
      ninja-build \
      protobuf-compiler \
      python-sphinx

    // Make the directory and clone project
    mkdir -p ~/catkin_ws/src
    cd ~/catkin_ws/src
    git clone https://github.com/cartographer-project/cartographer.git

    // Install ROS Melodic dependencies
    sudo rosdep init
    rosdep update
    rosdep install --from-paths . --ignore-src --rosdistro=${melodic} -y

    // Build the cartographer
    cd ~/catkin_ws
    catkin_make_isolated --install --use-ninja

There is limited RAM on the Raspberry Pi so for the previous build step it may be necessary to specify -j1 to the end of the command to stop parallelization of tasking.

    // Build the cartographer
    cd ~/catkin_ws
    catkin_make_isolated --install --use-ninja -j1

    // Source setup file
    source ~/catkin_ws/install_isolated/setup.bash

**RPLidar Packages**

We need to add the RPLidar specific packages so that the Cartographer knows the default configurations and nodes to analyze.

    // Clone RPLidar repo
    cd ~/catkin_ws/src
    git clone https://github.com/robopeak/rplidar_ros.git

    // Build new package (just new, not rebuilding)
    cd ~/catkin_ws
    catkin_make_isolated --pkg rplidar_ros

For a weird reason, the cartographer looks to the "devel" folder when running rplidar launch files. However, the previous steps make only a devel_isolated folder. Therefore, we need to run:

    catkin_make

This will throw an error during build but will still make the folder and prevent errors later on.

The last step before running the modeling software is to define the Pi as the master of the system and the laptop the slave. To do so the bashrc file on both must be edited:

**Pi:**

    // access the bashrc file
    vim ~/.bashrc

    // Add the following at the bottom 
    source /opt/ros/melodic/setup.bash
    export ROS_MASTER_URI=http://<PI_IP>:11311/
    export ROS_IP=<PI_IP>
    export ROS_HOSTNAME=<PI_IP>

    // To save and exit click esc -> :wq

**VM:**

    // access the bashrc file
    vim ~/.bashrc

    // Add the following at the bottom 
    source /opt/ros/melodic/setup.bash
    export ROS_MASTER_URI=http://<PI_IP>:11311/
    export ROS_IP=<VM_IP>
    export ROS_HOSTNAME=<VM_IP>

    // To save and exit click esc -> :wq

Remember to do all of the above on both the laptop VM and Raspberry Pi. The following steps are for running the Google cartographer and displaying the 2D map. Ensure the Pi is powered on with enough current and voltage and is powering the LIDAR.

First, SSH from the VM into the Raspberry Pi (likely need both to be on the same network). A total of five terminals will be needed:

**Terminal 1 (SSHed into PI)**

    // run roscore
    roscore

**Terminal 2 (SSHed into PI)**

    // define port to monitor data
    sudo chmod 666 /dev/ttyUSB0

    // run launch file (may have to do multiple times if power is not great enough)
    roslaunch rplidar_ros rplidar.launch 

**Terminal 3 (SSHed into PI)**

    // set the laser
    rosrun tf static_transform_publisher 0 0 0 0 0 0 1 map laser 10

**Terminal 4 (Just VM terminal)**

    // set frame
    rosrun tf static_transform_publisher 0 0 0 0 0 0 1 map my_frame 10

**Terminal 5 (Just VM terminal)**

    // source setup
    source devel_isolated/setup.bash

    // run rviz
    rviz


The RViz GUI should pop up. Next click "Add" in the bottom left and scroll to select "LaserScan." In the left pane expand the new LaserScan and under topic enter "/scan"; this links the real-time distance data to the software. Then you will see red 2D mapping data displayed. The line weighting can be changed to be thicker as well.