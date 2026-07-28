# LiDAR SLAM System Integration Project

## Selected System
<!-- Which of the 3 options are you using? -->
- **System name:** KISS-SLAM
- **Repository link:** https://github.com/abwerby/kiss-slam-ros2 
- **Why I picked this one:** I wanted to to learn how research code is structured outside a simple ROS launch workflow.

## System Summary
<!-- In your own words: what does this system do? Does it use LiDAR only, or LiDAR + IMU? -->
- It is only LiDAR SLAM no IMU data
- You get a local map built while running it
- It will optimize your pose graph

## Input Data
- **Bag file used:** `~/lidar_bags/lidar_bag/lidar_bag`
- **LiDAR topic:** `/livox/lidar`
- **LiDAR frame ID:** 
- **Did you need to rename/remap any topics?** 

## Installation
<!-- List what you installed, in order -->
- [ ] Cloned repo
- [ ] Installed dependencies (list them):
- [ ] Anything that didn't install cleanly? What did you do?

## Build Instructions
<!-- Paste the exact commands you ran, in order -->
```bash
# Terminal 1:


```

## Running on the Provided Bag
<!-- Paste the exact commands for each terminal -->
```bash
# Terminal 1:


# Terminal 2:


# Terminal 3:

```

## Topic and Frame Configuration
| Topic used by bag | Topic expected by system | Did you remap it? |
|---|---|---|
|  |  |  |

**Frame notes (any tilting/rotation/disconnected issues?):**


## Parameter or Config Changes
<!-- Which settings files did you touch, and why? -->
| File | Setting changed | Old value | New value | Why |
|---|---|---|---|---|
|  |  |  |  |  |

## Results
<!-- Add screenshots here, e.g. ![Trajectory](images/trajectory.png) -->


## Evaluation
Answer these in a few sentences each:
- **Did it run successfully?** 
- **What did it output?** (map, path, odometry, etc.) 
- **Did the path/trajectory look reasonable?** 
- **Did the map look consistent, or was there drift/jumps?** 
- **Did any part of the bag cause a failure?** 
- **Did changing settings make it better or worse?** 

## Problems and Troubleshooting
<!-- What broke, what you tried, what fixed it (or didn't) -->
| Problem | What I tried | Result |
|---|---|---|
|  |  |  |

## What I Learned


## Demo
<!-- Link to a recording, or notes on what you'll show live -->
- **Demo link/notes:**
