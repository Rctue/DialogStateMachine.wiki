# Non-Verbal Communication
As the robot has a humanoid shape it is possible to use several non-verbal social cues. The most important but sometimes overlooked non-verbal communication is approaching. A second important social cue is eye contact as it is considered to play an important role in many aspects of human-human communication such as timing and joint attention. Third, a substantial part of human-robot interaction involves understanding the robot’s intentions. To that end the robot thinks out loud and produces human-like movements. Also, human speech is usually accompanied by gesticulation, small gestures that improve understanding. Finally, as a robot is an electronic device, its non-human features like the eye LEDs are used to provide feedback to the user. In PT2 all these features are present and captured in the newly developed dialog management system.

## The Dialog Management System
In prototype 1 many features like thinking out loud, using the eye LEDs and gesticulation were tested. Given the positive formative evaluation it is safe to say that this functionality worked as expected. For prototype 2 we developed a way to combine dialog with gestures and eye LED signals. This was done in such a way that the content of the dialog is separated from the code that implements it.

### Description of the DialogStateMachine Class
The core component is a python program DialogStateMachine.py that implements an `SMDialog` class. It is implemented as a state machine for the SMACH package of the ROS system (http://www.ros.org/wiki/smach ). When initialized the class contains a link to a dialog file that defines the content and three states i.e. the `Start` state, the `DoQuestion` state and the `GetAnswer`. A graphical overview of the DialogStateMachine is shown in Figure 1. 
 
![image/dialogue_state_machine.png](https://github.com/Rctue/DialogStateMachine/blob/master/images/dialogue_state_machine.png)
Figure 1: Structure of the DialogStateMachine class in action as visualized with the ROS Smach viewer package.

The Start state initializes the link with the robot using Aldebaran’s naoqi SDK and it reads the dialog file that is passed to the constructor of this class during initialization. The dialog file contains the texts of the questions to ask and the messages to deliver. It also contains the logical sequence of how to proceed from one question/message to another based on the answers that are given. Furthermore, it contains the filenames of files containing the description of accompanying gestures and facial LED patterns. All files are simple text files and can be edited without changing the code of the KSERA system. A detailed description of the dialog files and the related gestures files and eye LED pattern files is given in [[Dialog Files|Dialog Files]].

Once the initialization is done, the `Start` state reads the next entry of the dialog file and determines whether a question should be asked or a message delivered or that the state machine should end.

The `Doquestion` and `Message` state are mostly the same. They take care of sending the proper commands to the robot so that the speech, gestures and LED patterns are played back in the correct way. The message state either succeeds and goes back to the start state or it fails and the state machine ends. If a question was asked, the robot first needs to listen for a reply, so the DoQuestion state proceeds to the GetAnswer state. The gesture files are python scripts that contain the names, times and values of the joint angles of the NAO robot. They are most easily generated using the Choregraphe graphical programming tool provided by Aldebaran robotics (see appendix). The LED pattern files are simple text files containing a list of LED colours, display durations and frequencies for a number of predefined LED groups (see appendix). The speech, gestures and LED patterns are played back in parallel, starting at the same time. To coordinate these behaviours the dialog files must be field tested so that the proper text is spoken while the gestures and LED patterns are displayed.

The `GetAnswer` state invokes the speech recognition engine of the KSERA system and waits for a reply. If the answer was not intelligible the question is repeated, but no more than three times. Optionally, keyboard input can be given to override the speech recognition. This way the proper functioning of the system is guaranteed during the field trials as an experimenter can give the correct answer if the speech recognition is not recognizing properly. As soon as a proper answer is given the state machine proceeds to the `Start` state with the reply.

### Using the DialogStateMachine Class
To use the `DialogStateMachine` a connection to the robot and the speech recognition system it needed. In addition the dialog files containing the content of the dialogs is needs. Suppose there are two dialog files dialog1.csv and dialog2.csv, the `DialogStateMachine` class is invoked as follows:

    #import relevant stuff
    from DialogStateMachine import SMDialog
    from readconfigfile import ReadConfigKey

    #Read nao ip
    mykey=ReadConfigKey('IP_NAO')
    mynao_ip=mykey[1]

    #Create any number of instances of the state machine class SMDialog() and extract the statemachine sm_top:
    sm_dialog1=SMDialog("dialog1.csv", mynao_ip).sm_top
    sm_dialog2=SMDialog("dialog2.csv", mynao_ip).sm_top

    # add them to your own state machine
    smach.StateMachine.add('DIALOG_1', sm_dialog1,
            transitions={'top_yes': 'next_state_if_yes',
                         'top_no': 'next_state_if_no',
                         'top_aborted':'next_state_if_aborted'})
### Summary
The DialogStateMachine class is a very powerful dialog management system that is compact and can be reused in different contexts as it separates content from implementation. It also combines gestures, LED patterns and speech in a relatively straightforward but flexible way, so that it is simple to build new content.  