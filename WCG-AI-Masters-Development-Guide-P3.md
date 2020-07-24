[Previous Page - Section 3 - Development Guide (2/4)](WCG-AI-Masters-Development-Guide-P2)
***

## Section 3 - Player Program Development Guide

> **In WCG AI Masters, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half.**

### 4) Robot Control Signal

In WCG AI Masters, the robots can move with two wheels attached on their sides and can kick and jump with two sliders attached on their front and bottom ([2-2 Soccer Robot Dimensions](WCG-AI-Masters-Specifications-P2#2-soccer-robot)). The wheel and slider control method ‘set_speeds()’ method can be called by the player program to request the simulation program to set the velocities to desired values. As the input to the method, **a list of 20 float values should be provided**. **Each value corresponds to velocities of two wheels and two sliders. The values for wheels are in m/s. The values for sliders can be 0~10 and it corresponds to 0~2m/s for front slider and 0~3m/s for bottom slider**

<table>
  <tr>
    <td align="center" colspan="3"><b>Robot Control Signal List</b></td>
  </tr>
  <tr>
    <td align="center"><b>Index</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>[0]</b></td>
    <td>float</td>
    <td>Velocity of GK's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[1]</b></td>
    <td>float</td>
    <td>Velocity of GK's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[2]</b></td>
    <td>float</td>
    <td>Velocity of GK's front slider</td>
  </tr>
  <tr>
    <td align="center"><b>[3]</b></td>
    <td>float</td>
    <td>Velocity of GK's bottom slider</td>
  </tr>
  <tr>
    <td align="center"><b>[4]</b></td>
    <td>float</td>
    <td>Velocity of D1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[5]</b></td>
    <td>float</td>
    <td>Velocity of D1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[6]</b></td>
    <td>float</td>
    <td>Velocity of D1's front slider</td>
  </tr>
  <tr>
    <td align="center"><b>[7]</b></td>
    <td>float</td>
    <td>Velocity of D1's bottom slider</td>
  </tr>
  <tr>
    <td align="center"><b>[8]</b></td>
    <td>float</td>
    <td>Velocity of D2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[9]</b></td>
    <td>float</td>
    <td>Velocity of D2's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[10]</b></td>
    <td>float</td>
    <td>Velocity of D2's front slider</td>
  </tr>
  <tr>
    <td align="center"><b>[11]</b></td>
    <td>float</td>
    <td>Velocity of D2's bottom slider</td>
  </tr>
  <tr>
    <td align="center"><b>[12]</b></td>
    <td>float</td>
    <td>Velocity of F1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[13]</b></td>
    <td>float</td>
    <td>Velocity of F1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[14]</b></td>
    <td>float</td>
    <td>Velocity of F1's front slider</td>
  </tr>
  <tr>
    <td align="center"><b>[15]</b></td>
    <td>float</td>
    <td>Velocity of F1's bottom slider</td>
  </tr>
  <tr>
    <td align="center"><b>[16]</b></td>
    <td>float</td>
    <td>Velocity of F2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[17]</b></td>
    <td>float</td>
    <td>Velocity of F2's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[18]</b></td>
    <td>float</td>
    <td>Velocity of F2's front slider</td>
  </tr>
  <tr>
    <td align="center"><b>[19]</b></td>
    <td>float</td>
    <td>Velocity of F2's bottom slider</td>
  </tr>
  
</table>

Once the velocities are requested, the simulator program keeps the same velocities until one of followings happens:

① The player program sends a new set of velocities. In this case, the velocities are updated accordingly.

② The game enters in special states such as [kick-off](WCG-AI-Masters-Rules-P5#7-kick-off), [corner kick](WCG-AI-Masters-Rules-P6#8-corner-kick), [penalty kick](WCG-AI-Masters-Rules-P7#9-penalty-kick) and [goal kick](WCG-AI-Masters-Rules-P8#10-goal-kick). In this case, the velocities of all robots are set to zero. Then, the velocities of the robot that is allowed to move in the state can be updated again when the special state begins. The velocities of remaining robots can be updated again when the special state ends.

③ The robot is [sent out](WCG-AI-Masters-Rules-P9#12-robot-send-out) from the field. In this case, that robot’s velocities are set to zero. The velocities can be updated again when the robot returns to the field.

***
[Next Page - Section 3 - Development Guide (4/4)](WCG-AI-Masters-Development-Guide-P4)