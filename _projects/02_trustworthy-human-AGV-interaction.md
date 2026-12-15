---
title: "Trustworthy Human-AGV Interaction"
excerpt: "In this project, we try to generate trustworthy behaviors for Automated Guided Vehicles (AGVs) while interacting with human workers in shared workspaces in manufacturing plants.<br/><img src='/images/fam-paper-cover-image.png'> <br/>As a first step, we modeled worker motion as a Finite Automaton Model (FAM) with 6 intuitive states and transition functions that could be set up easily once we get the plan of the manufacturing plant. As a second step, we have added predictive modeling to the basic FAM model..."
collection: projects
---

# Trustworthy Human-AGV Interaction

In this project, we try to generate trustworthy behaviors for Automated Guided Vehicles (AGVs) while interacting with human workers in shared workspaces in manufacturing plants. As a first step, we modeled worker motion as a Finite Automaton Model (FAM) with 6 intuitive states and transition functions that could be set up easily once we get the plan of the manufacturing plant. The image below shows an illustration of how these states work as a worker moves around in the manufacturing plant.

<img src='/images/fam-paper-cover-image.png'>

We developed a Virtual Reality version of a real-life manufacturing plant used by Boeing using Unreal Engine. The images below show some screenshots of the VR environment. 

<img src='/images/VR-testbed-screenshots.png'>

The participants in our study are able to freely walk around in the environment using the Meta Quest Pro headset and the KAT Walk C2 Omnidirectional treadmill. They are also able to interact with objects in the environment using the hand-held controllers. These equipment are shown in images below.

<img src='/images/VR-equipment.png'>

This project has led to 1 journal article and 2 peer-reviewed conference proceedings.

Building on the Finite Automaton Model (FAM) and the VR shop-floor dataset, we developed **FlowPed**, a real-time pedestrian trajectory prediction framework tailored to manufacturing plants. FlowPed fuses training-time plant priors (including FAM motion states and shop-floor geometry), learns discrete latent actions via a VQ-VAE, and forecasts future trajectories using an Elucidated Diffusion Model (EDM) implemented as a Diffusion Transformer (DiT) with few-step Karras sampling—achieving real-time inference on AGV-class hardware so AGVs can proactively adapt their speed, paths, and eHMI signals around workers.


### Selected Publications

- [FlowPed: Proprioceptive State Fusion and Efficient Diffusion for Pedestrian Trajectory Prediction in Manufacturing Plants](https://doi.org/10.1109/LRA.2026.3701124), *IEEE Robotics and Automation Letters*, vol. 11, no. 7, pp. 8888–8895, 2026
- [Interactions Between Workers and Automated Guided Vehicles: Impact of eHMI Design](https://journals.sagepub.com/doi/abs/10.1177/10711813251372529), *Proceedings of the Human Factors and Ergonomics Society Annual Meeting, 69(1), 1166-1172*, 2025
- [Identifying Worker Motion Through a Manufacturing Plant: A Finite Automaton Model](https://ieeexplore.ieee.org/abstract/document/10731360), *IEEE International Conference on Human-Robot Interactive Communication (RO-MAN)*, 2024