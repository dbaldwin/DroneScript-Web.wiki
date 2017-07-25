The following functions are available to DroneScript users to create autonomous missions for DJI aircraft using JavaScript. Keep in mind that all units are metric by default. In DroneScript users can toggle between metric and imperial units.

#### `takeoff();`
Takeoff with no altitude specified. The aircraft will takeoff to 1m AGL.
***
#### `takeoff(100);`
Takeoff to 100m AGL.
***
#### `changeAltitude(50);`
Aircraft will change altitude to 50m AGL. This is an absolute value so if your aircraft if flying at 70m AGL it will descend to 50m AGL.
***
#### `flyForward(10);`
Fly forward 10m from the current position and heading. 
***
#### `yaw('right', 90);`
Aircraft will yaw right 90 degrees from the current heading.
***
#### `yaw('left', 180);`
Aircraft will yaw left 180 degrees from the current heading.