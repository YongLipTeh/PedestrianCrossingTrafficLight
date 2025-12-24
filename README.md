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
# Measurements
The blue LED glows with a variable duty cycle pulse-width modulation (sin² function). The benefit of this function is it allows for a clean mapping of 0:1 to duty cycle 0:255, without the need to worry about negative numbers. Using a logic analyzer, we can observe the pwm signal in action.
<div align = "center">

![20251223_005902](https://github.com/user-attachments/assets/44a87bf2-e530-4ed1-9fe3-6beb06d4f9e5)
	
Measurement using a Logic Analyzer.
</div>

## PulseView Visualization
Using a simple logic analyzer at 200kHz and analyzed using pulseview, we can observe the digital signal emitted by the blue LED pin.
<div align = "center">
  
<img width="1624" height="434" alt="pulseview_SxlbkAZ4lc" src="https://github.com/user-attachments/assets/c629be6e-c230-49ca-a6b0-5d670864fdd5" />

PulseView plot of the signal.
</div>
Even without any further analysis, we can see that the signal is mirror-symmetric near the middle (few lines), the lines are sparse near the edge and close together as we move towards the middle. Eventually the signal is high most of the time (shown by the lack of lines near 900ms).

## Curve Fitting with Python
Using the RC filter model for digital to analog conversion, we can do a time-average of the signal and observe how the duty cycle averages over time.

$$V_{\text{out}}(t) = \frac{1}{RC}\int_{t-\tau}^{t}V_{\text{in}}(\tau) \text{d}\tau $$

In my case, we are doing a simple summation of the signal and do a moving average of the signal to get its duty cycle

$$D(t) \approx \frac{1}{N}\sum_{k=0}^{N-1} pwm[t+k]$$

If we plot $D(t)$ against $t$, we get the following result. We can also verify the sin² behavior using curve fitting

<div align = "center">
<img width="6400" height="4800" alt="pwm" src="https://github.com/user-attachments/assets/b855de29-926a-4177-88a5-6fcf846d85c1" />


</div>

# Libraries
This program does not require Arduino.h, it only needs libraries and definitions from the avr library. The function millis() and pwm signal are mimicking the functions written by Arduino.h. However, they should work similarly to millis() and analogWrite from the standard library. Although this program is written in .cpp file, the syntax is fully C so it can be compiled as a C program.
