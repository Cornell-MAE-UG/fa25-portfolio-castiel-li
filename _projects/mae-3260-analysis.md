---
layout: project
title: MAE 3260 Analysis
description: Systems Analysis
technologies: [MATLAB]
image: /assets/images/mae-3260-analysis/simulink-cover.png
---

For our project we will model and stabilize an inverted pendulum, simulated as a rigid stick on a motor driven pivot generating an open-loop unstable system as gravity pushes the mass back down, away from vertical. We chose this system because linearizing it gives a simple two state model with an unstable RHP pole requiring feedback. We will derive the nonlinear and linearized models (ODEs, TFs, State Space) with parameters as assumed values of a representative stick and study how mass, length, and damping change the open-loop behavior. We will then design a PD controller to make the pendulum follow a target angle and show that it still leaves a small steady-state error. Next, we will add integral action to remove that error and to handle a constant disturbance torque. Finally, we will check the designs in Simulink on the nonlinear model.
<div style="clear: both;"></div>

For my portion of the project, I will derive state space equations and create a block diagram for the system, develop the block diagram in MATLAB/Simulink to simulate how the outputs respond to different inputs, and add the integral term to the block diagram and run the constant-disturbance test.
<div style="clear: both;"></div>

![Derivation of the State Space Equations]({{ "/assets/images/mae-3260-analysis/state-space.png" | relative_url }}){:. style="width: 600px"}

![Block Diagram]({{ "/assets/images/mae-3260-analysis/block-diagram.png" | relative_url }}){:. style="width: 600px"}

![Integral Term]({{ "/assets/images/mae-3260-analysis/integral1.png" | relative_url }}){:. style="width: 600px"}
![Integral Term]({{ "/assets/images/mae-3260-analysis/integral2.png" | relative_url }}){:. style="width: 600px"}
![Integral Term]({{ "/assets/images/mae-3260-analysis/simulink.png" | relative_url }}){:. style="width: 600px"}

![Constant Disturbance Test]({{ "/assets/images/mae-3260-analysis/test.png" | relative_url }}){:. style="width: 600px"}