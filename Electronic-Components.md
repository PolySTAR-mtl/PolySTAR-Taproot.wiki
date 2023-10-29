**Links to datasheets and relevant screenshots where appropriate**

- M3508
  - Chassis motors
  - ESC : C620
    - CAN bus
    - Feedback: 
      - RPM
      - Position (Less accurate because of gearing, also no absolute position over power cycles)
      - Actual torque current
      - Motor Temperature
  - Geared motor

- GM6020
  - Turret motors
  - Built-in ESC
    - CAN bus
    - Feedback: 
      - Position (Reasonable accurate, and absolute position over power cycles)
      - RPM
      - Actual torque current
      - Motor Temperature

- M2006
  - Feeder motor
  - ESC : C610
    - CAN bus
    - Feedback: 
      - RPM
      - Position
      - Actual torque current
  - Geared motor

- Snail
  - Flywheel motors
  - ESC : C615
    - PWM
    - No feedback

- Difference between CAN and PWM

- M3506 and M2006 are geared so position feedback is inaccurate
  - Confirm that is the case

**Look at datasheets for C610, C615, and C620 to see what information can be returned through CAN bus**

- Explain the nature of can
  - Star configuration
  - H and L wires
  - Everything is in parallel

- Explain the nature of PWM

- Explain the "Working chain" for the motors
  - Motor is the output
    - But to control a BLDC you need to send appropriate current to the right phases at the right time
  - This is done by the ESC
    - Sends current to the motor
    - Receives feedback from the motor to determine timing
    - Communicates with the microcontroller to receive commands
      - Via PWM or CAN bus
    - PWM is one way, CAN is bidirectional and so allows the microcontroller to receive feedback from the ESC
  - The microcontroller sends commands to the ESC
    - Via PWM or CAN bus
  - Microcontroller can also receive feedback from the ESCs via CAN bus
    - This is how the microcontroller can know the RPM, position, etc. of the motor for control purposes
  - Microcontroller uses inputs from user and feedback from motors to determine what commands to send to the ESCs

- How to interact with the motors
  - M3508, M2006 and GM6020 are all controlled via Taproot's `DJIMotor` class
    - Link to documentation for `DJIMotor` class : [Class DjiMotor - Taproot Documentation](https://aruw.gitlab.io/controls/taproot/api/classtap_1_1motor_1_1_dji_motor.html)
  - Snail are controlled via custom `SnailMotor` class

- Changing the motor direction
  - DJI Motors : By setting the `isInverted` flag to true in the constructor
  - Snail Motors : Physically switching two of the wires from motor to ESC
    - Therefore for Snail motors we have pairs wired in each direction and labeled as such for convenience, especially since flywheel motors only turn in one direction

- Setting motor IDs
  - DJI Motors
    - In the code
      - Particularity of the GM6020 (+2 to ID set on motor)
    - On the motors
      - With references to datasheets
      - GM6020 : DIP switches
      - M2006 : button presses
      - M3508 : button presses or easy set (?)  method
  - Snail motors
    - No ID to set, just PWM output pin and then plug in physically to that pin

- Lead in to page about the different controllers
  - Taproot Smooth PID
  - Turret Yaw Controller
  - Turret Pitch Controller
  - Feeder controller
    - Added complexity of jam detection and clearing capability
  - Tuning the controllers

- Other page about the referee system
  - What the components measure, excerpts of the related rules
  - How to wire the various things
  - Communicating with the referee system