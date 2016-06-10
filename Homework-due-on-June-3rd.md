1. Things learned from last class
   -Multimeters are devices used to measure the voltage, continuity, etc in electrical circuitry and electrical devices, and as such are invaluable to the circuit building process
   -the 'Fade' function in Arduino is a section of code that will slowly decrease the amount of electricity going to a circuit, for example an led programed to 'fade' will start at a bright light level then will fade to black as slowly or quickly as it is told to. the application of this function could be useful to anyone who wants to create a more graceful or organic look to their work.

2. Questions about material from last class
   -Could a multimeter be hooked up to an analog read port on an Arduino and be made to give electrical measurements in the same way that photocells are used to give light measurements?
   -is it possible to have Arduino respond to command lines from a mac or windows machine?

3. Things to learn about
   How to measure and calculate power necessary for a project
   Incorporating wireless radio or digital control

4. Motor Assembly
   H-bridge broke power pin upon temporary removal from breadboard, needs to be replaced
   Upon first test run left side motor ran in reverse during both the forward and reverse commands, after trying reversing both the assignments for the wire in the code, changing the wires themselves and even changing their pins the motor finally started working correctly after changing the assignments for both lw1 and lw2 to HIGH
     
   CODE FOR LEFT MOTOR:
 //basics for left side of the bot
const int lsc = 6; // PWM pin for speed control
const int lw1 = 2;
const int lw2 = 4;

 //basics for right side of bot
const int rsc=9;
const int rw1=8;
const int rw2=7;
 
void setup () {
  {
  pinMode (lsc, OUTPUT);
  pinMode(lw1, OUTPUT);
  pinMode(lw2, OUTPUT);
  Serial.begin(9600);
  }
{
  pinMode (rsc, OUTPUT);
  pinMode(rw1, OUTPUT);
  pinMode(rw2, OUTPUT);
  Serial.begin(9600);
  }
}

void loop () {
  Serial.print("top speed");
  digitalWrite (lw1, HIGH);
  digitalWrite(lw2, HIGH);
  digitalWrite(lsc, HIGH);
  delay(2000);

  Serial.print("turn off");
  digitalWrite(lsc, LOW);
  delay (2000);

  Serial.print("half speed reverse");
  digitalWrite (lw1, LOW);
  digitalWrite (lw2, HIGH);
  analogWrite (lsc, 130);
  delay (2000);
}

the addition of the right motor went off without a hitch, although programing of the left motor continues to be an issue, as it will not move in a forwards direction, I will either inquire further in the lab or soder some more cables onto a spare i have from a previous class.

CODE FOR BOTH MOTORS:
 //basics for left side of the bot
const int lsc = 6; // PWM pin for speed control
const int lw1 = 2;
const int lw2 = 4;

 //basics for right side of bot
const int rsc=9;
const int rw1=7;
const int rw2=8;

void setup () {
  {
  pinMode (lsc, OUTPUT);
  pinMode(lw1, OUTPUT);
  pinMode(lw2, OUTPUT);
  Serial.begin(9600);
  }
{
  pinMode (rsc, OUTPUT);
  pinMode(rw1, OUTPUT);
  pinMode(rw2, OUTPUT);
  Serial.begin(9600);
  }
  
}

void loop () {
{
  Serial.print("top speed");
  digitalWrite (lw1, HIGH);
  digitalWrite(lw2, LOW);
  analogWrite(lsc, 200);

  digitalWrite (rw1, HIGH);
  digitalWrite(rw2, LOW);
  analogWrite(rsc, 200);
  delay(5000);
}
{
  Serial.print("turn off");
  digitalWrite(lsc, LOW);


  digitalWrite(rsc, LOW);
  delay (2000);
}
{
  Serial.print("half speed reverse");
  digitalWrite (lw1, LOW);
  digitalWrite (lw2, HIGH);
  analogWrite (lsc, 130);


  digitalWrite (rw1, LOW);
  digitalWrite (rw2, HIGH);
  analogWrite (rsc, 130);
  delay (2000);
}
}


