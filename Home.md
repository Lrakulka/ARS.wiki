## Things good to know

### How to make robot's position stable in simulator
`mr RobotPose OracledWorldModelProvider`

### How to get robot's current position
`RobotPose` contains the believed position


### How to get robot's number
`theRobotInfo.number`

### How to set your robot's role
You need to create your role in folder "/Src/Modules/BehaviorControl/BehaviorControl2015/Options/Roles/"
Then in file "/Src/Modules/BehaviorControl/BehaviorControl2015/Options.h" add line
    
    #include "Options/Roles/YourRole.h"

### How to change robot strategy
Open file "Src/Modules/BehaviorControl/BehaviorControl2015/Options/GameControl/PlayingState.h"
and change Role to yours here 

    option(PlayingState)
    {
      initial_state(play)
      {
        action
        {
          YourRole(); 
        }
      }
    }

### Hot to add your custom animation
Create your mof file. In the file set 

    motion_id = "name of your animation"

Add transaction for the animation

    transition "name of your animation" "name of your animation" start

Add your action name in property header file. For example in SpecialActionRequest.h
edit next line

    ENUM(SpecialActionID,
    {,
       playDead,
       sitDown,
       stand,
       standHigh,
       "your animation name",
    });