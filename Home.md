The SMDialog class implements a simple state machine that combines speech, gestures and LED patterns for the Nao robot (Aldebaran Robotics, Fr).

There are two versions:
- ROS Smach statemachine version in `/smach` (see [[ROS Dialog state machine|ROS Dialog State Machine]])
- Standalone version in `/`

The formatting of the [[Dialog .csv|Dialog files]] files is described [[here|Dialog files]].

## SMDialog API
 
This class has no public methods, variables or events.
Import statement:

    from DialogStateMachine import SMDialog
 
Construction:

    Dialog(configuration_filename, ip_address, port)
 
An Dialog object contains everything necessay to conduct a mini-dialog with the user.
 
Parameters:  
`configuration_filename`:	Dialog configuration filename.  
`ip_address`:	IP address of the NAO robot. Optional: default is 'localhost'.   
`port`:	Port number to use for communication with the NAO. Optional: default is 9559.  