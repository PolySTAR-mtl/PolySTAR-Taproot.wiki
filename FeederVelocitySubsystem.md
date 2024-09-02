# FeederVelocitySubsystem
The FeederVelocitySubsystem class inherits from tap::control::Subsystem and is used to control the speed of a feeder motor using PID (Proportional-Integral-Derivative) controllers. This subsystem allows setting and maintaining a target speed for the feeder.

Class Declaration
Below is an excerpt from the header file (`feeder_velocity_subsystem.hpp`) showing the class declaration:

```cpp
namespace control
{
namespace feeder
{
/**
 * A basic Subsystem for interacting with a feeder.
 */
class FeederVelocitySubsystem : public tap::control::Subsystem
{
public:
    /**
     * Constructs a new FeederSubsystem with default parameters specific to this project.
     */
    FeederVelocitySubsystem();
    void initialize() override;
    void refresh() override;
    void setTargetRpm(float targetRpm);
    float getCurrentRpm() const;

private:
    tap::motor::DjiMotor feederMotor;
    float feederDesiredRpm;
    modm::Pid<float> feederPid;
};
} // namespace feeder
} // namespace control
```

## Analysis
**Inheritance:** FeederVelocitySubsystem inherits from `tap::control::Subsystem`, indicating that it is part of a larger control system, likely for managing robots or mechanical systems.

**Constructor:** The constructor initializes the subsystem with default parameters specific to this project.

**Public Methods:**

`initialize()`: Prepares the feeder motor for use.

`refresh()`: Updates the state of the subsystem using a PID controller to adjust the motor's speed.

`setTargetRpm(float targetRpm)`: Sets the target speed in revolutions per minute (RPM) for the feeder motor.

`getCurrentRpm() const`: Returns the current speed of the feeder motor.


**Private Attributes:**

`feederMotor`: An object representing the feeder motor of type `tap::motor::DjiMotor`.

`feederDesiredRpm`: A float variable storing the desired RPM.

`feederPid`: A PID controller (`modm::Pid<float>`) used to adjust and maintain the motor's speed.

## Class Implementation
Below is an excerpt from the source file (`feeder_velocity_subsystem.cpp`) showing the implementation of the methods:

```cpp
void FeederVelocitySubsystem::initialize()
{
    feederMotor.initialize();
}

void FeederVelocitySubsystem::refresh() {
    updateRpmPid(&feederPid, &feederMotor, feederDesiredRpm);
}

void FeederVelocitySubsystem::setTargetRpm(float targetRpm) {
    feederDesiredRpm = targetRpm;
}

float FeederVelocitySubsystem::getCurrentRpm() const {
    return feederMotor.getEncoderUnwrapped(); // Example function to get current RPM
}
```

## Analysis
`initialize()`: Initializes the feeder motor by calling its `initialize()` method, preparing it for subsequent operations.

`refresh()`: Updates the state of the motor using the PID controller (`feederPid`). This method adjusts the motor speed to reach the desired RPM (`feederDesiredRpm`) by calling `updateRpmPid()`.

`setTargetRpm(float targetRpm)`: Sets a new target speed for the feeder motor. This method updates the feederDesiredRpm variable.

`getCurrentRpm() const`: Returns the current speed of the motor using a method from the feeder motor (`getEncoderUnwrapped()`).

## Conclusion
The FeederVelocitySubsystem class manages a feeder motor using PID control algorithms to adjust and maintain the motor's speed. It is designed to be responsive to changes in desired speed, making precise adjustments using the PID controller to control the motor torque.