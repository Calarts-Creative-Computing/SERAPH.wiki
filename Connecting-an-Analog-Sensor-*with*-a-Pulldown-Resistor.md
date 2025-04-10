### **<span style="text-decoration:underline;">Connecting an Analog Sensor *with* a Pulldown Resistor</span>**

For sensors such as LDRs (Light Dependent Resistors) or FSRs (Force Sensitive Resistors) that *do* require a pulldown resistor:



1. Connect your power lead to any + (power) via. \

2. Connect your data lead to your desired analog input via, and make sure to reflect this choice in your code. \

3. Place your pulldown resistor in the allocated resistor area on the PCB, and make sure it is in the same row as your chosen analog input. This connects the sensor’s data line to ground. The built-in resistor footprint on the PCB makes this easy and clean.






![alt_text](https://i.imgur.com/6BPQGN4.png "image_tooltip")


*The code for this circuit can be found in the Seraph Github repository under the name **Seraph_FSRDemo***