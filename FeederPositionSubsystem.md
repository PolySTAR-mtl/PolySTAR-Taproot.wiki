# FeederPositionSubsystem
The FeederPositionSubsystem class inherits from `tap::control::Subsystem` and is used to manage the positioning of a feeder motor using PID (Proportional-Integral-Derivative) controllers. This subsystem allows the user to set and maintain a target position for the feeder.

## Class Declaration
Below is an excerpt from the header file (`feeder_position_subsystem.hpp`) showing the class declaration:

```cpp
namespace control
{
namespace feeder
{
/**
 * A basic Subsystem for interacting with the Feeder motor.
 */
class FeederPositionSubsystem : public tap::control::Subsystem
{
public:
    void initialize();
    void refresh();
    void setPosition(float position);

private:
    tap::motor::DjiMotor feederMotor;
    float feederDesiredPos;
    modm::Pid<float> positionPid;
};
} // namespace feeder
} // namespace control
```
## Analysis
**Inheritance:** FeederPositionSubsystem inherits from `tap::control::Subsystem`, indicating that it is part of a larger control system, likely for a robot or an automated system.

**Private Attributes:**

`feederMotor`: An object of type `tap::motor::DjiMotor`, representing the feeder motor.

`feederDesiredPos`: A float variable to store the desired position of the feeder.

`positionPid`: A PID controller (`modm::Pid<float>`) used to adjust the motor's position smoothly and accurately.

**Public Methods:**

`initialize()`: Initializes the motor and sets up the initial position.

`refresh()`: Updates the subsystem state, likely called periodically to adjust the motor.

`setPosition(float position)`: Sets the target position for the motor.

## Class Implementation
Below is an excerpt from the source file (`feeder_position_subsystem.cpp`) showing the implementation of the methods:

```cpp
void FeederPositionSubsystem::initialize()
{
    feederMotor.initialize();
    feederDesiredPos = feederMotor.getEncoderUnwrapped();
}

void FeederPositionSubsystem::refresh() {
    uint32_t dt = tap::arch::clock::getTimeMillis() - lastRefreshTime;
    lastRefreshTime = tap::arch::clock::getTimeMillis();

    float currentPos = feederMotor.getEncoderUnwrapped();
    float controlEffort = positionPid.update(feederDesiredPos - currentPos, dt);
    feederMotor.setTorque(controlEffort);
}

void FeederPositionSubsystem::setPosition(float position) {
    feederDesiredPos = position;
}
```

## Analysis
`initialize()`: This method initializes the feeder motor (`feederMotor`) and sets the initial desired position using the current position obtained from the motor's encoder (`getEncoderUnwrapped()`).

`refresh()`:
This method is used to update the state of the motor based on the difference between the current position and the desired position. It calculates the elapsed time (`dt`) since the last refresh.
The PID controller is used to calculate the control effort (`controlEffort`), which is then applied to the motor to adjust its position.

`setPosition(float position)`: Allows setting a new target position for the motor, thereby changing the system's state.

## Conclusion
The FeederPositionSubsystem class manages a feeder motor using PID algorithms to adjust and maintain the motor's position. It is designed to be responsive to changes in the desired position by making precise adjustments using the PID to control the motor's torque.