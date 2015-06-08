**Note: This page is temporary and will be removed once V3.0 has been officially released.**

In order to fully certify that the recent updates to SDHI Service Module System are ready to be packaged into an official release, rigorous testing of the parts pack as well as their interaction with dependencies / supported add-ons is required.

The follow sections describe the recommended test procedure for volunteer testers to assist in this process.

### 1.0 Setting up the test environment

 - Prepare a separate, clean copy of the stock game
 - Create a brand new sandbox mode savegame
 - Install the latest versions of the following:
    - [SDHI SMS current dev build](https://github.com/sumghai/SDHI_ServiceModuleSystem/archive/master.zip)
    - [ModuleManager (2.6.5)](http://forum.kerbalspaceprogram.com/threads/55219-Module-Manager-2-2-0-%28July-18%29)
    - [AnimatedDecouplers (1.1.2)](https://github.com/Starwaster/AnimatedDecouplers/releases)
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
2. Lower the throttle to 0%
3. Activate the first stage engines and/or boosters
4. Increase the throttle to 70~80%
5. Maneuver the lifter rocket on a vertical ascent
6. Once the rocket reaches and passes an altitude of 3000m, press [Backspace] to trigger the Abort sequence
7. **Note down whether the LES pulls the pod away from the Service Module and the rest of the lifter rocket**
8. Wait for the pod/LES combo to reach apogee (i.e. when it gradually slows to a stop momentarily in mid-air)
9. Press [0] to jettison the LES and Boost Protect Cover
10. **Note down whether the LES and Boost Protect Cover are jettisoned, with the BPC separation motors firing**
11. As soon as the LES and Boost Protect Cover have cleared the pod, press [4] to deploy the parachutes
12. **Note down whether the drogue double-canopy parachute is deployed**
13. **Note down whether drogue parachute gets cut at around 2000m**
14. **Note down whether the main tri-canopy parachute is deployed at around 1990m**
15. **Note down whether main parachute gets cut after the pod lands safely**
16. Revert to launch

### 5.0 Low Kerbin Orbit (LKO) Flight Testing (stock aerodynamics)

_Note: MechJeb is useful for automating ascents during testing_

1. Load the lifter rocket onto the launchpad
2. **Note down whether the RCS thrusters and solar panels under the SM fairings have cD and drag vector values equal to zero**
3. **Note down whether the docking port under the Boost Protect Cover has cD and drag vector values equal to zero**
4. Launch the rocket
5. Perform a gentle (3~5°) gravity turn during ascent
6. **Note down whether the LES and Boost Protective Cover is jettisoned properly during normal staging**
7. **Note down whether the exposed docking port have non-zero have cD and drag vector values in atmosphere (or zero in vacuum)**
8. Circularize to an equatorial orbit of 120km
9. Use staging or press [2] to jettison SM fairings
10. **Note down whether the RCS thrusters and solar panels have non-zero have cD and drag vector values in atmosphere (or zero in vacuum)**
11. Decouple CSM stack from lifter rocket upper stage
12. Make one orbit around Kerbin
13. Lower the vessel's periapsis to 15km
14. Press [3] to jettison the Service Module
15. **Note down whether the Service Module separates cleanly from the Command Pod**
16. **Note down whether the Service Module umbilical moves out of the way**
17. Allow the Command Pod to reenter Kerbin's atmosphere
18. **Note down how much of the stock Ablator resource is consumed during reentry**
19. Wait for the Command Pod to drop to an altitude of 10000km
20. Press [4] to deploy the parachutes
21. **Note down whether the drogue double-canopy parachute is deployed**
22. **Note down whether drogue parachute gets cut at around 2000m**
23. **Note down whether the main tri-canopy parachute is deployed at around 1990m**
24. **Note down whether main parachute gets cut after the pod lands safely**

### 6.0 Dependency Fallback Checking for RealChute

RealChute is considered a hard dependency, as the plugins allows for a realistic drogue-main parachute deployment scheme. 

In the event that RealChutes is not available, however, the SDHI_SMS_MMPatch_StockParachuteFallback.cfg patch provides fallback functionality using stock parachutes.

1. (Temporarily) uninstall RealChute
2. Repeat **3.0 Pad Abort Testing**
3. Reinstall RealChute

### 7.0 Supported Add-on Checking

SDHI SMS provides support for (but does not strictly require) other add-ons, which adds extra functionality to the SDHI CSM stack.

#### 7.1 Deadly Reentry

1. Install Deadly Reentry
2. Repeat **5.0 Low Kerbin Orbit (LKO) Flight Testing**, and in particular:
    - **Note down the consumption of AblativeShielding during reentry**
    - **Note down whether the detached Service Module burns up during reentry**

#### 7.2 Ferram Aerospace Research

1. Install Ferram Aerospace Research
2. Repeat **5.0 Low Kerbin Orbit (LKO) Flight Testing**, and in particular:
    - **Note down whether the RCS thrusters and solar panels under the SM fairings are experiencing zero drag**
    - **Note down whether the docking port under the Boost Protect Cover is experiencing zero drag**
    - **Note down whether the LES and Boost Protective Cover is jettisoned properly during normal staging**
    - **Note down whether the exposed docking port is experiencing drag in atmosphere (or zero drag in vacuum)**
    - **Note down whether the RCS thrusters and solar panels are experiencing drag in atmosphere (or zero drag in vacuum)**

#### 7.3 HotRockets!

1. Install HotRockets!
2. Repeat **5.0 Low Kerbin Orbit (LKO) Flight Testing**, and in particular:
    - **Note whether the SDHI fairingless LV-909 display enhanced engine effects**

#### 7.4 Klockheed Martian Special Parts

1. Install Klockheed Martian Special Parts (just the plugin will suffice)
2. Install Hyperedit
3. Build a vessel consisting of:
    - A Mk1-2 Pod
    - A SDHI 2.5m Heatshield
    - A SDHI Parachute-equipped docking port
4. Load the vessel into the flight scene
5. Use Hyperedit to spawn the vessel over a body of water at an altitude of >3000m
6. Press the Land button again to ensure that the vessel is accelerating as it falls
7. Deploy the parachute
8. **Note down whether the inflatable collar deploys upon splashdown**

#### 7.5 TAC Life Support

1. Install TAC Life Support
2. Ensure that the period of a Kerbal day is set to six hours
3. Build a vessel consisting of:
    - A Mk1-2 Pod
    - A SDHI 2.5m Heatshield
    - A SDHI Service Module
4. In the VAB, open up the TAC Life Support info window
5. **Note down whether the vessel provides, for a crew of three**:
    - eight Kerbal days of Food
    - eight Kerbal days of Water
    - eight Kerbal days of Oxygen
    - eight Kerbal days of CarbonDioxide storage
    - eight Kerbal days of Waste storage
    - eight Kerbal days of WasteWater storage

#### 7.6 Ship Manifest / Connected Living Spaces

1. Install Ship Manifest
2. Install Connected Living Spaces
3. Build a vessel consisting of:
    - A Mk1-2 Pod, upside-down
    - A Clamp-O-Tron docking port, also upside-down
    - A SDHI Parachute-equipped docking port
    - A Mk1-2 Pod
    - RCS thrusters attached to the upper pod
    - _The two docking ports should (natually) be docked facing each other_
4. Fill the upper pod with Kerbals and empty the lower pod
5. Load the vessel into the flight scene
6. Open up the Debug window [Alt+F12]
7. Press the "Hack Gravity" button
8. Undock/detach/decouple the vessel
9. Switch focus to the upper pod with the RCS thrusters
10. Enable RCS
11. Re-dock the upper pod with the lower pod
12. **Note down whether Kerbals can be transferred between pods (you may have to open the hatch on the docking ports via the right-click GUI context menu)**

### 8.0 Final Reporting
Post your results as a response in [the official release thread](http://forum.kerbalspaceprogram.com/threads/52362-1-0-x-Experimental-Sum-Dum-Heavy-Industries-Service-Module-System-%28Dev-build-on-GitHub%29)*, and make sure it is formatted clearly (subheadings with concise bullet points of results is ideal).

*Technically speaking, the dev thread is more suited for this purpose, but since most of the recent V3.0 discussion is already taking place in the release thread, we might as well keep things consolidated there this time.
