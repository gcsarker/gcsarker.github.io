---
title: "Monocular Vision Based UAV Navigation with Reinforcement Learning"
summary: "Trains a simulated drone to avoid obstacles using a single camera and estimated depth."
date: "2025-01-01"
show_date: false
reading_time: false
links:
  - type: code
    label: GitHub
    url: https://github.com/gcsarker/uav-navigation
  - type: video
    label: Demo
    url: https://youtu.be/AIPO_2PU6kA
tags:
  - Robotics
---

This project trains a drone to avoid obstacles in the AirSim simulator using reinforcement learning (PPO). Images from the front camera are converted into depth maps with Depth Anything. The drone uses the depth map and its heading angle to choose whether to move forward, turn left, or turn right.