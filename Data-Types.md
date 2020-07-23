## Motivation
Within our team, there are 3 interconnected domains: Perception, Path Planning and Path Tracking with different data input and output expectations. For best standards, each domain defines a data type, which acts as an information contract. These data types are already defined, and listed below:
* `SLAMData` (`src/perception/slam_data.py`): Reads the Environment and contains vehicle state information and observed left and right cones
* `PlannerData` (`src/path_planning/planner_data.py`): Optimal planned path output by Path Planner
* `ActuationData` (`src/path_tracking/actuation_data.py`): Actuation command determined by Path Follower, to be sent to EMC, or in this case, the Environment to move the car

## Description
How these data types interact is as follows:
1. At each iteration (including the start), the `SLAM` reads the `Environment` and outputs `SLAMData`
2. Immediately, the Path Planner receives this `SLAMData`, compute an optimal path(s) and outputs this information as `PlannerData`
3. The Path Follower (Path Tracking) takes in the previously observed `SLAMData` and the computed `PlannerData`, and outputs `ActuationData` which is intended to drive the car.
4. The resulting `ActuationData` gets sent to `Environment` (or EMC in real life) in order to actually drive the car. Afterwards, the cycle starts over with `SLAM` reading the updated environment state. Also, the `Environment` consisting of car and cones is also plotted.

In summary, `SLAMData` -> `PlannerData` -> `ActuationData`

## Interfaces
In each of the Path Planning and Path Tracking directory, there is an `interface.py` file. These interfaces define what inputs an algorithm expects, and what it should output, as outlined in the Description section above. Thus, it is strongly encouraged to implement these interfaces in any of the planning and tracking algorithms (by inheriting these interfaces as Python does not support interface). 