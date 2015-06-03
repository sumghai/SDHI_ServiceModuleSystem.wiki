**Note: This page is temporary and will be removed once V3.0 has been officially released.**

In order to fully certify that the recent updates to SDHI Service Module System are ready to be packaged into an official release, rigorous testing of the parts pack as well as their interaction with dependencies / supported add-ons is required.

The follow sections describe the recommended test procedure for volunteer testers to assist in this process.

### 1.0 Setting up the test environment

 - Prepare a separate, clean copy of the stock game
 - Create a brand new sandbox mode savegame
 - Install the latest versions of the following:
    - [SDHI SMS current dev build](https://github.com/sumghai/SDHI_ServiceModuleSystem/archive/master.zip)
    - [ModuleManager (2.6.5)](http://forum.kerbalspaceprogram.com/threads/55219-Module-Manager-2-2-0-%28July-18%29)
    - [AnimatedDecouplers (1.1.0)](https://github.com/Starwaster/AnimatedDecouplers/releases)
    - [RealChute (1.3.2.3)](http://forum.kerbalspaceprogram.com/threads/57988-0-24-x-RealChute-Parachute-Systems-Fixed-Seriously-v1-2-2-2-22-07-142)
    - [KSPX (0.2.9)](http://forum.kerbalspaceprogram.com/threads/107047-1-0-x-KSPX-Kerbal-Stock-Part-eXpansion-mod-reposted-v0-2-9-11-05-15) - we'll be using the LES from this parts pack as a matter of convenience

### 2.0 Assembly in the VAB

Follow the [SDHI CSM stack assembly instructions](https://github.com/sumghai/SDHI_ServiceModuleSystem/wiki/How-to-assemble-&-configure-a-complete-SDHI-CSM-stack), noting any errors or issues. Use the Clamp-O-Tron version of the parachute-equipped docking port, and the lifter rocket setup as shown in Step 18:

[[images/tutorial_step18.png]]

Make sure that you have _**both**_ RCS thrusters _**and**_ folding solar panels surface-attached to the lower propulsion trunk segment of the Service Module, as we'll be testing aerodynamic drag occlusion later.

### 3.0 Pad Abort Testing

1. Load the lifter rocket onto the launchpad
2. Press [Backspace] to trigger the Abort sequence
3. **Note down whether the LES pulls the pod away from the Service Module and the rest of the lifter rocket**
4. Wait for the pod/LES combo to reach apogee (i.e. when it gradually slows to a stop momentarily in mid-air)
5. Press [0] to jettison the LES and Boost Protect Cover
6. **Note down whether the LES and Boost Protect Cover are jettisoned, with the BPC separation motors firing**
7. As soon as the LES and Boost Protect Cover have cleared the pod, press [4] to deploy the parachutes
8. **Note down whether the main tri-canopy parachute is deployed**
9. **Note down whether main parachute gets cut after the pod lands safely**
10. Revert to launch

### 4.0 First Stage Abort Testing

1. Load the lifter rocket onto the launchpad
2. Press [T] to activate SAS
3. Lower the throttle to 0%
4. Activate the first stage engines and/or boosters
5. Increase the throttle to 70~80%
6. Maneuver the lifter rocket on a vertical ascent
7. Once the rocket reaches and passes an altitude of 3000m, press [Backspace] to trigger the Abort sequence
8. **Note down whether the LES pulls the pod away from the Service Module and the rest of the lifter rocket**
9. Wait for the pod/LES combo to reach apogee (i.e. when it gradually slows to a stop momentarily in mid-air)
10. Press [0] to jettison the LES and Boost Protect Cover
11. **Note down whether the LES and Boost Protect Cover are jettisoned, with the BPC separation motors firing**
12. As soon as the LES and Boost Protect Cover have cleared the pod, press [4] to deploy the parachutes
13. **Note down whether the drogue double-canopy parachute is deployed**
14. **Note down whether drogue parachute gets cut at around 2000m**
15. **Note down whether the main tri-canopy parachute is deployed at around 1990m**
16. **Note down whether main parachute gets cut after the pod lands safely**
17. Revert to launch

