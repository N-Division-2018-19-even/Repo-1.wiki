##sub system name
### storage of sorted bangles
## Fabrication plans
cutting of foam sheet
Acrylic sheet cutting
## Interaction aspect details

## Program
void setup()
{  
pinMode(13,OUTPUT);
pinMode(12,OUTPUT);
}

void loop()
{
digitalWrite(13,HIGH);
digitalWrite(12,LOW);
delay(1000);

 digitalWrite(13,LOW);
digitalWrite(12,HIGH);
delay(1000);
}