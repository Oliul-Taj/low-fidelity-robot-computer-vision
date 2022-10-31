# Tokai: Computer Vision on a Low-Fidelity Robot

Tokai is a small robot built from low-end parts that uses deep-learning object detection to find waste plastic bottles and pick them up. Cheap, abstract-shaped robots usually can't run machine learning well, so the point of the work was to see how far you can get, what goes wrong, and what that means for designing such robots. It was published at IEEE NICS 2022.

Built in 2022, paper presented in October 2022.

![Robot](images/robot-labelled.jpg)

## Paper
J. Nayeem, M. O. P. Taj, M. S. Mahmud, F. Hossain and A. A. Arabi, "Implementation of Computer Vision in Low Fidelity Robots: Analysis, Challenges, and Design Implications", 9th NAFOSTED Conference on Information and Computer Science (NICS 2022), pp. 339–344.
DOI: [10.1109/NICS56915.2022.10013428](https://doi.org/10.1109/NICS56915.2022.10013428)

## How it works
The robot streams camera frames to a computer that runs the detector. The detection result decides where to turn and when to drive forward, and a gripper arm closes on the bottle once it is in reach.

| System architecture | Control flow |
|---|---|
| ![](images/architecture.png) | ![](images/system-algorithm.jpg) |

| Grabbing sequence | Training loss |
|---|---|
| ![](images/grabbing.png) | ![](images/loss-graph.png) |

The paper PDF is published by IEEE and is not included here.
