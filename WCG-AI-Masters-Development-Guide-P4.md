[Previous Page - Section 3 - Development Guide (3/4)](WCG-AI-Masters-Development-Guide-P3)
***

## Section 3 - Player Program Development Guide

> **In WCG AI Masters, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half.**

### 4) Selecting Robot Types

In WCG AI Masters, there are four types of robot shapes: B,C,H, and L. Different types of robot can be placed in 5 positions (GK, D1, D2, F1, and F2). this can increase the diversity of strategies. Note that each robot type has different robot size. 'create_world.py' in 'worlds' can be used for selecting types of robots. When executing 'create_world.py' script, you can select uniform numbers and robot type lists for each team. The inputs which need to be typed are following: Uniform number for team A, List of robot type for team A, Uniform number for team B, and List of robot type for team B. The uniform number is shown in the figure below. The list of robot types is a list of five chars which is in 'B, C, H, L'. For example, a list 'LCCHB' means that type of GK is L, type of D1 is C, type of D2 is C, type of F1 is H, and type of F2 is B.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual-2020/blob/master/images/uniform_number.png" width="800"></img><br><b>Uniform Number</b></p>

***
**END OF DOCUMENT**

[Return to  WCG AI Masters - Main Page](WCG-AI-Masters-Main)