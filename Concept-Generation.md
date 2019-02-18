## Problem Definition
There is a need for an innovative useless machine as an entertainment source in a company workplace. The prototype mustn't do a specific job but should be efficient in relieving the stress of the employees working there. It must be safe to use and non-hazardous in nature. The prototype should be entertaining, must interact with the human body.It must be Aesthetically pleasing. It must be portable. It should not cost more than 4000 rupees . The size of the prototype should be under 2 * 2 * 2 cubic feet and the weight must not exceed 3 kgs. It should be operable by one employee at a time.It must show completion either by a buzz sound or LED blimps. It must have periodically blinking light denoting position of the ball/object. It should be able to sense the ball and hit it automatically.It should not make noise greater than 60 decibel.

## Black Box
![img-20190212-wa0031](https://user-images.githubusercontent.com/46929977/52650357-1af8b580-2f10-11e9-98bd-4c0db43802b3.jpg)



## Main Functions
* Indication of On/Off.
* Sense the ball.
* Hitting ball mechanism.
* Periodically blinking lights.

## User Interaction
|Sl.no.|User Actions|System Behavior.|
|--|--|--|
|1.|Switches On/Off|Gets Data,Switches On/Off, Indicates the information|
|2.|Places The ball|Senses the ball, sends information to Arduino which sends command to periodically blinking lights indicating position|
|3.|Controls the ball path|Gets the information and hits the ball accordingly.In end sends data to command control for process completion, which is indicated to user|
|4.|Acknowledges completion, switches off/gives repetition command|Gets Data and operates accordingly|

## Functional Tree

![](https://user-images.githubusercontent.com/39514838/52685298-465ebd00-2f6f-11e9-82da-2399c8a23005.png)

## Glass box
![screenshot 120](https://user-images.githubusercontent.com/46927588/52684947-f16e7700-2f6d-11e9-9ea3-c8200da5b519.png)




## Morphological chart
|Sl.no.|Functions|Means 1|Means 2|Means 3|Means 4|
|--|--|--|--|--|--|
|1|Indication (On/Off)(Manual/Automatic)|LED|Display|Voice|--|
|2|Type of Ball|Metal|Rubber|Plastic|--|
|3|Sensors|IR sensor|Ultrasonic|Sound Detection|--|
|4|User Control ball movement|Buttons|Gyroscope Arm|Smartphone|USB Cable|
|5|Ball hitting mechanism|Pistons|DC Motors With Arm|Air Blower|Spring mechanism|
|6|Ball Stopping mechanism|Small hole|Magnets|Inclined stopper||

## Conceptual Designs
### Concept 1
![](https://user-images.githubusercontent.com/46932836/52932994-c625c680-3377-11e9-8e76-2f3fd6d92156.jpg)


### Concept 2

![](https://user-images.githubusercontent.com/46932836/52931711-57df0500-3373-11e9-91e3-77815f5c8cbd.png)


### Concept 3
![](https://user-images.githubusercontent.com/46932836/52931670-3120ce80-3373-11e9-8e82-f884e1f7755b.png)


### Concept 4

![](https://user-images.githubusercontent.com/46932836/52931731-7218e300-3373-11e9-92ae-b64a7b65af45.png)



