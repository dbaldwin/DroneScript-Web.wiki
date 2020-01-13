The following functions are available to DroneBlocks Code users to create autonomous missions for Tello & Tello EDU drones using JavaScript.

#### `takeoff();`
The drone will takeoff to approximately 4-5' AGL.
***
#### `setSpeed(50, 'cm/s');`
#### `setSpeed(30, 'in/s');`
The first function parameter is speed and can be an integer from 20 to 500 centimeters. The second function parameter is units and can either be 'cm/s' or 'in/s'. When specifying inches the speed range
***
#### `flyForward(24, 'cm');` or `flyForward(24, 'in');`
Fly forward 24 cm or 24 in. Minimum distance is and maximum distance is.
***