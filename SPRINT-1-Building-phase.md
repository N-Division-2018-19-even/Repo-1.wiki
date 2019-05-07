##sub system name
### storage of sorted bangles
## Fabrication plans

Part|off-the shelf /custom made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
-|-|-|-|-|
1|-|plywood|drilling|2 min|
2|-|foam sheet|drilling and cutting|5 min|
3|-|acrylic sheet|laser cutting|30 min|
4|-|pipe rods|creating hole using lathe machine|10 min|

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