## sub system name
### storage of sorted bangles
## Fabrication plans

Part|off-the shelf /custom made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
-|-|-|-|-|
1|-|plywood|drilling|2 min|
2|-|foam sheet|drilling and cutting|5 min|
3|-|acrylic sheet|laser cutting|30 min|
4|-|pipe rods|creating hole using lathe machine|10 min|

## Interaction aspect details
### Sub Systems 1
||Sub System 2|
|-|-|
Energy Interaction|1
Data Interaction|1
Material Interaction|1
Spatial Interaction|1

### Explanation:
The bangles sorted based on the sizes are then passed to next subsystem where the bangles are sorted according to their 
colors and stored. Hence there will be material interaction between two subsystems. The two subsystems are physically attached.And according to the data provided to the storing and  size sorting system the materials are used to work further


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
## Built subsystem photo
![](https://user-images.githubusercontent.com/46945742/57350402-910d6100-717b-11e9-83c1-61b7e326d944.jpg)