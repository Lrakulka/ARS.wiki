## Things good to know

### How to make robot's position stable in simulator
`mr RobotPose OracledWorldModelProvider`

### How to get robot's current position
`RobotPose` contains the believed position

### How to set your robot's role
You need to create your role in folder "/Src/Modules/BehaviorControl/BehaviorControl2015/Options/Roles/"
Than in file "/Src/Modules/BehaviorControl/BehaviorControl2015/Options.h" add line
    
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