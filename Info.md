# Intro
* Model type - hover capable torpedo style (_SouthHamptonUniversity_ [Delphin1](https://nora.nerc.ac.uk/id/eprint/168010/1/Design_and_Control_of_a_Flight-Style_AUV_with_Hovering_Capability.pdf), [Delphin2](https://nora.nerc.ac.uk/id/eprint/507416/1/Delphin2.pdf), [SotonAUV](https://www.researchgate.net/publication/39997311_SotonAUV_University_of_Southampton_Entry_into_the_2007_Student_Autonomous_Underwater_Challenge_-_Europe): [Videos](https://www.youtube.com/@lvsteenson/videos); [Thesis](https://eprints.soton.ac.uk/355697/1/thesis_leo_steenson.pdf))
* Model CPS drone - [Instructable](https://www.instructables.com/Overview-of-the-CPS-5-Underwater-Drone/)

# Study
* Thrust calculator (MATLAB) - [FileExchange](https://nl.mathworks.com/matlabcentral/fileexchange/154181-net-thrust-calculator-for-underwater-rov?s_tid=ta_fx_results)
* Buoyancy calculation
* Drag coefficient - [SotonAUV](https://www.researchgate.net/publication/39997311_SotonAUV_University_of_Southampton_Entry_into_the_2007_Student_Autonomous_Underwater_Challenge_-_Europe)
* AUV modelling 6 DoF - [MATLAB modelling](https://github.com/mathworks/AUV-modeling-and-sim), [Mathworks modelling](https://nl.mathworks.com/videos/modeling-and-simulation-of-an-autonomous-underwater-vehicle-1586937688878.html)
* Vehicle dynamics simulation - [AUV deepdive MATLAB](https://github.com/mathworks-robotics/modeling-and-simulation-of-an-AUV-in-Simulink?tab=readme-ov-file), [MATLB deepdive](https://nl.mathworks.com/videos/series/auv-deep-dive.html), [MATHWORKS AUV](https://nl.mathworks.com/solutions/aerospace-defense/auv.html)
* Vehicle performance - [Delphin2](https://nora.nerc.ac.uk/id/eprint/507416/1/Delphin2.pdf)
* [3D path following](https://github.com/chuanstudyup/AUV-Path-Following-Simulation)

## Stability
Underwater stability is determined by several factors, which can vary depending on the specific type of underwater vehicle and its intended application. Here are some key considerations in determining underwater stability:

1. **Hydrodynamics**: Understanding the hydrodynamic forces acting on the underwater vehicle is crucial for assessing its stability. Hydrodynamic forces include buoyancy, which tends to keep the vehicle afloat, and drag, which opposes its motion through the water. The shape, size, and weight distribution of the vehicle influence how these forces interact, affecting its stability.

2. **Center of Buoyancy and Center of Gravity**: The relationship between the center of buoyancy (the point where the buoyant force acts) and the center of gravity (the point where the gravitational force acts) is essential for determining stability. A stable underwater vehicle typically has its center of gravity located below its center of buoyancy, creating a restoring moment that helps it return to an upright position if disturbed.

3. **Trim and Heave**: Trim refers to the longitudinal balance of the underwater vehicle, while heave refers to its vertical motion. Achieving proper trim and heave stability involves ensuring that the vehicle maintains a level orientation and minimal vertical oscillation while submerged. Trim stability can be influenced by adjusting the distribution of weight along the vehicle's length, while heave stability may be affected by ballast systems or control surfaces.

4. **Control Systems**: Active control systems, such as fins, thrusters, or control surfaces, play a crucial role in maintaining stability by continuously adjusting the vehicle's orientation and motion. These systems can be manually operated by human operators or autonomously controlled based on feedback from sensors and onboard algorithms.

5. **Sensor Feedback**: Sensors such as accelerometers, gyroscopes, depth sensors, and sonar provide feedback on the vehicle's orientation, motion, and surrounding environment. This feedback is essential for real-time monitoring and adjustment of the vehicle's stability systems to maintain desired performance.

6. **Environmental Conditions**: Underwater stability can be influenced by environmental factors such as currents, waves, water density variations, and seabed topography. Understanding how these factors affect the vehicle's stability is crucial for ensuring safe and effective operation in different underwater environments.

Determining underwater stability typically involves a combination of theoretical analysis, computer simulations, and experimental testing. Engineers and researchers use mathematical models, computational fluid dynamics (CFD) simulations, and physical prototype testing to evaluate and refine the stability characteristics of underwater vehicles throughout the design and development process.

# Mechanical
## System overview - [Delphin2](https://nora.nerc.ac.uk/id/eprint/507416/1/Delphin2.pdf)
* Pressure vessel
* Thruster unit
* Tail unit
* Fairings (Hull)

![image](https://github.com/SergeGit/Vinay_Kenanga/assets/22202747/36bfd787-eda9-491f-bede-62adaf4fff15)



# Electronics
## System overview - [Delphin2](https://nora.nerc.ac.uk/id/eprint/507416/1/Delphin2.pdf)
* Energy source
* Computing power
* Motor control (Thrusters)
* Sensors
* External communication

# Autonomy and control
## Movement
* Stabilization
* Horizontal alignment
* Depth control - [Delphin2 depth control](https://eprints.soton.ac.uk/403014/1/depth-pitch_pid_revised_2.pdf)
* Vector control

## Navigation
* Dead reckoning
* Path planner (automatic updating)



# Papers
| Type | Theme | Name | Link |
|:-- |:--:|:-- |:-- | 
| paper | path planning | Sliding Mode Heading Control of an Over-Actuated, Hover-Capable Autonomous Underwater Vehicle with Experimental Verification | [link](https://core.ac.uk/download/pdf/110099446.pdf) | 
| paper| depth control | Depth Control of an Over-Actuated, Hover-Capable Autonomous Underwater Vehicle with Experimental Verification | [link](https://eprints.soton.ac.uk/403014/1/depth-pitch_pid_revised_2.pdf) | 
| paper | dynamics | Control of an AUV from Thruster Actuated Hover to Control Surface Actuated Flight | [link](https://eprints.soton.ac.uk/207877/1/RTO-MP-AVT-189_-_Steenson_2011.pdf) | 
| paper | overview | Delphin2: An over actuated autonomous underwater vehicle for manoeuvring research | [link](https://nora.nerc.ac.uk/id/eprint/507416/1/Delphin2.pdf) | 
| paper| overview | Design and Control of a Flight-Style AUV with Hovering Capability | [link](https://nora.nerc.ac.uk/id/eprint/168010/1/Design_and_Control_of_a_Flight-Style_AUV_with_Hovering_Capability.pdf) | 
| paper | dynamics | The Performance of Vertical Tunnel Thrusters on an Autonomous Underwater Vehicle Operating Near the Free Surface in Waves | [link](https://www.marinepropulsors.com/smp/files/downloads/smp11/Paper/FB2-4_Steenson.pdf) | 
|| ||| 


# Information sources

| Name| Source | Link |
|:-- |:--:|:-- | 
| Southampton Maritime Robotics| Github repo | [Github](https://github.com/Southampton-Maritime-Robotics)| 
| Autonomous Surface vessel | Bitbucket repo | [Bitbucket](https://bitbucket.org/jamesnhawkes/autonomous-ship-and-wavebuoys/src/master/), [Github](https://github.com/Southampton-Maritime-Robotics/Autonomous-Ship-and-Wavebuoys/blob/master/README.md) | 
