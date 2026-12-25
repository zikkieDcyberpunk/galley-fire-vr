Galley Fire Discovery & Initial Response — Mobile VR Prototype

A ₱0, zero-install, mobile-accessible WebXR prototype built with A-Frame 1.8.0 for the qualitative research proposal:

Virtual Reality Simulation in Enhancing the Emergency Preparedness of Marine Transportation Students at AIMS During Mandatory Emergency Training: A Qualitative Study

Asian Institute of Maritime Studies (AIMS), Pasay City — Marine Transportation Department

1. Research Alignment & Purpose

This prototype provides a standardized, repeatable, low-cost training exposure aligned with STCW Code Section A-VI/1, Table A-VI/1-2 (Fire Prevention and Fire Fighting — FPFF). It was designed to directly address the study's Statement of the Problem (SOP) prior to conducting semi-structured interviews:

Understanding of Emergency Procedures (SOP 1.1): Walks trainees through the sequential initial actions for a small galley fire (alarm raising, IMO SMCP reporting, extinguisher selection, containment/retreat, and alarm-signal recognition).

Decision-Making Skills (SOP 1.2): Presents realistic life-safety branching choices (e.g., water boil-over hazard on burning cooking oil, reporting under stress, recognizing when a fire exceeds first-aid firefighting).

Confidence & Readiness (SOP 1.3): Allows trainees to repeat mistakes safely with immediate corrective feedback in a controlled virtual galley before physical drills.

Challenges & Recommendations (SOP 2 & 3): Exposes participants to mobile/Cardboard VR usability factors (navigation, text readability, gaze timing, audio clarity, and simulator comfort) to inform rich qualitative feedback.

Important Scope Note: This prototype is a supplementary cognitive and procedural tool. It does not replicate physical nozzle handling, SCBA donning, tactile/haptic resistance, room-scale 6DoF movement, or STCW-certified practical drills. Onboard a vessel, crew members must always follow the ship's Muster List and Fire Control Plan.

2. Five-Node STCW-Aligned Scenario Map

Scene

Phase

STCW / SOLAS Reference

Core Decision Tested

1

Discovery

STCW Table A-VI/1-2; SOLAS II-2/7.7

Shout "Fire!" and press the Manual Call Point (MCP) before attempting to fight the fire (avoiding silent response or throwing water on hot oil).

2

Bridge Report

IMO SMCP (Section B2/3.2)

Deliver a structured report: exact location (galley), fuel/material (cooking oil), and occupancy status (no one trapped).

3

Agent Selection

MSC.1/Circ.1275; ISO 3941 / NFPA 10

Select a Wet Chemical extinguisher (Class F / K) or fire blanket for burning cooking oils/fats (avoiding water boil-over, CO₂ oxygen depletion, or dry powder damage near outlets).

4

Escalation & Containment

STCW Table A-VI/1-2

Recognize when fire/smoke exceeds safe first-aid limits; stop, stay low, retreat, and close the door behind you (use EEBD if needed; never prop doors open).

5

Alarm Signal & Muster

SOLAS General Emergency Alarm

Correctly identify 7 short blasts + 1 long blast as the General Emergency Alarm (proceed to muster with lifejacket) and distinguish it from the Abandon Ship order (Master's verbal command only).

Note on Fire-Class Standards: Cooking oils and fats are Class F (ISO 3941) / Class K (NFPA 10). Class C denotes flammable gases under ISO 3941 and energized electrical equipment under NFPA 10.

3. Technical Stack (₱0 Cost)

VR / WebXR Engine: A-Frame 1.8.0 (open-source, runs in standard mobile browsers — no APK compilation or app-store install needed).

Audio: Zero-dependency Web Audio API synthesis for fire crackle, correct/incorrect chimes, and the 7 short + 1 long SOLAS General Emergency Alarm (with optional .mp3 override).

Hosting: GitHub Pages (free HTTPS/SSL required for mobile gyroscope and WebXR permissions).

Privacy & Ethics (RA 10173-Friendly): Participant codes (e.g., P1) and debrief logs are stored strictly in local browser memory (RAM) with zero cookies, zero analytics trackers, and zero external data uploads. At the end of Scene 5, researchers can tap Copy Summary to link the participant's choices to their interview transcript.

4. How to Deploy & Test on Mobile

Ensure this repository is Public and contains index.html at the root level (all lowercase).

Go to Settings → Pages → Build and deployment: select Branch main, folder / (root), and click Save.

Open the live https://<your-username>.github.io/<repo-name>/ link in Chrome (Android) or Safari (iPhone) — avoid in-app browsers (e.g., Messenger/Gmail), which can block audio and motion sensors.

Tap Start Scenario (Enable Audio & Enter):

Magic Window Mode (₱0, no headset): Drag or tilt the phone to inspect the galley (fryer on the left, exit/MCP on the right, intercom on the far left, extinguisher rack on the right wall) and tap choices directly.

Google Cardboard VR Mode: Tap the VR icon at the bottom-right, place the phone in a viewer, and hold the reticle over any button for 1.6 seconds to trigger selection.

5. Optional Upgrade: Swapping in Real AIMS 360° Photos

To replace the built-in procedural 3D galley with real 360° photographs of an AIMS pantry, safety lab, or corridor:

Create an assets/ folder next to index.html.

Add compressed equirectangular JPEGs (1–3 MB each) named:

scene1_galley_discovery.jpg

scene2_galley_intercom.jpg

scene3_galley_extinguishers.jpg

scene4_galley_escalation.jpg

scene5_corridor_muster.jpg

Open index.html and change USE_360_PHOTOS: false to true.

6. Research Team & Institution

Researchers: Ayubo, John Gabriel L. • Balane, Joses Najj E. • Marbasan, Yuan T. • Nacin, John Marbi D. • Penzon, Red P.

Research Adviser: Jose Rafael Y. Benito, MA

Institution: Asian Institute of Maritime Studies (AIMS), Pasay City, Philippines

Before collecting participant data, all five scenario nodes and feedback explanations must be reviewed and validated by a Master Mariner, Chief Officer, or accredited STCW FPFF instructor.
