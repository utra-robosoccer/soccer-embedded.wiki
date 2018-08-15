Use cases describe the services that the higher-level systems expect the embedded systems to provide.

Each use case consists of 3 things:
1. A **title** which describes the goal of the encounter.
2. An **actor** who is the _external entity_ (or in our case, the higher-level system) initiating the encounter
3. The **scenario** which describes how the user's goal is accomplished by using our system

# Update goal pose of robot
**Actor**: Controls

**Scenario**:
1. Control systems decide which position each motor needs to be at for this time step
2. Control systems send this information to the high-level software systems which manage the PC-MCU communication link
3. The high-level software systems transmit the movement command to the MCU
4. The MCU receives the movement command along with data representing new angles for each motor
5. The MCU sends commands to each motor specifying their goal positions

**Precondition**
Supposing the embedded software takes N units of time to execute a command to move the motors, then at least N units of time have passed since the last command to move the motors.

# Get sensor data
**Actor**: Controls

**Scenario**:
1. Control systems need to know the position of each motor at the current time step (i.e. robot's pose), or the acceleration along each axis, or the velocity along each axis, or the pressure at a point on a foot
2. Control systems send a request for this information to the high-level software systems which manage the PC-MCU communication link
3. The high-level software systems transmit the data transfer command to the MCU
4. The MCU receives the command
5. The MCU reads transmits _fresh_ sensor data to the PC, where _fresh_ is as defined in the [Requirements](https://github.com/utra-robosoccer/soccer-embedded/wiki/Requirements) document