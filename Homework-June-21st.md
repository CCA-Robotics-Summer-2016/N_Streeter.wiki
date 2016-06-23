Continued from home work june 19th:

     -The problem with the right side motor were eventually resolved by switching two wires, specifically the main power wire and one of the motor output wires, which has been mislabeled in the code

     -However more problems persisted after the motor was made to work, this time the problem was software rather than hardware, the code is set up to read the distance to the objects in front of it and then based of that initial reading decide what to do, either go forward reading both the distance and the level of light in the room as it goes forward and move towards the brightest light, or if it is to close to an object reverse, turn to the side and then do the former command of read distance and light

     -the problem was that instead of choosing what command to follow based off of the readings it got from its sensors the robot would run the entire code, both the command for if it had enough distance in front of it and the one for if it did not, and would end up constantly running into objects and then just continually try to go forwards like nothing was in its way.

     -the source of the problem was one of two things, either the ultrasonic sensor was broke, or not functioning due to some unknown error, or both the ultrasonic and the photocells were broken or not functioning
     -a some quick additions to the code in the form of print lines allowed tests to be preformed on both sensors and the results quickly resolved that the photocells were working fine and the problem was based in the ultrasonic sensor array 
     -the source of this problem could have been in one of two places, either the hardware was broken or the code was incomplete or incorrect in some way, but after trying out several other ultrasonic sensors on the same software and receiving the same results it became clear that the problem was with the code
     -the solution turned out to be two missing sections of code, the first a line from the array in the loop that runs the ultrasonic sensor and calculates the distance to the next object and two commands activate the trig and echo pins in the setup
     