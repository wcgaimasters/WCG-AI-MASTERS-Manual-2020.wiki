[Previous Page - Section 1 - Specifications (2/3)](WCG-AI-Masters-Specifications-P2)
***

## Section 1 - SPECIFICATIONS
### 3. Soccer Ball
**3-1. Soccer Ball Dimensions**
<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual-2020/blob/master/images/ball_dimensions.png" width="300"></img><br><b>Soccer Ball</b></p>

The soccer ball is a simple sphere with diameter of 12.0 cm and mass of 18.4 g.

### 4. Contact Properties

In WCG AI Masters, the contacts between objects in the simulation are dealt with contact properties that are defined between two materials contacting. In the simulation, there are seven types of materials.

1. Floor
2. Wall
3. Goal - including goal net
4. Body
5. Wheel
6. Slider
7. Ball

Based on which material is in contact with another material, the coefficient of friction (COF) and the coefficient of restitution (COR) are defined differently.

<table>
  <tr>
    <td><b>COF / COR</b></td>
    <td><b>Body (any role)</b></td>
    <td><b>Wheel</b></td>
    <td><b>Slider</b></td>
    <td><b>Ball</b></td>
  </tr>
  <tr>
    <td><b>Floor</b></td>
    <td>0 / 0</td>
    <td>3 / 0</td>
    <td>1 / 0</td>
    <td>0.1 / 0.3</td>
  </tr>
 <tr>
    <td><b>Wall</b></td>
    <td rowspan="2">1 / 0.1</td>
    <td rowspan="2">1 / 0.1</td>
    <td rowspan="2">1 / 0.1</td>
    <td>1 / 0.3</td>
  </tr>
 <tr>
    <td><b>Goal</b></td>
    <td>1 / 0.05</td>
  </tr>
  <tr>
    <td><b>body</b></td>
    <td>1 / 0.025</td>
    <td>1 / 0</td>
    <td>1 / 0.1</td>
    <td>1 / 0</td>
  </tr>
  <tr>
    <td><b>Wheel</b></td>
    <td>1 / 0</td>
    <td>1 / 0</td>
    <td>1 / 0</td>
    <td>1 / 0</td>
  </tr>
 <tr>
    <td><b>Slider</b></td>
    <td>1 / 0.1</td>
    <td>1 / 0</td>
    <td>1 / 0.1</td>
    <td>1 / 0.8</td>
  </tr>
</table>

***
[Next Page - Section 2 - Rules (1/9)](WCG-AI-Masters-Rules-P1)