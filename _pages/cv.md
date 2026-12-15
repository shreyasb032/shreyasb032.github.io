---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D in Industrial and Operations Engineering, University of Michigan, 2025
* M.S. in Robotics, University of Michigan, 2021
* B.S. in Mechanical Engineering, Indian Institute of Technology, Bombay, 2019

Work experience
======
* Jan 2026 – Present: Machine Learning Engineer (Motion Prediction)
  * Motional (Remote — Newark, DE)
  * Focus on predicting the motion of surrounding road actors (vehicles, cyclists, pedestrians) alongside autonomous vehicles.
  * Integrated traffic cones, construction zone signs, and generic road obstacles into the motion prediction model.
  * Designed a scalable metric to mine agent–obstacle interactions from fleet logs, expanding the obstacle-interaction dataset by 10x and improving displacement error by up to 6% and cross-track error by up to 15% around obstacles.
* Summer 2024: Research Intern
  * Honda Research Institute
  * Duties included: Inverting the Social Navigation Problem - generating trajectories for mobile robots that optimally nudge human trajectories in desired directions
  * Supervisor: [Kumar Akash](https://www.linkedin.com/in/kumar-akash/)

<!-- * Fall 2015: Research Assistant
  * Github University
  * Duties included: Merging pull requests
  * Supervisor: Professor Hub

* Summer 2015: Research Assistant
  * Github University
  * Duties included: Tagging issues
  * Supervisor: Professor Git -->
  
Skills
======
* Machine Learning & Data Mining
  * Trajectory / Motion Prediction
  * Scalable Fleet-Log Data Mining & Metric Design
  * Experimentation & Offline Evaluation
* Python
  * NumPy
  * Pandas
  * PyTorch
  * Matplotlib
  * Seaborn
* Unreal Engine
  * C++
  * Blueprints
  * Neural Network Engine
* Research
  * Literature review
  * Research writing
  * Data analysis
  * Human-subject testing

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
<!-- Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Service and leadership
======
* Currently signed in to 43 different slack teams -->
