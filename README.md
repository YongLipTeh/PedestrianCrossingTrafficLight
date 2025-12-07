<div align = "center">
  
![PedestrianCrossing](https://github.com/user-attachments/assets/6ad39d0a-3266-411e-8160-522a7bb9c5c0)
  
A simple pedestrian crossing traffic light.
</div>

# Usage
Form the circuit by connecting the components to the GPIO pins of Arduino Microcontroller (MCU) according to the schematic diagram.
<div align = "center">
  
![circuitDiagram](https://github.com/user-attachments/assets/3ea7afe1-4048-42df-a30d-5e92b59eb8db)

Circuit diagram of the traffic light.
</div>
This program is written using VSCode along with the extension Platform IO. Connect the USB and upload the firmware and it can be used directly.

# Buttons
There are two buttons you can press to control the traffic — pedestrian crossing button and reset button.
## Pedestrian Crossing Button
Pressing this button will initiate a request. The pedestrian has to wait for a certain time (can be set programmatically) for the traffic light to turn yellow, and then red for the cars to stop, the pedestrian can cross the road when the pedestrian light turns green.
	The pedestrian can cross the street when the light turns green. When the cross time is almost up, the pedestrian green light will flash to signal the pedestrian to cross more quickly. After 5 blinks, the traffic resets to its normal state.
## Reset Button
This button is merely for maintenance purpose only, but over here it demonstrates the ability of the program to execute different things at the same time. When this button is pressed, the blue LED will glow and fade, and all traffics will default to its original state. i.e. traffic light is green and the pedestrian light is red.
# Concurrency
The concurrent events are achieved by using millis() function. The user can press the reset button at any time. It will not block the state of the traffic until the blue light fades. This is a fully non-blocking program, so it does not use delay to stall the system.
# Libraries
This program does not require Arduino.h, it only needs libraries and definitions from the avr library. The function millis() and pwm signal are mimicking the functions written by Arduino.h. However, they should work similarly to millis() and analogWrite from the standard library. Although this program is written in .cpp file, the syntax is fully C so it can be compiled as a C program.
