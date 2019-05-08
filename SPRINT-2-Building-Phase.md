## subsystem name
### sorting of bangles (based on color and size)
## Fabrication plan

Part|off-the shelf /custom made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
-|-|-|-|-|
1|-|wood|cutting|5 min|
2|-|foam sheet|cutting|3 min|
3|-|pvc pipe|cutting|2 min|
# Interaction aspect details
### Sub Systems 2
||Sub System 1|
|-|-|
Energy Interaction|1
Data Interaction|1
Material Interaction|1
Spatial Interaction|1

### Explanation:
The bangles sorted based on the sizes are then passed to next subsystem where the bangles are sorted according to their 
colors and stored. Hence there will be material interaction between two subsystems. The two subsystems are physically attached.And according to the data provided to the storing and  size sorting system the materials are used to work further

# Program
#define S0 2
#define S1 3
#define S2 4
#define S3 5
#define sensorOut 6
int frequency1= 0;
int frequency2= 0;
int frequency3= 0;
const int trigPin = 8;
const int echoPin = 9;
// defines variables
long duration;
int distance;
#include <Servo.h>

Servo myservo1;
Servo myservo2;
Servo myservo3; 
// create servo object to control a servo
// twelve servo objects can be created on most boards

int pos = 0; 
void setup() {
  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(S3, OUTPUT);
  pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
pinMode(echoPin, INPUT); // Sets the echoPin as an Input
    myservo1.attach(10);
     myservo2.attach(11);
     myservo3.attach(12);
     myservo1.write(0);
     myservo2.write(0);
     myservo3.write(180);
   // attaches the servo on pin 9 to the servo object
  pinMode(sensorOut, INPUT);
  
  // Setting frequency-scaling to 20%
  digitalWrite(S0,HIGH);
  digitalWrite(S1,LOW);
  pinMode(13,OUTPUT);
pinMode(32,OUTPUT);
pinMode(34,OUTPUT);
pinMode(36,OUTPUT);
  
  Serial.begin(9600);
}
void loop() {
  // Setting red filtered photodiodes to be read
  digitalWrite(S2,LOW);
  digitalWrite(S3,LOW);
  digitalWrite(13,LOW);
digitalWrite(32,HIGH);
digitalWrite(34,LOW);
digitalWrite(36,HIGH);
  // Reading the output frequency
  frequency1= pulseIn(sensorOut, LOW);
  // Printing the value on the serial monitor
  Serial.print("R= ");//printing name
  Serial.print(frequency1);//printing RED color frequency
  Serial.print("  ");
  delay(100);
  // Setting Green filtered photodiodes to be read
  digitalWrite(S2,HIGH);
  digitalWrite(S3,HIGH);
  // Reading the output frequency
  frequency2 = pulseIn(sensorOut, LOW);
  // Printing the value on the serial monitor
  Serial.print("G= ");//printing name
  Serial.print(frequency2);//printing RED color frequency
  Serial.print("  ");
  delay(100);
  // Setting Blue filtered photodiodes to be read
  digitalWrite(S2,LOW);
  digitalWrite(S3,HIGH);
  // Reading the output frequency
  frequency3 = pulseIn(sensorOut, LOW);
  // Printing the value on the serial monitor
  Serial.print("B= ");//printing name
  Serial.print(frequency3);//printing RED color frequency
  Serial.println("  ");
  delay(100);
  digitalWrite(trigPin, LOW);
delayMicroseconds(2);
// Sets the trigPin on HIGH state for 10 micro seconds
digitalWrite(trigPin, HIGH);
delayMicroseconds(100);
digitalWrite(trigPin, LOW);
// Reads the echoPin, returns the sound wave travel time in microseconds
duration = pulseIn(echoPin, HIGH);
// Calculating the distance
distance= duration*0.034/2;
// Prints the distance on the Serial Monitor
Serial.print("Distance: ");
Serial.println(distance);
 if((frequency1 >= 21) && (frequency1 <= 26) && (frequency2 >= 30) && (frequency2 <= 37) && (frequency3 >= 26) && (frequency3 <= 31) && (distance >=2))
    {
   for (pos = 0; pos <= 90;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos+1;
    myservo3.write(pos);              // tell servo to go to position in variable 'pos'
    delay(10);
   }    
    for (pos = 90; pos >= 0;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos-1;
    myservo3.write(pos);              // tell servo to go to position in variable 'pos'
    delay(100);
    // waits 15ms for the servo to reach the position//-------------------------------------------//
  }}
  
   if((frequency1 >= 25) && (frequency1 <= 30)  && (frequency2 >= 32)  && (frequency2 <= 42) && (frequency3 >= 25) && (frequency3 <= 32) && (distance <=2))
  {
   for (pos = 0; pos <= 45;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos+1;
    myservo2.write(pos);              // tell servo to go to position in variable 'pos'
    delay(10);
   }    
    for (pos = 45; pos >= 0;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos-1;
    myservo2.write(pos);              // tell servo to go to position in variable 'pos'
    delay(200);
    // waits 15ms for the servo to reach the position
  }}
    if((frequency1 >= 25) && (frequency1 <= 30)  && (frequency2 >= 32)  && (frequency2 <= 42) && (frequency3 >= 25) && (frequency3 <= 32) && (distance >=2))
  {
   for (pos = 0; pos <= 135;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos+1;
    myservo2.write(pos);              // tell servo to go to position in variable 'pos'
    delay(10);
   }    
    for (pos = 135; pos >= 0;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos-1;
    myservo2.write(pos);              // tell servo to go to position in variable 'pos'
    delay(100);
    // waits 15ms for the servo to reach the position//--------------------------------------------------------//
  }}
    if((frequency1 >= 17) && (frequency1 <= 23) && (frequency2 >= 25) && (frequency2 <= 35) && (frequency3 >= 21) && (frequency3 <= 27) && (distance <=2))
  {
   for (pos = 0; pos <= 45;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos+1;
    myservo1.write(pos);              // tell servo to go to position in variable 'pos'
    delay(10);
   }    
    for (pos = 45; pos >= 0;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos-1;
    myservo1.write(pos);              // tell servo to go to position in variable 'pos'
    delay(100);
    // waits 15ms for the servo to reach the position
  }}
     if((frequency1 >= 17) && (frequency1 <= 23) && (frequency2 >= 25) && (frequency2 <= 35) && (frequency3 >= 21) && (frequency3 <= 27) && (distance >=2))
  {
   for (pos = 0; pos <= 45;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos+1;
    myservo1.write(pos);              // tell servo to go to position in variable 'pos'
    delay(10);
   }    
    for (pos = 45; pos >= 0;) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    pos=pos-1;
    myservo1.write(pos);              // tell servo to go to position in variable 'pos'//----------------------------------//
    delay(100);//
    // waits 15ms for the servo to reach the position
  }}
  }

## built subsystem photo

![](https://user-images.githubusercontent.com/46945742/57349914-99fd3300-7179-11e9-9a94-7940aa248eae.jpg)











