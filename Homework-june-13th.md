-Uploading code went smoothly after a few errors in the code, nothing serious, just a few forgotten semi-colons, although I am still unable to use functions as all attempts end up in the error message 'too many arguments to function' writing the code out the long way works but is an annoying way to make the project work

-first major problem: the robot will only obey the last 'if' statement, the one that makes it reverse if there is less than 50 cm in front of it then turn left
     -after reformatting the if statements into one large statement with several 'else if' components the problem seems to be fixed, however it is hard to tell because one of the wheels is sticking on the axis
-second problem: the robot now reads the distance in front of it then continually spins in a circle, after looking at the code to see if some of the command were entered wrong, such as robot forward accidentally entered as robot left, and found there was none, however on the next test i noticed that the left wheel was not running the way it was supposed to and I theorized that the wires were inserted in the reverse of what they were supposed to be, sure enough that was the problem and the robot ran perfectly after reversing the wires
    -problems aside the code is exceedingly long without the ability to use function controls, help with this is necessary

CODE:
 //basics for left side of the bot
const int lsc = 6; // PWM pin for speed control
const int lw1 = 2;
const int lw2 = 4;

 //basics for right side of bot
const int rsc=9;
const int rw1=7;
const int rw2=8;

//light sensors
const int lldr = A0;
const int rldr = A1;

//ultrasonic
const int trig=11;
const int echo=10;

//speed
int gogo=200;


void setup () {
  pinMode (lsc, OUTPUT);
  pinMode(lw1, OUTPUT);
  pinMode(lw2, OUTPUT);

  pinMode (rsc, OUTPUT);
  pinMode(rw1, OUTPUT);
  pinMode(rw2, OUTPUT);
  Serial.begin(9600);
  analogWrite (lsc, 200);
  analogWrite (rsc, 200);
}

void loop () {

 long duration, distance;
  digitalWrite(trig, LOW); 
  delayMicroseconds(2);
  digitalWrite(trig, HIGH);
  delayMicroseconds(10); 
  digitalWrite(trig, LOW);
  duration = pulseIn(echo, HIGH);
  distance = (duration/2) / 29.1;  
 
 if( distance>=50){
    analogRead(lldr);
    analogRead(rldr);
  }
else if (analogRead(lldr)>analogRead(rldr)) {
       //left for
  digitalWrite(lw1,LOW);
  digitalWrite(lw2,HIGH);
  //right for
  digitalWrite(rw1,HIGH);
  digitalWrite(rw2,LOW);
  delay(1000);
   //left for
digitalWrite(lw1,HIGH);
digitalWrite(lw2,LOW);
//right for
digitalWrite(rw1,HIGH);
digitalWrite(rw2,LOW);
delay(3000);
    }
    else if (analogRead(lldr)<analogRead(rldr)){
         //left for
  digitalWrite(lw1,HIGH);
  digitalWrite(lw2,LOW);
  //right rev
  digitalWrite(rw1,LOW);
  digitalWrite(rw2,HIGH);
  delay(1000);
   //left for
digitalWrite(lw1,HIGH);
digitalWrite(lw2,LOW);
//right for
digitalWrite(rw1,HIGH);
digitalWrite(rw2,LOW);
delay(3000);
    }
else{
  //left rev
digitalWrite(lw1,LOW);
digitalWrite(lw2,HIGH);
//right rev
digitalWrite(rw1,LOW);
digitalWrite(rw2,HIGH); 
 delay(1000);
  //left rev
  digitalWrite(lw1,LOW);
  digitalWrite(lw2,HIGH);
  //right for
  digitalWrite(rw1,HIGH);
  digitalWrite(rw2,LOW);

  delay(3000);
 }
  }
 