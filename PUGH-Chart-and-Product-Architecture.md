## Weightage of objectives
|Objective|Weightage|
|--|--|
|Safety|10|
|Entertaining|8|
|Interactive|7|
|Aesthetically Pleasing|4|
|Portability|3|

## PUGH Chart
|Objectives|Weightage|Design 1|Design 2|Design 3|Design 4|
|---|---|---|---|--|--|
|Safety|10|+|Datum|++|+|
|Entertaining|8|0|Datum|0|-|
|Interactive|7|+|Datum|+|-|
|Aesthetically Pleasing|4|+|Datum|++|++|
|Portability|3|-|Datum|+|+|
|+Score||21|0|38|21|
|-Score||3|0|0|15|
|Total||18|0|38|6|

## Justification
### Design no.:- 1

|Objective|Score|Justification|
|---|---|---|
|Safety|10|Since all of the mechanism is inside a box its safe|
|Entertaining|8|It's quite entertaining since the controller used is your phone and seeing an object shift by just tilting your phone is fun to watch.|
|Interactive|7|Pretty interactive since it is using your arm's precise movement to control the maze|
|Aesthetically pleasing|4|Not that good looking since it has a slender support on top of which a maze is placed|
|Portability|-3|Since the structure itself is big portability is not that easy |

### Design no. :- 2

|Objective|Score|Justification|
|---|---|---|
|Safety|0|Since it has a moving frame itself the probability of it breaking and the pieces moving out is high|
|Entertaining|0|Since it has a tracer ball control it can be easily controlled by a finger and watching the ball move is entertaining|
|Interactive|0|Since it has a tracer ball as a controller one/two fingers are enough to control the maze|
|Aesthetically Pleasing|0|Since it has the mechanism out in the open it wouldn't look good|
|Portability|0|Since it has mechanism that are open and not contained the risk of them getting damaged is high|

### Design no. :- 3

|Objective|Score|Justification|
|---|---|---|
|Safety|20|Since all the mechanism is inside the box and is controlled by rack and pinion mechanism it can fully be controlled and the chance of anything going wrong is close to zero|
|Entertaining|0|It has a joystick like controller it is very entertaining to see the maze shift and the ball move just by controlling the joystick|
|Interactive|7|Since it uses a joystick controller it is pretty interactive as whole movement of the hand is needed to control the movement of the maze|
|Aesthetically Pleasing|8|Since all of the mechanism is contained the outer can be manipulated to make it aesthetically pleasing|
|Portability|3|Since the end result has all mechanism contained and all parts are stable it is easily portable|

### Design no. :- 4

|Objective|Score|Justification|
|---|---|---|
|Safety|10|Since it is controlled by pulley mechanism and mechanisms are contained this design is safe|
|Entertaining|-8|Since all we have to do is to press buttons to move the entire maze its not that entertaining|
|Interactive|-7|Since it has a button controller it can be fully controlled by a single finger so not that interactive|
|Aesthetically Pleasing|8|Since it has all the mechanism contained the outer appearance can be controlled to make it look good|
|Portability|3|Since the end result has all mechanism contained and all parts are stable it is easily portable|

## Selected design
![](https://user-images.githubusercontent.com/46932836/52931670-3120ce80-3373-11e9-8e82-f884e1f7755b.png)


## Glass Box With Sub Systems
![screenshot 125](https://user-images.githubusercontent.com/46927588/52931564-dbe4bd00-3372-11e9-85b6-041c52536ac1.png)


## Identified Subsystems
|Sl.no.|Sub Systems|
|--|--|
|1|Input Module|
|2|Interpreting module|
|3|Maze control unit|
|4|Indication Module|

## Functional Tree Vs Component hierarchy
![jeuifohweuifhewouifhaewiuhfoiseuifp](https://user-images.githubusercontent.com/46929977/52945000-c2ee0300-3396-11e9-8007-ec969d476865.png)

## Relations between the sub systems
### **Sub System 1**

||Sub System 2|Sub System 3|Sub System 4|
|--|--|--|--|
|Energy Interaction|1|0|0|
|Data Interaction|1|0|0|
|Material Interaction|0|0|0|
|Spacial Interaction|0|1|0|

**Explanation**

*Electrical energy flows between input module to interpreting module.

*Flow of Data  from input module to interpreting module.

*safe movement should be kept in point while giving input to the machine.

*No other modules or units are having any interaction with input unit.
 
### **Sub System 2**

||Sub System 1|Sub System 3|Sub System 4|
|--|--|--|--|
|Energy Interaction|1|1|0|
|Data Interaction|1|1|0|
|Material Interaction|0|1|1|
|Spacial Interaction|0|1|0|

**Explanation**

*Electrical energy flows between input module to interpreting module.

*Electrical energy converts to mechanical energy from interpreting module to maze control unit for the movement of moving maze and rotating object.

*Flow of Data that flows from input module to interpreting module.

*Flow of Data to control the motion of maze flows from interpreting module to Maze control unit.

*Material interaction i.e. placing the ball and moving the ball is involved between interpreting module to Maze control unit.

*Support should be strong and flexible to move the maze after interpreting.

*No other modules or units are having any interaction with interpreting unit.


### **Sub System 3**

||Sub System 1|Sub System 2|Sub System 4|
|--|--|--|--|
|Energy Interaction|0|1|0|
|Data Interaction|0|1|1|
|Material Interaction|0|0|1|
|Spacial Interaction|1|1|1|

**Explanation**

*Electrical energy converts to mechanical energy from interpreting module to maze control unit for the movement of moving maze and rotating object.

*Flow of Data to control the motion of maze flows from interpreting module to maze control unit.

*Flow of data from interpreting the module to indication module to sense and indicate process completion.

*Material interaction i.e. moving the ball is involved between interpreting module to indication module.

*safe movement should be kept in point while giving input to the machine.

*Support should be strong and flexible to move the maze after interpreting.

*Support should be feasible to sense and indicate the rotating object by holding it.


### **Sub System 4**

|-|Sub System 1|Sub System 2|Sub System 3|
|--|--|--|--|
|Energy Interaction|0|1|0|
|Data Interaction|0|1|1|
|Material Interaction|0|0|1|
|Spacial Interaction|0|0|1|

**Explanation**

*Electrical energy will flow from interpreting module to indication module for indication.

*Flow of Data to control the motion of maze flows from interpreting module to maze control unit.

*Flow of data from interpreting the module to indication module to sense and indicate process completion.

*Rotating object will move from maze controlling unit to indication unit for process completion.

*Support should be feasible to sense and indicate the rotating object by holding it.


 