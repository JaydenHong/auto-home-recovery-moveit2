# auto-home-recovery-moveit2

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

- Robot: Doosan M0617
- Stack: ROS 2 Jazzy, MoveIt2
- Environment: Ubuntu 24.04 on WSL

The cell model is built from primitives first (boxes and cylinders). The tool model starts as a bounding-box envelope and moves to an exact mesh later.

## Results

Not yet measured. The plan is 10 to 20 start poses, a mix of random poses and poses close to collision, reporting success rate, planning time, and execution time. The numbers go here once the runs are done.

## Build and run

Work in progress. The virtual setup is being built first: clone the Doosan driver, build the workspace, then run RViz and MoveIt in virtual mode and test planning to home. Real-robot runs follow after the virtual test passes.

## Status

- M1, collision-free home recovery, including planner tuning and validation: in progress, due Dec 18, 2026
- M2, contact-aware recovery (detect, retreat, replan): Jan 2027
- M3, webcam obstacle perception: Jan 2027

## Safety

This is not a safety system. The Doosan arm has its own built-in collision detection, which triggers a protective stop and needs a human to recover. This project detects contact earlier, at a lower threshold, and retreats and replans without triggering that stop. That avoids downtime. It does not replace the built-in interlock.

Real-robot runs are tested in simulation first, and no motion runs unsupervised.
