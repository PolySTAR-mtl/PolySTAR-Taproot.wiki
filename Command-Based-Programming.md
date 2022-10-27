_Disclaimer: The content of this page is pulled almost verbatim from [WPILib documentation](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html), with light edits, and the examples reworked to correspond to their Taproot equivalents._

# What Is “Command-Based” Programming?

Taproot supports a robot programming methodology called “command-based” programming. In general, “command-based” can refer both the general programming paradigm, and to the set of Taproot library resources included to facilitate it.

“Command-based” programming is an example of what is known as a [design pattern.](https://en.wikipedia.org/wiki/Design_pattern) It is a general way of organizing one’s robot code that is well-suited to a particular problem-space. It is not the only way to write a robot program, but it is a very effective one; command-based robot code tends to be clean, extensible, and (with some tricks) easy to re-use from year to year.

The command-based paradigm is also an example of what is known as [declarative](https://en.wikipedia.org/wiki/Declarative_programming) programming. In declarative programming, the emphasis is placed on what the program ought to do, rather than how the program ought to do it. Thus, the command-based libraries allow users to define desired robot behaviors while minimizing the amount of iteration-by-iteration robot logic that they must write. For example, in a command-based program, a user can specify that “the robot should perform an action when a button is pressed”:

```C++
HoldCommandMapping feedFeeder(drivers(), {&feederForward}, RemoteMapState(Remote::Switch::RIGHT_SWITCH, Remote::SwitchState::UP));
```

While this may look intimidating at first, let's break it down:

- `HoldCommandMapping` - Indicates that we want a "Hold" command mapping type, which activates the command when the indicated button is pressed, and ends it when the button is released.

- `&feederForward` - points towards the command that defines the action that should be done. 

- `RemoteMapState(Remote::Switch::RIGHT_SWITCH, Remote::SwitchState::UP))` - Indicates which button the command should be mapped to. In our case, the **right switch** of the remote being flipped **up**.

In other words, we are telling the robot ***"Move the feeder forward as long as the right switch is up"***.

In contrast, in an ordinary imperative program, the user would need to check the switch state every iteration, and perform the appropriate action based on the state of the switch.

```C++
if(rightSwitch.Get() == UP) {
  if(!pressed) {
    feeder.forward();
    pressed = true;
  }
} else {
  feeder.stop();
  pressed = false;
}
```
***

## Subsytems and Commands

![](https://docs.wpilib.org/en/stable/_images/subsystems-and-commands.drawio.svg)

The command-based pattern is based around two core abstractions: commands, and subsystems.

Subsystems are the basic unit of robot organization in the design-based paradigm. Subsystems [encapsulate](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) lower-level robot hardware (such as motor controllers, sensors, and/or pneumatic actuators), and define the interfaces through which that hardware can be accessed by the rest of the robot code. Subsystems allow users to “hide” the internal complexity of their actual hardware from the rest of their code - this both simplifies the rest of the robot code, and allows changes to the internal details of a subsystem without also changing the rest of the robot code. Subsystems implement the Subsystem interface.

Commands define high-level robot actions or behaviors that utilize the methods defined by the subsystems. A command is a simple state machine that is either initializing, executing, ending, or idle. Users write code specifying which action should be taken in each state. Simple commands can be composed into “command groups” to accomplish more-complicated tasks. Commands, including command groups, implement the Command interface.