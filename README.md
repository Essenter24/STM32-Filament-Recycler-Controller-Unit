# Filament Recycler Controller Unit

### PROJECT UNDER ACTIVE DEVELOPMENT ###

Controller unit, based on STM32G431K8T6 MCU, serving the purpose of driving filament recycler.
The driver allows for precise, PID-based heating and temperature control, with simple thermistor temperature measurement through ADC peripheral. 
Additionally, the controller unit is responsible for steering three separate motors - two sockets for A4988 and one socket for connecting TB6600 controller - as well as
PWM control of two 3-pin ventillators and TFT display through UART transmission interface. 

Furthermore, the controller unit is going to be coupled with extension board based on STM32F030F4P6 microcontroller. The extension board is used for handling
the measurements of produced filament dimensions using two AS5600 sensors and communicating with the main board through UART.

## Main Functions
* **Heating system**
  * PWM-driven logic level N-MOSFET heater steering with thermistor-based measurements
  * PID-regulator based precisely tuned closed control loop 
* **Ventilators system**
  * Two 3-pin ventilators for cooling down the freshly produced filament
  * PWM driving through N-MOSFET
  * Flyback diode for MCU protection
* **Motor control system**
  * Separate control of three stepper motors through two types of stepper motor drivers
* **Visualization**
  * UART TFT display showcasing the most important information and allowing for setting up various settings for the controller unit.
* **Connectivity**
  * UART communication with PC (optional, instead of TFT display)
  * UART communication with extension board
 
## Hardware
### Main controller unit
* Custom-designed 4-layer PCB developed in KiCad
* MCU: STM32G431K8T6
* Power system: LMR51430 step-down and LM2931 LDO regulator
* Motor drivers: two A4988 and one TB6600
* N-MOSFETS: IRLZ44N
### Extension board
* MCU: STM32F030F4P6
* Hall sensors: two AS5600 modules


## Project status
Project is under active development.
List of project development:
[X] Schematic for both controller and extension board
[] PCB design
[] PCB assembly and assembly-level testing
[] Firmware implementation
