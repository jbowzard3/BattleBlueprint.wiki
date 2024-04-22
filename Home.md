# Welcome to the BattleBlueprint wiki!
**Team Members: John Bowzard, Bobby Pesch, Mason King, Samuka Jabateh, Aftan Bhai, Alexander Blackburn**

# Table of Contents
  * [Introduction](#introduction)
  * [Objective](#objective)
  * [Materials](#materials)
  * [Methods](#methods)
  * [Results](#results)
  * [Conclusion](#conclusion)
  * [Future Work](#future-work)
  * [References](#references)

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

Software:  This portion of the project was by far the most rigorous and demanding. Google Cartographer, an open-source mapping software was chosen as the modeling platform to view the 2D floorplan. A prerequisite to its installation is the incorporation of the Robot Operating System (ROS Melodic). The interfacing between these two networks allows efficient communication between the Raspberry Pi and the RPLidar, accurately relaying the distance values to the map display.​

One of the primary libraries for data visualization is RViz, which when paired with implementation-specific configuration files produced fluid, real-time depictions of the BattleBlueprint's surroundings. By utilizing SSH capabilities, there is no need for data transmission from the drone-mounted Raspberry Pi as the cartographer software can be accessed locally on a laptop terminal. ​

The on-drone system (Raspberry Pi and RPLidar) requires explicitly defining the master and slave device so that the measurement data is processed correctly. Without this instantiation, the ROS on the Pi would not know the larger scope relationship and an error would be thrown upon RViz launch.​

# Results
After concluding the build phase, each sub-system was tested individually before full product integration. On the software end, the Raspberry Pi 3B and the local machine (laptop) communicate with each other by assigning the Pi as the master of the system. When connected with the LIDAR, the Pi receives data from the BattleBlueprint's surroundings. However, this data comes in the form of raw distance measurements and thus must be converted by the cartographer software at runtime to laser scans. These scans are then plotted in a manner that accurately depicts the current environment. Below are two screenshots of a trial run within a dorm room:​




<img width="539" alt="image" src="https://github.com/jbowzard3/BattleBlueprint/assets/161383457/39d9f559-8fc7-4a82-a74e-7579324bd64c">



Isolated electrical sub-system testing yielded promising results. The custom PCB successfully connected to the battery and accurately regulated the 22V to 5V for the Raspberry Pi. The 3D-printed mechanical housing for the on-drone components was also verified along with stationary balance tests. As mentioned in the methodology, flight testing was conducted gradually by slowly adding hardware to the drone's load. Eventually, the maximum capacity was reached, and in-air control was maintained for over five minutes.​

The final prototype of the BattleBlueprint is seen below, the blue piece being the mount that centralizes the drone's center of gravity.​


When technically compared to the initial design specifications, most categories were satisfied except for the sound output. A value of less than 60 decibels was an ambitious goal, especially with the use of a commercial racing drone. In the long term, with larger funding, a stealthier model with built-in noise suppression could be a viable avenue to pursue.​

In efforts to provide substantial supporting evidence towards the outlined use cases in the objective, below is a summary view of unknown terrain navigation and the end-user view:​

After concluding the build phase, each sub-system was tested individually before full product integration. On the software end, the Raspberry Pi 3B and the local machine (laptop) communicate with each other by assigning the Pi as the master of the system. When connected with the LIDAR, the Pi receives data from the BattleBlueprint's surroundings. However, this data comes in the form of raw distance measurements and thus must be converted by the cartographer software at runtime to laser scans. These scans are then plotted in a manner that accurately depicts the current environment. Below are two screenshots of a trial run within a dorm room:​

image
Isolated electrical sub-system testing yielded promising results. The custom PCB successfully connected to the battery and accurately regulated the 22V to 5V for the Raspberry Pi. The 3D-printed mechanical housing for the on-drone components was also verified along with stationary balance tests. As mentioned in the methodology, flight testing was conducted gradually by slowly adding hardware to the drone's load. Eventually, the maximum capacity was reached, and in-air control was maintained for over five minutes.​

The final prototype of the BattleBlueprint is seen below, the blue piece being the mount that centralizes the drone's center of gravity.​

When technically compared to the initial design specifications, most categories were satisfied except for the sound output. A value of less than 60 decibels was an ambitious goal, especially with the use of a commercial racing drone. In the long term, with larger funding, a stealthier model with built-in noise suppression could be a viable avenue to pursue.​

In efforts to provide substantial supporting evidence towards the outlined use cases in the objective, below is a summary view of unknown terrain navigation and the end-user view:​

### Conclusion

The lidar can obtain real-time information of its surroundings and use that data as laser scans. Moreover, it can detect people and objects and display such as red dots capable of movement. The mapping can interact with unknown terrain and is easy to use which gives weight to its accessibility.

Regarding the design specs, the drone project met most constraints instead of the sound output. Originally, it was supposed to be less than 60 decibels, but the output ended up at around 75 decibels. Instead of buying a stealthier drone, a louder drone was bought to save costs.

Regarding the software, there was an inability to convert the 2D rendering into a 3D one. Due to time constraints and inexperience with the robotic operating system, there was no 3D mapping especially when given a 2D lidar. Moreover, the map itself seems to reset when the surroundings change rather than keeping track of everything in the area. The map is based on what the lidar sees in 360 degrees and up to 12 meters. When the lidar goes past that 12 meters, the laptop displays the new surroundings while forgetting the previous

### Future Work

As one of the original objectives was a 3D rendering of the surroundings, the next step will be converting the data that the lidar picks into a 3D rendering. Moreover, since the mapping, in this case, is mostly a live rendering of the surroundings, it will be better to get the cartographer to take those renderings and form a map that pieces them together.

# References

https://google-cartographer-ros.readthedocs.io/en/latest/index.html

 https://medium.com/robotics-weekends/2d-mapping-using-google-cartographer-and-rplidar-with-raspberry-pi-a94ce11e44c5
