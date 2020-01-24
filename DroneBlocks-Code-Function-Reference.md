The following functions are available to DroneBlocks Code users to create autonomous missions for Tello & Tello EDU drones using JavaScript.

#### `takeoff();`
The drone will takeoff to approximately 4-5' AGL.
***
#### `setSpeed(50, 'cm/s');`
#### `setSpeed(30, 'in/s');`
Set the drone's flying speed. The first function parameter is speed and can be an integer between 10-100 centimeters per second or 4-39 inches per second. The second function parameter is units and can either be 'cm/s' or 'in/s'.
***
#### `flyForward(24, 'cm');`
#### `flyForward(24, 'in');`
Command the drone to fly forward. The first function parameter is distance and can be an integer between 20-500 centimeters or 8-196 inches. The second function parameter is units and can either be 'cm' or 'in'.
***
#### `flyBackward(24, 'cm');`
#### `flyBackward(24, 'in');`
Command the drone to fly backward. The first function parameter is distance and can be an integer between 20-500 centimeters or 8-196 inches. The second function parameter is units and can either be 'cm' or 'in'.
***
#### `flyLeft(24, 'cm');`
#### `flyLeft(24, 'in');`
Command the drone to fly left. The first function parameter is distance and can be an integer between 20-500 centimeters or 8-196 inches. The second function parameter is units and can either be 'cm' or 'in'.
***
#### `flyRight(24, 'cm');`
#### `flyRight(24, 'in');`
Command the drone to fly right. The first function parameter is distance and can be an integer between 20-500 centimeters or 8-196 inches. The second function parameter is units and can either be 'cm' or 'in'.
***
#### `flyUp(24, 'cm');`
#### `flyUp(24, 'in');`
Command the drone to fly up. The first function parameter is distance and can be an integer between 20-500 centimeters or 8-196 inches. The second function parameter is units and can either be 'cm' or 'in'.
***
#### `flyDown(24, 'cm');`
#### `flyDown(24, 'in');`
Command the drone to fly down. The first function parameter is distance and can be an integer between 20-500 centimeters or 8-196 inches. The second function parameter is units and can either be 'cm' or 'in'.
***
#### `flyXYZ(24, 24, 24, 'cm');`
#### `flyXYZ(24, 24, 24, 'in');`
Command the drone to a X/Y/Z location from the current position. The first function parameter is the X distance, the second parameter is the Y distance, and the third parameter is the Z distance. This function will accept positive and negative integers.
***
#### `flyCurve(25, 25, 0, 0, 50, 0, 'in');`
#### `flyCurve(25, 25, 0, 0, 50, 0, 'in');`
***
#### `hover(5);`
***
#### `yawRight(90);`
***
#### `yawLeft(90);`
***
#### `flipForward();`
***
#### `flipBackward();`
***
#### `flipLeft();`
***
#### `flipRight();`


