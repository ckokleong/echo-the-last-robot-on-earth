# ECHO — The Last Robot on Earth

A standalone, browser-based robotics learning adventure. All six campaign chapters are playable.

## Play

Open [`index.html`](index.html) in a modern desktop browser. No installation, server, build step, account, or network connection is required.

## Download

- **Single-file game:** [Download `index.html`](https://raw.githubusercontent.com/ckokleong/echo-the-last-robot-on-earth/main/index.html)
- **Whole project ZIP:** [Download ZIP](https://github.com/ckokleong/echo-the-last-robot-on-earth/archive/refs/heads/main.zip)

The in-game **Download Game** button also saves a self-contained HTML copy.

## Controls

| Key | Action |
| --- | --- |
| W / Up | Move forward |
| S / Down | Reverse |
| A / Left | Rotate left |
| D / Right | Rotate right |
| Space | Emergency stop |

Use the on-screen controls on touch devices. Reach the cyan destination; rotate and use the live proximity sensor to navigate around obstacles. Later chapters also use **Scan / Interact** and **Plan Route** actions shown in the mission panel.

## Campaign

1. **Awakening:** learn movement, proximity sensing, collision avoidance, and control.
2. **The Eyes:** scan a red emergency package, identify it with the simulated camera, pick it up, and deliver it.
3. **The Explorer:** visit scan landmarks to build an occupancy map and learn how mapping supports localisation.
4. **The Navigator:** calculate an A* grid route and start autonomous waypoint navigation to the medical centre.
5. **The Helper:** collect the requested antibiotic and deliver it to the patient station.
6. **Final Mission:** map the area, collect a power cell, avoid a moving service drone, and restore the station.

Chapters unlock in order when the previous mission is completed. You can replay any unlocked chapter from the chapter-selection screen.

## Learning goals

The campaign introduces robot actuators, movement, perception, object detection, occupancy-grid mapping, localisation, A* planning, autonomous control, manipulation, and feedback. The Neural Command Centre offers a beginner-friendly view of the perception–understanding–planning–action–feedback loop. Mission XP and chapter unlocks are saved in browser LocalStorage.

## Scope

This is a virtual educational simulation; the robotics algorithms are simplified for learning and are not intended to represent every real robot. No physical robot, ROS2 integration, backend, or external AI service is used.
