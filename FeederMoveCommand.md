# FeederMoveCommand
The FeederMoveCommand class inherits from `tap::control::setpoint::MoveCommand`and is used to manage the movement of a feeder system's motor to a specific setpoint. It leverages the FeederPositionSubsystem to control the feeder's motor position based on predefined parameters like displacement, time, and tolerance.

## Class Declaration
Below is an excerpt from the header file (feeder_move_command.hpp) showing the class declaration:

```cpp
Copier le code
namespace control
{
namespace feeder
{
class FeederMoveCommand : public tap::control::setpoint::MoveCommand
{
public:
    FeederMoveCommand(FeederPositionSubsystem *const feeder);

private:

};  // FeederMoveCommand

}  // namespace feeder
}  // namespace control
```
## Analysis
`Inheritance`: FeederMoveCommand inherits from tap::control::setpoint::MoveCommand, which means it uses the core functionalities provided by MoveCommand while adding specific behavior for the feeder positioning system (FeederPositionSubsystem).

`Constructor`: The constructor takes one parameter:

`FeederPositionSubsystem *const feeder`: A constant pointer to the feeder positioning subsystem that this command will control.
## Class Implementation
Below is an excerpt from the source file (feeder_move_command.cpp) showing the implementation of the constructor:

```cpp
Copier le code
FeederMoveCommand::FeederMoveCommand(
    FeederPositionSubsystem *const feeder)
    : tap::control::setpoint::MoveCommand(feeder, MOVE_DISPLACEMENT_TICK, MOVE_TIME_MS, 
                                          PAUSE_AFTER_MOVE_TIME_MS, true, SETPOINT_POS_TOLERANCE_TICK)
{}
## Analysis
`Constructor`: The constructor initializes the FeederMoveCommand by calling the base class constructor of MoveCommand with several parameters, including feeder, MOVE_DISPLACEMENT_TICK, MOVE_TIME_MS, PAUSE_AFTER_MOVE_TIME_MS, and SETPOINT_POS_TOLERANCE_TICK. These parameters are likely used to control the movement of the feeder motor to a specific position with precise timing and tolerance.
`MoveCommand`
The MoveCommand class, as indicated by its name, is a general-purpose class in the `tap::control::setpoint` library designed to handle movement commands to reach a setpoint. It likely involves parameters such as displacement, duration, and tolerance to control the movement of a subsystem.

Although the source files indicate that this class is auto-generated, its primary role is to provide a foundation for specific commands like `FeederMoveCommand`, encapsulating the necessary parameters and operations to move a component or subsystem in a robotic or automated system.

## Conclusion
The FeederMoveCommand class is designed to control the movement of a feeder subsystem to a specific setpoint. It extends the MoveCommand class, using parameters to define the movement characteristics, such as displacement, time, and tolerance, providing precise control for robotic or automation tasks.
