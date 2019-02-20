# Conceptual Design

Design 1:

![](https://user-images.githubusercontent.com/46955745/52834106-18f84780-3106-11e9-93b8-7975ff7169c1.jpeg)


Design 2:

![](https://user-images.githubusercontent.com/46955745/52834201-a176e800-3106-11e9-875b-fbebeb150e26.jpeg)

Design 3:

![](https://user-images.githubusercontent.com/46955745/52834251-e438c000-3106-11e9-85a6-ea5d7b3e2ab6.jpeg)

Design 4:


![design 1:](https://user-images.githubusercontent.com/46945742/52800755-6ba01800-30a2-11e9-90cb-7f83df13018a.jpg)


# The identified and prioritized objectives
1. Sort 
2. Automatic
3. Affordable
4. Portability
5. Use of standard parts

# Weightage for the stated objectives

|Objectives|Weightage|
|-|-|
Sort|9
Automatic|8
Affordable|6
Portability|6
Use of standard parts|5

# PUGH Chart

|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|-|-|-|-|-|-|
Sort|9|-|D|++|+
Automatic|8|--|D|++|+
Affordable|6|+|D|-|0
Portability|6|-|D|0|+
Use of standard parts|5|+|D|0|-
+score|0|11|0|34|23
-score|0|-31|0|-6|-5
Total|0|-20|0|28|18

### The Best concept selected is Design 3

# Justification

|Design idea no|objective|score given|justification|
|-|-|-|-|
1|sort|-|

# Glass box representation

![](https://user-images.githubusercontent.com/46945742/53075719-e12d3d80-3513-11e9-913c-fcae3cedf68c.jpg)



# Identified Sub System list is :
|SI.No|Sub System name|
|-|-|
1|Loading sub system
2|Processing(sorting) system
3|Dispensing sub system


## Interaction details:
### Material Interaction: Solids,Liquids and Gases that from one subsystem to next.
### Energy Interaction: Energies that must be transmitted or shielded between sub systems.
### Data Interaction: Signals(tactile,acoustic,electrical,visual,etc.)that must be processed from one sub system to the next.
### Spatial Interaction:Geometrical dimensions, degrees of freedom,tolerances and constraints that must be maintained between the sub systems.

### Sub Systems 1
||Sub System 2|Sub system 3|
|-|-|-|
Energy Interaction|1|1
Data Interaction|1|0
Material Interaction|1|1
Spatial Interaction|1|0

### Explanation:
There will be the energy interaction between the loading and proceeding sub system. Based on the data given to 
the loading system,the materials are transferred to the processing system where the materials are sorted.Hence there will be materials(bangles) transaction between the loading and processing subsystem. And the two systems are physically attached.There will not be either material transfer or physical attachment between loading and dispensing subsystems.


### Sub system 2
||Sub system 1|sub System 3|
|-|-|-|
Energy Interaction|1|1
Data Interaction|1|0
Material interaction|1|1
Spatial Interaction|1|1

### Explanation:
Based on the data provided by the loading system, the processing system take the bangles and sort them according to their color and shape. Then the processing system gives the data for the diverting and dispensing materials.Hence there will be data interaction among loading, processing and dispensing systems. Processing subsystem is physically attached to loading as well as dispensing subsystem. The materials that are collected from loading subsystem are then dispensed out. So there  will be material transfer.

### Sub System 3
||Sub system 1|Sub system 2|
|-|-|-|
Energy interaction|1|1
Data interaction|0|0|
Material interaction|1|1
Spatial interaction|0|1

### Explanation:
In the dispe




