# Input/Output Module

## Fabrication Plan
|Part|Off-the shelf part or hand made|Type of material|Fabrication Process if needed|Approximate time needed|
|--|--|--|--|--|
|1 inch Pipe|Hand Made|Plastic|To be cut|30 mins|
|Bottles|Hand made|Plastic|To be cut and Funnel and Cup|60 mins|
|Switch|Ready made|plastic|-|-|
|LED|Ready made|-|-|-|
|IR sensor|Ready made|-|-|-|
|Buzzer|Ready made|-|-|-|


## **input/output module**

||In\Out Module|Sensing and Actuation|
|--|--|--|
|Energy Interaction|1|0|
|Data Interaction|1|1|
|Material Interaction|1|1|
|Spacial Interaction|1|1|

**Explanation**
* Electrical energy is transformed to mechanical energy from Input module to maze control unit.
* The moving object is delivered from maze control unit to sensing and indication module.
* Maze control unit houses all the remaining subsystems.
* Maze will move back and forth using controller from the input.
*Ball is transferred from 

Functionality Test

|Functions|Planned Inputs|Test Procedure|Expected Outputs|Actual Outputs after Testing|Pass/Fail|
|--|--|--|--|--|--|
|1.Switches On/Off|On/Off switch as Input|Switching the On/Off switch several times ad checking for any errors|The switch must not malfunction and work properly.|The structure is functional|Pass|
|2.Senses The Ball|Ball|Sending the ball through the IR sensor many times and noting down the results from IR sensor Outputs|The sensor must always detect the ball|The ball is always detected and IR works good|Pass|
|3.Activated buzzer after sensing Ball|Input from Arduino after sensing Buzzer|Sending multiple time the input to buzzer to be activated|The Buzz must always work|The buzzer worked everytime the ball crossed the end|Pass|



