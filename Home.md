## Things good to know

### How to make robot's position stable in simulator
`mr RobotPose OracledWorldModelProvider`

### How to get robot's current position
`RobotPose` contains the believed position

### How to change robot strategy.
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