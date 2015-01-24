This will be held in the rover/src/owr_messages folder in the repo, but the package can be simlinked into other folders as needed
Topics
-----------

| What          |  Message               |   Topic           |
|---------------|------------------------|-------------------|
|Robot Direction|geometry_msg/Twist      |/owr/control/drive |
|Camera Angle   |owr_message/camera_angle|/owr/control/camera|
|Arm Actuators  |owr_messages/motors     | /owr/control/arm  |


Messages
-------------

### owr_messages/camera_angle
| Type          |  Name        |
|---------------|--------------|
| Vector3       |  angle       |
| Int32         |  feed_number |


### owr_messages/motor
| Type          |  Name         |
|---------------|---------------|
| float64       |  angle        |
| Int32         |  motor_number |


