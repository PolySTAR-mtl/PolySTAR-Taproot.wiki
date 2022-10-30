
# Code examples : Robot Control Files

## Introduction

A good starting point for understanding the PolySTAR codebase is the robot control files. 

Each type of robot (Sentry, Standard, and Hero) has its own control file, following the naming convention `ROBOTTYPE_control.cpp`. In this file, all the seperate components of command-based programming are assembled into a functional robot control system.

In it, we :
- Initialize the operator interface (the methods we use to read inputs from the remote)
- Initialize and register subsystems
- Initialize commands and associate them to the relevant subsystems
- Initialize command mappings and associate remote states to their corresponding commands

While the source code contains one such file for each robot type, they are not all used at once. Include guards ensure that only the code for the desired robot gets compiled at build time.

[Here is the full source code for a `standard_control.cpp` file](./Examples-standard-control-cpp.md). Below is a breakdown and analysis.

***

## Code breakdown

### **Preamble : Target robot include guards, file includes and namespaces**

The first and last line of the file is the [include guard](https://en.wikipedia.org/wiki/Include_guard). It ensures that this code only gets included if we are building for a standard (infantry) type robot.
```C++
#ifdef TARGET_STANDARD
/* ... */
#endif
```

Next up are the file includes, so that we have access to all the required classes and methods needed to properly define the robot.
```C++
// General control includes
#include "tap/control/command_mapper.hpp"
#include "tap/control/hold_command_mapping.hpp"
#include "control/drivers/drivers_singleton.hpp"
#include "control/drivers/drivers.hpp"
#include "control/safe_disconnect.hpp"

// Chassis includes
#include "subsystems/chassis/chassis_subsystem.hpp"
#include "subsystems/chassis/chassis_drive_command.hpp"
#include "subsystems/chassis/chassis_calibrate_IMU_command.hpp"

// Turret includes
#include "subsystems/turret/turret_subsystem.hpp"
#include "subsystems/turret/turret_manual_aim_command.hpp"
#include "subsystems/turret/turret_debug_command.hpp"

// Feeder includes
#include "subsystems/feeder/feeder_subsystem.hpp"
#include "subsystems/feeder/feeder_feed_command.hpp"
#include "subsystems/feeder/feeder_reverse_command.hpp"
```
The taproot framework makes heavy use of [namespaces](https://learn.microsoft.com/en-us/cpp/cpp/namespaces-cpp?view=msvc-170). In the spirit of consistency, the Polystar controls code does as well. We therefore use a series of `using` directives here to shorten names and help with readability.
```C++
using src::DoNotUse_getDrivers;
using src::control::RemoteSafeDisconnectFunction;
using tap::communication::serial::Remote;
using tap::control::CommandMapper;
using tap::control::HoldCommandMapping;
using tap::control::RemoteMapState;
```

### **Defining subsystems, commands and command mappings**
We first define the subsystems that the robot will use. In our case, a chassis, a turret and a feeder (note again the use of namespaces).
```C++
/* define subsystems --------------------------------------------------------*/
chassis::ChassisSubsystem theChassis(drivers());
turret::TurretSubsystem theTurret(drivers());
feeder::FeederSubsystem theFeeder(drivers());
```
We then define the commands we will be using. Notice that each command takes as a parameter the subsystem it uses.
```C++
/* define commands ----------------------------------------------------------*/
chassis::ChassisDriveCommand chassisDrive(&theChassis, drivers());
chassis::ChassisCalibrateImuCommand chassisImuCalibrate(&theChassis, drivers());
turret::TurretManualAimCommand turretManualAim(&theTurret, drivers());
turret::TurretDebugCommand turretDebug(&theTurret, drivers());
feeder::FeederFeedCommand feederForward(&theFeeder, drivers());
feeder::FeederReverseCommand feederReverse(&theFeeder, drivers());
```
Next up, the remote safe-disconnect function. This function allows the command scheduler to detect if connection to the remote is lost. If connection is lost, the scheduler automatically ends all running commands and stops new commands from being added until connection is reestablished. This prevents the robot going out of control while no longer receiving inputs from the pilot.
```C++
/* safe disconnect function -------------------------------------------------*/
RemoteSafeDisconnectFunction remoteSafeDisconnectFunction(drivers());
```
Finally, we define the [command mappings](https://aruw.gitlab.io/controls/taproot/api/classtap_1_1control_1_1_command_mapping.html). These allow us to associate command to remote states (for example, a switch being in a certain position). In this case, the right switch is mapped to control the direction of the feeder based on its position, and flipping up the left switch sends a debug message over UART.

Command mappings take as parameters the command to be mapped, and the remote state to map it to.
```C++
/* define command mappings --------------------------------------------------*/
HoldCommandMapping feedFeeder(drivers(), {&feederForward}, RemoteMapState(Remote::Switch::RIGHT_SWITCH, Remote::SwitchState::UP));
HoldCommandMapping reverseFeeder(drivers(), {&feederReverse}, RemoteMapState(Remote::Switch::RIGHT_SWITCH, Remote::SwitchState::DOWN));
HoldCommandMapping debugTurret(drivers(), {&turretDebug}, RemoteMapState(Remote::Switch::LEFT_SWITCH, Remote::SwitchState::UP));
```
### **Putting it all together**
Now that all the required elements have been gathered up, the robot initialization routine can be assembled.

All subsystems need to be registered before they can be interacted with by the command scheduler:
```C++
/* register subsystems here -------------------------------------------------*/
void registerStandardSubsystems(src::Drivers *drivers) {
    drivers->commandScheduler.registerSubsystem(&theChassis);
    drivers->commandScheduler.registerSubsystem(&theTurret);
    drivers->commandScheduler.registerSubsystem(&theFeeder);
}
```
We then initialize each subsytem:
```C++
/* initialize subsystems ----------------------------------------------------*/
void initializeSubsystems() {
    theChassis.initialize();
    theTurret.initialize();
    theFeeder.initialize();
}
```
And set default commands for relevant subsystems. Default commands are automatically scheduled when the subsystem has no command currently running. In the case of the chassis and turret, this means that the inputs from the joysticks are read continuously to enable movement.
```C++
/* set any default commands to subsystems here ------------------------------*/
void setDefaultStandardCommands(src::Drivers *) {
    theChassis.setDefaultCommand(&chassisDrive);
    theTurret.setDefaultCommand(&turretManualAim);
}
```
We then schedule any starting commands. These commands are run once at startup of the robot. In our case, we want to calibrate the robot's IMU before the pilot is able to send movement commands.
```C++
/* add any starting commands to the scheduler here --------------------------*/
void startStandardCommands(src::Drivers *drivers) {
    drivers->commandScheduler.addCommand(&chassisImuCalibrate);
}
```
Just like with subsystems, command mappings won't work unless they are registered with the command scheduler first.
```C++
/* register io mappings here ------------------------------------------------*/
void registerStandardIoMappings(src::Drivers *drivers) {  
   drivers->commandMapper.addMap(&feedFeeder);
   drivers->commandMapper.addMap(&reverseFeeder);
   drivers->commandMapper.addMap(&debugTurret);
}
```
Finally, everything is gathered into the `initSubsystemCommands` function. This is the function that gets called in the `main()` function upon robot startup, and it must be present in every robot control file.
```C++
void initSubsystemCommands(src::Drivers *drivers)
{
    drivers->commandScheduler.setSafeDisconnectFunction(&remoteSafeDisconnectFunction);
    initializeSubsystems();
    registerStandardSubsystems(drivers);
    setDefaultStandardCommands(drivers);
    startStandardCommands(drivers);
    registerStandardIoMappings(drivers);
}
```

