Problems with original robot design:
     -flimsy structure where the wheels attached to the body, the combination of the bread board, arduino and batteries caused it to start to buckle under its own weight, forcing the wheels out at an angle and making them rub against the frame.
     -insecure taping that allowed certain pieces various amount of wiggle room, examples are the motors for the wheels shaking back and forth, the tape around the cardboard that held the, now removed, servo motor in place, as well as the mounting for the 9 volt battery.
     -placement of the photocells was practical but inadvisable due to the overhanging wires which may have thrown off their readings

Problems with original code:
     -inability to use function loops due to errors in the code
     -inefficient code that made the robot be constantly spinning
     -layout is muddled and hard to follow

Solutions:
     -The problems with the robot design were fixed by gluing several layers of cardboard together and generally enlarging the whole frame to better fit the Arduino and the bread board. The problems the the photocells were fixed by attaching wire extensions and the taping them to the wings between the breadboard and the motors.
     -The errors in the code were fixed by changing the layout which also fixed problems with reading it

Problems after start up:
     -after start up the robot ran shortly and then stopped, with the code repeating the commands for if it gets to close to an object and reversing, but only on the serial monitor, this tells me that a few things could be wrong:
     1. at least one of the batteries has died
     2. the distance sensor is not working correctly
     3. the wiring for one or both motors has stopped working
-after replacing the batteries the right motor started working as expected but the left one remained motionless, furthermore the right motor still only ran the reverse function of its code, this tells me that both the distance sensor and the motor need to be replaced
-after removing the left side motor and testing it directly on the battery it worked fine, meaning the the problem wasnt the motor itself but the connection to between the motor and the arduino, either in the h bridge or in the bread board itself, however the problem persisted 