###Movement API

## Control the movement of your robot

The movement API provides six simple methods of controlling the robots movement.
 
**Move Forward**

_robot.forward()_
* This will move the robot forward at 100% speed and continue until you run _robot.stop()_

_robot.forward(speed)_
* Speed is a percentage, must be a number between 0-100 

_robot.forward(speed, time)_