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
#### `flyTo(latitude, longitude);`
Tell the aircraft to fly to the specified latitude and longitude. For example `flyTo(-32.123, -98.456);`.
***
#### `yaw('right', 90);`
Aircraft will yaw right 90 degrees from the current heading.
***
#### `yaw('left', 180);`
Aircraft will yaw left 180 degrees from the current heading.
***
#### `pitchGimbal(-45);`
Pitch the gimbal down to -45 degrees. Depending on DJI aircraft this range can be from +30 to -90 degrees.
***
#### `takePhoto();`
Tell the camera to take a photo.
***
#### `takePhoto(5, 10);`
Tell the camera to take 5 photos with a 10 second interval between each photo.
***
#### `startVideo();`
Tell the camera to start recording video indefinitely. Camera will stop recording video when the `stopVideo();` function is reached or when a user presses the video button on their RC.
***
#### `startVideo(60);`
Tell the camera to record 60 seconds of video. After 60 seconds the camera will stop recording.
***
#### `stopVideo();`
Tell the camera to stop recording video.
***
#### `land();`
Tell the aircraft to descend and land at the current location.
***
#### `landAtHome();`
Tell the aircraft to return to the home location and land. The home location is generally recorded at the takeoff location.







