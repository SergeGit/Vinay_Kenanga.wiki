# The development of an Autonomous Underwater Vessel (AUV) for Powering and Manoeuvring Tests
This repository is a collection of code and documentation, tasked with converting a 1:60 scale model of a tanker into an autonomous self-propulsion vessel which could self-monitor its performance (seakeeping, manoeuvring and powering). The project is a part of the Master's Degree in Ship Science from the University of Southampton (2013).

A key part of the project was setting up ROS on a linux processor and several complimenting Arduinos to monitor sensors and control hardware. The code for ROS (./ASV) and the Arduinos (./Arduinos) can be found in this repository.

Another part of this project was developing a means to measure the sea state that the vessel was operating in, using a number of wavebuoys. The wavebuoys were kitted out with Lithium batteries, long-range radio communications, SD cards, 9DOF sensors, GPS and bluetooth; and relayed live information back to a shore computer which performed complex analysis via a GUI application (WABDAP). The code for the wavebuoy Arduinos and WABDAP can also be found in this repository (./WaveBuoy).

There were many non-coding tasks in the project, including development of the power train and steering mechanism and accurate model-scaling of the real-life vessel, which can also be read about in the main report.


Welcome to the Vinay_Kenanga wiki!
