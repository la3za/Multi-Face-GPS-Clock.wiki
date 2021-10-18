# Frequently asked questions
## Hardware
1. Buttons. Menu+ grounds the analog input and Menu- provides a voltage of 5V * 1/11 = 0.46 Volts. The function analogbuttonread() in clock_helper_routines.h counts values in a range 0...1023 corresponding to 0...5 Volts. If the value is less than 50 (corresponding to 5 Volts * 50/1023 = 0.24 Volts) it returns Menu+ and if the value is between 51 and 130 (0.25-0.63 Volts) it returns Menu-
1. GPS output voltage. The Arduino Mega expects 5 Volts logic, and will fail if the GPS has a 3.3 V output. 
