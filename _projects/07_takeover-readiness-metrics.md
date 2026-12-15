---
title: "Estimating Readiness of Drivers to Takeover Control of a Vehicle in Conditionally Automated Driving"
excerpt: "I worked as a software developer for this project, helping the lead PhD student implement sensor fusion from a variety of sensors and computing some physiological metrics in real-time using the Robot operating system (ROS) in python. The iMotions software combines various sources of data (GSR sensor, eye-tracker, and heart-rate sensor) and communicates to a computer running the following ROS framework using UDP.<br/><img src='/images/takeover.png'> <br/> The computer can then compute the metrics and send it to another server running a machine learning model to predict the driver's readiness in real-time..."
collection: projects
---

# Estimating Driver Takeover Readiness in Conditionally Automated Driving

I worked as a software developer on this project, building real-time sensor fusion and physiological metric computation pipelines using Python and the Robot Operating System (ROS).

<img src='/images/takeover.png'>

The system integrates data streams from iMotions (Galvanic Skin Response sensor, Tobii eye-tracker, and heart-rate sensor) over UDP into a ROS node, computes eye-tracking and physiological metrics for both offline training and online inference, and streams features to a machine learning server to predict driver readiness to take over vehicle control in real time.

- [Download Technical Summary (PDF)](/files/takeover-readiness-metrics.pdf)
