This page contains an overview of how all the computing parts of the project fit together.
![Nodes Diagram](https://raw.githubusercontent.com/bluesat/owr_software/master/Documentation/nodes.jpeg)[(Full Sized Image)](https://raw.githubusercontent.com/bluesat/owr_software/master/Documentation/nodes.jpeg) [(Dia File)](https://github.com/bluesat/owr_software/blob/master/Documentation/nodes.dia)

***
### Key
* Blue dashed line - ROS Topic (information)

* Red line - ROS Topic (command)

* Purple Line - Hardware connection (E.g. serial BUS) 

* Dashed Box - ROS node provided by ROS

* Double Lined Box - Hardware Component

* Single Lined Box - OWR ROS Node

***
Note: The diagram is not yet complete, most ROS topic names, along with some nodes are missing. RoS topics may be grouped

****
##Nodes

###Navigation GUI
**ros_node**: navigation_gui

**ros_package**: owr_gui

**issues**: [#28](https://github.com/bluesat/owr_software/issues/28) , [#56](https://github.com/bluesat/owr_software/issues/56)

**inputs**: 

| Topic                  | Type                    |
-------------------------|-------------------------|
| /owr/status/battery    | owr_messages/bat_status |
| /owr/status/signal     | owr_messages/signal     |
| /owr/sensors/containers| owr_messages/containers |
| TODO: add camera in    |  TODO                   |

**outputs**: 

| Topic                     | Type                    |
----------------------------|-------------------------|
| /owr/control/activateFeed | owr_messages/stream     |
