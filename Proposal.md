# Pinball Plunger and Flipper Automation

## Goal
Automate the Plunger and Flippers so the pinball machine player can activate each of those components with a button. To achieve this I will investigate the current state of the plunger and flippers. I will then determine if I can utilize any of the current mechanisms before deciding which approach I want to take to automate the components.

## Potential Approaches
### Plunger
Regardless of the current plunger's mechanism the best approach to automate it will probably involve an electromagnet in the form of a solenoid. I will have to do the math to determine what voltage is required to properly shoot the ball. Regardless I plan to use a Uxcell solenoid with a 3d printed housing to hold the ball in place. 

### Flippers
The simplest approach for the flippers will probably depend on the current mechanism. The first potential approach is to connect a solenoid to the current mechanism which already turns linear motion into rotation. It will be difficult to find a solenoid with the proper travel however if one exists then attaching it to the current mechanism should be simple. The second approach would involve 3d printing a custom mechanism to turn linear motion into rotation. This approach is more customizable and will allow a wider range of solenoids to work. The third and most likely approach is to use a servo and a 3d printed control arm on the flipper. This is similar to how an aileron is controlled on an RC plane. The majority of servos have the strength but not the speed to flick the ball across the playfield. By using a custom control arm I will be able to change the speed of the flipper.

## Additional Factors
The important thing to consider when designing both of these systems will be how they interact with other features from my pinball group. Specifically how the ball is automatically loaded into the plunger(Yuxuan Deng), the servo at the end of the plunger (Ethan Barnes), and how to mount and fit all of my systems in the bottom of the pinball machine without taking up too much space. The goal when mounting each of these systems will be to increase integrity. I plan on 3d printing mounts for each of these systems that will have a surface area large enough to be glued to the inside of the box.