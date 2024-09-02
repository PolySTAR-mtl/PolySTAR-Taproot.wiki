# MoveUnjamCommand
The `MoveUnjamCommand` class inherits from `MoveUnjamComprisedCommand` and is used to handle the unjamming process of a component or subsystem. This command is specific to a feeder system, as it utilizes the `FeederPositionSubsystem` as one of its constructor parameters.

## Class Declaration
Below is an excerpt from the header file (`feeder_move_unjam_command.hpp`) showing the class declaration:

```cpp
namespace control
{
namespace feeder
{
class FeederMoveUnjamCommand : public tap::control::setpoint::MoveUnjamComprisedCommand
{
public:
    FeederMoveUnjamCommand(FeederPositionSubsystem *const feeder, src::Drivers *drivers);

private:
    FeederPositionSubsystem *const feederSubsystem;
    src::Drivers *drivers;
};
} // namespace feeder
} // namespace control
```
## Analysis
**Inheritance:** `FeederMoveUnjamCommand` inherits from `tap::control::setpoint::MoveUnjamComprisedCommand`, which means it uses the basic functionalities provided by `MoveUnjamComprisedCommand` while adding specific functionalities related to the feeder positioning system (`FeederPositionSubsystem`).

**Constructor:** The constructor takes two parameters:

`FeederPositionSubsystem *const feeder`: A constant pointer to a feeder positioning subsystem.

`src::Drivers *drivers`: A pointer to the drivers required for the command.

**Private Attributes:**

`feederSubsystem`: Stores a pointer to the feeder positioning subsystem.

`drivers`: Stores a pointer to the drivers used.
## Class Implementation
Below is an excerpt from the source file (`feeder_move_unjam_command.cpp`) showing the implementation of the methods:

```cpp
FeederMoveUnjamCommand::FeederMoveUnjamCommand(
    FeederPositionSubsystem *const feeder,
    src::Drivers *drivers)
    : tap::control::setpoint::MoveUnjamComprisedCommand(drivers, feeder, MOVE_DISPLACEMENT_TICK, MOVE_TIME_MS, 
                                                        PAUSE_AFTER_MOVE_TIME_MS, true, SETPOINT_POS_TOLERANCE)
{
    // Implementation details here
}
```
## Analysis
**Constructor:** The constructor calls the base class `MoveUnjamComprisedCommand` constructor with several parameters such as drivers, feeder, and various constants like `MOVE_DISPLACEMENT_TICK`, `MOVE_TIME_MS`, etc. This indicates that the command uses these parameters to set up specific movements aimed at unjamming a blockage.
# MoveUnjamComprisedCommand
The `MoveUnjamComprisedCommand` class appears to be a generic class in the `tap::control::setpoint` library that handles unjamming movement commands in a more general sense. It takes parameters like move duration, displacement, and position tolerance.

Although the source files indicate that this class is automatically generated, its primary role is to provide a foundation for specific commands like `FeederMoveUnjamCommand`, encapsulating the movement parameters and operations required to unjam a blockage in a robotic system.