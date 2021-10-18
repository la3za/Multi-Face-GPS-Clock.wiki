# Frequently asked questions
## Hardware
1. Buttons. Menu+ grounds the analog input and Menu- provides a voltage of 5V * 1/11 = 0.46 Volts. The function analogbuttonread() in clock_helper_routines.h counts values in a range 0...1023 corresponding to 0...5 Volts. If the value is less than 50 (corresponding to 5 Volts * 50/1023 = 0.24 Volts) it returns Menu+ and if the value is between 51 and 130 (0.25-0.63 Volts) it returns Menu-
2. GPS output voltage. The Arduino Mega expects 5 Volts logic, and will fail if the GPS has a 3.3 V output. 

## Software options
Before commenting in/out for various options, make sure all files are the latest versions

1. Set timezone. 

This unfortunately has to be done both in clock_zone.h and clock_zone2.h. For e.g. US Central Time Zone (Chicago, Houston), uncomment these lines in clock_zone.h:
* TimeChangeRule usCDT = {"CDT", Second, Sun, Mar, 2, -300};
* TimeChangeRule usCST = {"CST", First, Sun, Nov, 2, -360};
* Timezone usCT(usCDT, usCST);

and comment out the corresponding lines for Central European Time which is the default of the code.

In addition, in clock_zone2.h this line has to be uncommented:
* local = usCT.toLocal(utc, &tcr);

The corresponding line for Central European Time has to be commented out.

For time zones which are not given as examples in the code, the pattern should be failry obvious from the examples given. See also https://github.com/JChristensen/Timezone/blob/master/examples/WorldClock/WorldClock.ino.

2. Native language day names for local time. 

This is commented out by default, so all day names are by default in English. It may be enabled by uncommenting #define FEATURE_DAY_NAME_NATIVE in clock_options.h. When set, day names are taken from the functions nativeDay() and nativeDayLong() in clock_custom_routines.h. However, when UTC time is shown, day names are always in English. 

nativeDay() and nativeDayLong() so far only exist for Norwegian relaying on code in clock_native.h for the special letter ø.