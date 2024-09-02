# DoubleFeederAutoFeedTestCommand
The DoubleFeederAutoFeedTestCommand class inherits from tap::control::Command and is used to test the automatic feeding operation of a double feeder system. This class uses a double feeder subsystem (DoubleFeederSubsystem) and drivers (drivers) to control and test the automatic feeding behavior.

Class Declaration
Below is an excerpt from the header file (double_feeder_auto_feed_test_command.hpp) showing the class declaration:

```cpp
namespace control
{
namespace feeder
{
class DoubleAutoFeedTestCommand : public tap::control::Command
{
public:
    /**
     * Initializes the command with the passed-in FeederSubsystem. Must not be nullptr.
     *
     * @param[in] feeder a pointer to the feeder to be passed in that this command will control.
     * @param[in] drivers a pointer to the drivers needed for the command.
     */
    DoubleAutoFeedTestCommand(feeder::DoubleFeederSubsystem *const feeder, src::Drivers *drivers);
    
    void initialize() override;
    void execute() override;
    bool isFinished() override;

private:
    feeder::DoubleFeederSubsystem *const feeder;
    src::Drivers *drivers;
};
} // namespace feeder
} // namespace control
```
Analysis
**Inheritance:** DoubleAutoFeedTestCommand inherits from tap::control::Command, indicating that it is a command that can be used within the control system to perform tests on the feeder subsystem.

**Constructor:** The constructor takes two parameters:

`feeder::DoubleFeederSubsystem *const feeder`: A constant pointer to the double feeder subsystem.
`src::Drivers *drivers: A pointer to the drivers needed for the command.
Public Methods:

`initialize()`: Prepares the initial state needed to execute the auto-feed test.
`execute()`: Contains the logic for the test that is executed each time it is called.
`isFinished()`: Returns a boolean indicating if the test is complete.
Private Attributes:

`feeder`: Stores a pointer to the double feeder subsystem.\
`drivers`: Stores a pointer to the drivers used.
## Class Implementation
Below is an excerpt from the source file (double_feeder_auto_feed_test_command.cpp) showing the implementation of the methods:

```cpp
Copier le code
DoubleAutoFeedTestCommand::DoubleAutoFeedTestCommand(
    feeder::DoubleFeederSubsystem *const feeder,
    src::Drivers *drivers)
    : feeder(feeder),
      drivers(drivers)
{
    if (feeder == nullptr)
    {
        reportError("Feeder subsystem cannot be nullptr.");
    }
}

void DoubleAutoFeedTestCommand::initialize()
{
    // Initialization logic for testing the auto-feed system
}

void DoubleAutoFeedTestCommand::execute()
{
    // Execution logic to perform the auto-feed test
}

bool DoubleAutoFeedTestCommand::isFinished()
{
    // Determine if the auto-feed test is complete
    return false;
}
```
## Analysis
**Constructor:** The constructor checks that the feeder subsystem pointer is not nullptr and initializes the feeder and drivers members. If there is an issue, it reports an error.

`initialize()`: Sets up the initial conditions necessary to perform the auto-feed test, such as initializing motors or sensors.

`execute()`: Contains the main logic to perform the auto-feed test using the drivers (drivers) and the double feeder subsystem.

`isFinished()`: Checks if the test is complete. In this excerpt, the method always returns false, meaning the test continues to execute.

## Conclusion
The `DoubleFeederAutoFeedTestCommand` class is designed to test the automatic feeding process of a double feeder system. It extends the `tap::control::Command` class, leveraging the double feeder subsystem and drivers to simulate and verify the behavior of the automatic feeding process.