## Glass Box With Sub Systems

![gbox finale](https://user-images.githubusercontent.com/46927588/53087155-7fc59880-352c-11e9-9b85-f23fc4cbf618.png)



## Identified Subsystems
|Sl.no.|Sub Systems|
|--|--|
|1|Input/Output Module|
|2|Maze shifting unit|
|3|Sensing and Actuation Module|

## Functional Tree Vs Component hierarchy
![component](https://user-images.githubusercontent.com/46927588/53087161-80f6c580-352c-11e9-9ada-d0b65daf10d6.png)


## Relations between the sub systems
### **Sub System 1**

||Sub System 2|Sub System 3|
|--|--|--|
|Energy Interaction|1|0|
|Data Interaction|0|1|
|Material Interaction|0|0|
|Spacial Interaction|1|0|

**Explanation**
* Electrical energy is transformed to mechanical energy from Input module to maze control unit.
* There is transfer of data from Input module to Maze control unit to control the maze.
* The input module is held in place by Maze control unit.

 

### **Sub System 2**

||Sub System 1|Sub System 3|
|--|--|--|
|Energy Interaction|1|0|
|Data Interaction|1|1|
|Material Interaction|0|1|
|Spacial Interaction|1|1|

**Explanation**
* Electrical energy is transformed to mechanical energy from Input module to maze control unit.
* The moving object is delivered from maze control unit to sensing and indication module.
* Maze control unit houses all the remaining subsystems.
* Maze will move back and forth using controller from the input.

### **Sub System 3**

||Sub System 1|Sub System 2|
|--|--|--|
|Energy Interaction|0|0|
|Data Interaction|0|1|
|Material Interaction|0|1|
|Spacial Interaction|0|1|

**Explanation**
* rotating object will move from maze control unit to the win hole.
* Indication and sensing module receives the moving object from maze control unit.
* Indication and sensing module is placed inside the maze and control unit.