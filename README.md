# Collision-Free Home Recovery for a 6-Axis Robot Arm

A 6-axis arm returns home collision-free from any pose.

## The problem

A robot arm does not always stop in a neat pose. A task gets interrupted, an operator steps in, an E-stop is pressed, or power drops. The arm is left somewhere in the cell, close to a table, a fixture, or a workpiece, and someone has to get it home without hitting anything.

Home recovery is a standard feature in robotic systems. The usual way to build it is to write a branch for each pose where the robot can stop, teach a path home for each one, and verify each path. That takes a lot of time, and it grows with every pose the cell has to cover. Taught paths are also fixed: when parts vary, or a path has to be generated on the fly for a situation that was not taught, the taught approach cannot adapt.

This project automates that recovery: instead of teaching a path per pose, it plans a collision-free path home on the fly, from wherever the arm stopped.

## What happens on recovery

The arm plans a collision-free path home and executes it.

If the planner cannot find a path, the recovery does not give up or move blindly. It tries again with a longer planning time and more planning attempts, or with a different planner, then tries again through a safe intermediate pose that clears the obstacles. If no path is found after that, it stays where it is and stops safely instead of moving.

## How it works

MoveIt2 plans the path in a planning scene that models the cell: the table, the fixture, and the workpiece as collision objects. The tool is modelled as an attached collision object on the flange, starting as a bounding-box envelope.

## Contact-aware recovery

*This is an extension, planned for Jan 2027, not part of the core recovery above.*

If the arm touches something unexpected during the move, it does not just stop. It backs off along the way it came, or away from the contact, to a safe pose. Then it marks the contact point as an obstacle and plans a different route home. The point is not that it stopped when touched. The point is that it still got home after touching something.

Detection watches the force signals while the arm moves slowly. A fixed force limit would false-trigger, because the force reading changes with motion even without contact. So detection looks for a sudden change in force, not a force level, and waits tens of milliseconds before calling it contact.

The recovery runs in this order: detect contact, retreat to a safe pose, then replan with the contact point added to the planning scene as a virtual obstacle.

## Obstacle perception

*This is also an extension, planned for Jan 2027.*

A webcam node feeds detected obstacles into the planning scene, so the planner knows about things that were not in the original cell model.

## Tested on

- Hardware: Doosan M0617
- Software: ROS 2 Jazzy, MoveIt2, Ubuntu 24.04 on WSL

The cell model is built from primitives first (boxes and cylinders). The tool model starts as a bounding-box envelope and moves to an exact mesh later.

## Results

Not yet measured. The plan is 10 to 20 start poses, a mix of random poses and poses close to collision, reporting success rate, planning time, and execution time. The numbers go here once the runs are done.

## Build and run

Follow the official procedure in the Doosan README
([doosan-robot2, jazzy branch](https://github.com/DoosanRobotics/doosan-robot2)).
The notes below are only what differs from that procedure, or what it does
not cover.

### Prerequisites

#### Install Ubuntu 24.04 on WSL

In PowerShell, install Ubuntu 24.04 on WSL:

```powershell
wsl --install -d Ubuntu-24.04
```

Check memory inside WSL:

```bash
free -h
```

If memory is capped at 4 GB, the build dies with a cc1plus OOM error.
Raise it in `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
memory=16GB
swap=8GB
```

Then restart WSL (in PowerShell):

```powershell
wsl --shutdown
```

#### Install ROS 2 Jazzy

Install ROS2 Jazzy distro by following the official guide:
[ROS 2 Jazzy Installation (Ubuntu)](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)

#### Install CycloneDDS

FastDDS is often reported to cause ROS2 discovery issue running on WSL,
CycloneDDS is recommended in WSL env.

```bash
sudo apt install ros-jazzy-rmw-cyclonedds-cpp
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

#### Install Doosan ROS2 package

Install Doosan ROS2 Jazzy branch by following the official guide, and stop
before build:
[doosan-robot2, jazzy branch](https://github.com/DoosanRobotics/doosan-robot2)

In WSL env, patching `run_drcf.sh` to add `--privileged` is required
([issue #177](https://github.com/DoosanRobotics/doosan-robot2/issues/177)):

```bash
sed -i 's/docker run -dit --rm/docker run -dit --privileged --rm/' ~/ros2_ws/src/doosan-robot2/dsr_common2/bin/run_drcf.sh
grep -n "docker run" ~/ros2_ws/src/doosan-robot2/dsr_common2/bin/run_drcf.sh
```

The build copies this script into `install/`, so patch before building.

#### Build the package

```bash
cd ~/ros2_ws && colcon build --cmake-args -DDRCF_VER=3
```

Use `-DDRCF_VER=3` for controller 3.2, `2` for a 2.12 controller.

#### Run the bringup

Virtual mode, RViz:

```bash
ros2 launch dsr_bringup2 dsr_bringup2_rviz.launch.py mode:=virtual host:=127.0.0.1 port:=12345 model:=m0617
```

Virtual mode, MoveIt:

```bash
ros2 launch dsr_bringup2 dsr_bringup2_moveit.launch.py mode:=virtual model:=m0617 host:=127.0.0.1
```

Real mode, RViz:

```bash
ros2 launch dsr_bringup2 dsr_bringup2_rviz.launch.py mode:=real host:=192.168.1.100 port:=12345 model:=m0617 rt_host:=192.168.1.100
```

Real mode, MoveIt:

```bash
ros2 launch dsr_bringup2 dsr_bringup2_moveit.launch.py mode:=real host:=192.168.1.100 port:=12345 model:=m0617 rt_host:=192.168.1.100
```

Replace `192.168.1.100` with your controller IP.

Real mode needs Remote mode OFF on the teach pendant. With Remote ON, the controller refuses the control-authority handover and the driver reports `AUTHORITY : MONITORING_ACCESS_CONTROL_DENY`.

For controllers up to 3.3, set `rt_host` to the controller IP. Without it the driver falls back to `192.168.137.50` and the RT stream fails. From 3.4, the RT stream is on the API address, so `rt_host` is the controller IP. Tested on controller 3.2 (DRCF GF03020100, DRFL GL013305).

Real-mode motion on controller 3.2 triggers a `[2.1908] desired position = -nan` alarm and the servo turns off after the move. This is a Doosan firmware bug, fixed in V3.7. The MoveIt trajectory itself contains no NaN (verified). If you run controller 3.2, update the firmware to V3.7 or later.

## Status

- M1, collision-free home recovery: in progress, home recovery and numbers due Dec 24, 2026; planner tuning and validation in Jan 2027
- M2, contact-aware recovery (detect, retreat, replan): Jan 2027
- M3, webcam obstacle perception: Jan 2027

## Safety Disclaimer

This is not a safety system. The Doosan arm has its own built-in collision detection, which triggers a protective stop and needs a human to recover. This project detects contact earlier, at a lower threshold, and retreats and replans without triggering that stop. That avoids downtime. It does not replace the built-in interlock.

Real-robot runs are tested in simulation first, and no motion runs unsupervised.
