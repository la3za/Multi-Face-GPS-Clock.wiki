# Description

The Multi Face GPS Clock is an Arduino Mega with a 20 x 4 LCD taking time and position data from a GPS. The user can change between 30+ different screens showing local time, UTC, position, solar and lunar position, their rise and set times, moon phase, date for Easter Sunday in Gregorian and Julian calendars and more. A more in-depth description is found in the form of [several blog posts](https://la3za.blogspot.com/search/label/Arduino%20clock).

# Clock faces supported

The different clock faces are shown according to the variable in the code that selects them. This variable is always prefixed with ‘Screen’ and then a few words that describe the screen. 

## Original in v1.0.0 (2021-09-24)

0. ScreenLocalUTC:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/00-LocalUTC.jpg" width="40%">    

1. ScreenUTCLocator:   

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/01-UTCLocator.jpg" width="40%"> 

1. ScreenLocalSun:   

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/02-LocalSun.jpg" width="40%"> 
 
1. ScreenLocalSunMoon:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/LocalSunMoon.jpg" width="40%"> 
  
1. ScreenLocalMoon:     

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/04-LocalMoon.jpg" width="40%"> 

1. ScreenMoonRiseSet:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/05-MoonRiseSet.jpg" width="40%"> 
   
1. ScreenTimeZones:     

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/06b-TimeZones.jpg" width="40%"> 

1. ScreenBinary;

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/07b-Binary.jpg" width="40%"> 
        
1. ScreenBinaryHorBCD:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/08-BCD.jpg" width="40%"> 
  
1. ScreenBinaryVertBCD:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/09-BCD.jpg" width="40%"> 

1. ScreenBar:    

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/10-Bar.jpg" width="40%"> 
       
1. ScreenMengenLehrUhr, [link](https://en.wikipedia.org/wiki/Mengenlehreuhr):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/11-MengenLehrUhr.jpg" width="40%"> 

1. ScreenLinearUhr, [link](https://de.wikipedia.org/wiki/Linearuhr):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/12-LinearUhr.jpg" width="40%"> 

1. ScreenInternalTime  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/InternalTime.jpg" width="40%">

1. ScreenCodeStatus  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Status.jpg" width="40%"> 

1. ScreenUTCPosition:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/15b-UTCPosition.jpg" width="40%"> 
 
1. ScreenNCDXFBeacons2, [link](https://www.ncdxf.org/beacon/):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/16-NCDXFBeacons.jpg" width="40%"> 

1. ScreenNCDXFBeacons1:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/17-NCDXFBeacons.jpg" width="40%"> 

1. ScreenWSPRsequence, [link](https://physics.princeton.edu//pulsar/K1JT/doc/wspr/wspr-main.html#BANDHOPPING):

   <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/18-WSPRSequence.jpg" width="40%"> 

[See explanation here also.](https://la3za.blogspot.com/2021/09/gps-clock.html)
## New in v1.0.1 (2021-09-29):
19. ScreenHex  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Hex.jpg" width="40%"> 
         
1. ScreenOctal         

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Octal.jpg" width="40%"> 

## New in v1.0.3 (2021-10-11):
21. ScreenHexOctalClock: 

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/21-BinOctDecHex.jpg" width="40%"> 

## New in v1.0.4 (2021-10-18):
22. ScreenEasterDates: 

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/22-Easter.jpg" width="40%">  

[See explanation here also.](https://la3za.blogspot.com/2021/10/updated-gpsclock.html) 

## New in v1.2.0 (2022-01-22):
23. ScreenLocalSunSimpler:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/SunUpDown.jpg" width="40%"> 
 
1. ScreenLocalSunAzEl:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/SolarElevation.jpg" width="40%"> 
    
1. ScreenMathClockAdd, [link](https://www.albertclock.com/):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/MathAdd.jpg" width="40%"> 

1. ScreenMathClockSubtract: 

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/MathSub.jpg" width="40%"> 

1. ScreenMathClockMultiply: 

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/MathMult.jpg" width="40%"> 

1. ScreenMathClockDivide:   

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/MathDiv.jpg" width="40%"> 

1. ScreenLunarEclipse:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/LunarEclipses.jpg" width="40%"> 

[See also explanation here.](https://la3za.blogspot.com/2022/02/more-functions-for-arduino-gps-clock.html)  

## New in v1.3.0 (2022-04-05):
30. ScreenRoman:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Roman.jpg" width="40%"> 

1. ScreenMorse:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Morse.jpg" width="40%"> 

1. ScreenWordClock:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Word.jpg" width="40%"> 

1. ScreenSidereal:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Sidereal.jpg" width="40%"> 

[See also explanation here.](https://la3za.blogspot.com/2022/04/even-more-functions-for-arduino-gps.html)

## New in v1.5.0 (2022-11-03):

34. ScreenLocalUTCWeek      

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/LocalUTCWeek.jpg" width="40%"> 

1. ScreenPlanetsInner

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/InnerPlanetsSolar.jpg" width="40%"> 


    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/InnerPlanetsLunar.jpg" width="40%"> 

1. ScreenPlanetsOuter 

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/PlanetsOuter.jpg" width="40%"> 

1. ScreenISOHebIslam

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/IslamicJewish.jpg" width="40%"> 

1. ScreenGPSInfo

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/GPSStatus.jpg" width="40%"> 

[See also explanation here.](https://la3za.blogspot.com/2022/11/planet-positions-for-multi-face-gps.html)  

## New in v1.6.0 (2023-04-14):
39. ScreenChemical

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Chemical.jpg" width="40%"> 

[See also explanation here.](https://la3za.blogspot.com/2023/04/clock-cycles-through-chemical-elements.html)  

## New in v1.3.0 (2022-04-05):

40. ScreenDemoClock


The numbers here are assigned in _clock_defines.h_

# Local languages supported
The day name when local time is displayed may be shown in one of the following languages in addition to English. UTC day name is always in English.

## Original in v1.0.0 (2021-09-24)

1. English:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/engelsk.jpg" width="40%"> 

1. Norwegian (and Danish) with display of ø:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/norsk.jpg" width="40%"> 

## New in v1.4.0 (2022-07-25):

3. French:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/fransk.jpg" width="40%"> 

1. German:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/tysk.jpg" width="40%"> 

1. Spanish, supporting display of á and é:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/spansk.jpg" width="40%"> 

1. Swedish with display of ö and å:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/svensk.jpg" width="40%"> 

1. Icelandic, with display of á, ð, and Þ:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/islandsk.jpg" width="40%"> 


# Hardware Options

## 20 x 4 LCD display

In the file _clock_options.h_, choose only one of these and comment out the other one
* #define FEATURE_LCD_I2C for serial interface to 20x4 LCD on 0x27 I2C address.
* #define FEATURE_LCD_4BIT  for parallel interface to 20x4 LCD.

--- Note that starting with ver 2.0 of the software, there is no need to edit any of the files for an ordinary user, except the kind of LCD (above), and pin numbers (see below). All other parameters discussed subsequenctly here, can be set by using the rotary encoder. ---

## Rotary encoder, push buttons, pot

Version 1.0.0 of the code used two push buttons to increase/decrease the screen number to be displayed. In addition a pot was used for setting LCD backlight intensity. Starting from version 1.1.0, a rotary encoder with a push button is also supported which can be used by itself or in addition to the push buttons and the pot. The variables in _clock_options.h_ are:
* #define FEATURE_ROTARY_ENCODER  // enable rotary encoder with push button
* #define FEATURE_BUTTONS         // two push buttons increase/decrease screen number
* #define FEATURE_POTENTIOMETER   // for background light adjustment with external pot

Either the rotary encoder or push buttons are needed (or both). If there is no pot, the push function of the rotary encoder may enable a change of backlight intensity by the rotary encoder. More commonly is to let a push take you directly to a favorite screen as set in the variable 
* const int menuFavorite = 3; // screen number for favorite

In that case the backlight value is fixed and may be set by 

* int backlightVal = 100; // (0...256) 

Alternatively it may be set by an external trimpot directly connected to the LCD backlight as shown in the schematic.

## Pin numbers

Assign pin numbers for the rotary encoder, analog button string, parallel interface to LCD if chosen, potentiometer for LCD backlight (if desired), and PWM output for LCD backlight (if used) in _clock_pin_settings.h_

## GPS baud rate

(Obsolete in ve 2.0.0) Set baud rate in the variable GPSBaud in _clock_pin_settings.h_:
* static const uint32_t GPSBaud =  9600; 

## Buttons 

Menu+ grounds the analog input and Menu- provides a voltage of 5V * 1/11 = 0.46 Volts. The function analogbuttonread() in _clock_helper_routines.h_ counts values in a range 0...1023 corresponding to 0...5 Volts. If the value is less than 50 (corresponding to 5 Volts * 50/1023 = 0.24 Volts) it returns Menu+ and if the value is between 51 and 130 (0.25-0.63 Volts) it returns Menu-.

## GPS output voltage

The Arduino Mega expects 5 Volts logic as from the QRPLabs QLG1 and QLG2, and will not read GPS properly if the GPS has a 3.3 V output. 


***

# Software Options

--- Note that starting with ver 2.0 of the software, there is no need to edit any of the files for an ordinary user ---

Before commenting in/out for various options, make sure all files are the latest versions. The code is written in such a way that it is not necessary to edit anything in the main file _GPSClock.ino_.

## Set time zone 

This unfortunately has to be done both in _clock_zone.h_ and _clock_zone2.h_. For e.g. US Central Time Zone (Chicago, Houston), uncomment these lines in _clock_zone.h_:
* TimeChangeRule usCDT = {"CDT", Second, Sun, Mar, 2, -300};
* TimeChangeRule usCST = {"CST", First, Sun, Nov, 2, -360};
* Timezone usCT(usCDT, usCST);

and comment out the corresponding lines for Central European Time which is the default of the code.

In addition, in _clock_zone2.h_, this line has to be uncommented:
* local = usCT.toLocal(utc, &tcr);

The corresponding line for Central European Time has to be commented out.

For time zones which are not given as examples in the code, the pattern should be fairly obvious from the examples given. See further time zone examples in TimeZones() in _clock_custom_routines.h_ and the [library]( https://github.com/JChristensen/Timezone/blob/master/examples/WorldClock/WorldClock.ino) which is the source for the time zone functionality.

## Date and time format

This is set in _clock_options.h_ by commenting in only one of these alternatives:

* DATEORDER = 'L': Little-endian:  22.04.2016 or 22.04 - EU
* DATEORDER = 'M': Middle-endian:  04/22/2016 or 04/22 - US
* DATEORDER = 'B': Big-endian:     2016-04-22 or 04-22 - ISO

In addition, the separators between the day, month and year may be set in

* DATE_SEP = '.'; // Alternatives: '.', '/', '–', ' ', ...

Similarly, the separator between the hours and minutes, and between minutes and seconds may be chosen:

* HOUR_SEP = ':'; // Alternatives: ':', '.', 'h', ...
* MIN_SEP  = ':'; // Alternatives: ':', '.', 'm', ... 

## Customizing the number of screens and their order

This is done by setting the array 'int menuIn[]' in _clock_options.h .



### Starting with v1.2.0

Instead of numbers that point to the menu, variables may be used, as defined in _clock_defines.h_. This makes the selection easier to read.

For instance, only the solar and lunar functions are set by  

* int menuIn[] = {ScreenLocalUTC, ScreenUTCLocator, ScreenLocalSunSimpler, ScreenLocalSunAzEl, ScreenLocalSunMoon, 
                ScreenLocalMoon, ScreenMoonRiseSet, ScreenLunarEclipse};

### Versions 1.0.0 - 1.1.1

By default all screens are enabled with 

* int menuIn[] = {0,1,2,3,4,5,22,6,7,8,9,10,11,12,13,14,19,20,21,15,16,17,18}; 


For only the solar and lunar functions, set it to 
* int menuIn[] = {0, 1, 2, 3, 4, 5};

For the radio amateur functions WSPR sequence and NCDXF beacons, as well as solar and lunar functions:  
* int menuIn[] = {0, 1, 2, 3, 4, 5, 6, 15, 16, 17, 18};

For showing mainly the fancy clocks:
* int menuIn[] = {0,1,7,8,9,10,11,12,19,20,21};

Only one of the examples may be uncommented at a time. 


## Ordinary time as a help for uncommon time format screens

The binary, BCD, octal, hex etc screens may show time in decimal format also for the first seconds in each minute. The number of seconds per minute is set in the variable 
* SECONDS_CLOCK_HELP

Values are from 0 (never) to 60 (always). This variable is found in _clock_options.h_. In an earlier version this was set by commenting in/out '#define CLOCK_HELP', but this variable is no longer used as of version 1.02.

## Native language day names for local time

This is by default English since 
* #define FEATURE_NATIVE_LANGUAGE '  ' in _clock_options.h_.

Starting from v1.4.0 (2022-07-25), the language may be changed by setting FEATURE_NATIVE_LANGUAGE to one of these: 'no', 'se', 'dk', 'is', 'de', 'fr', 'es' with automatic adaptations for special letters ø, ö, å, á, é, ð, and þ. [See examples here.](https://la3za.blogspot.com/2022/08/french-spanish-german-icelandic-swedish.html)

When set to a language other than English, day names are taken from the functions nativeDay() and nativeDayLong() in _clock_custom_routines.h_ whenever local time is shown. Day names for UTC time are always in English and will not change.

The code can easily be adapted to more languages, especially those that require no additional special characters beyond those already in use.  

# Arduino Libraries

These libraries need to be installed properly according to how the [Arduino environment expects them.](https://docs.arduino.cc/software/ide-v1/tutorials/installing-libraries): 
* [TinyGPS++.h](http://arduiniana.org/libraries/tinygpsplus/) - for GPS data interpretation 
* [Timelib.h](https://github.com/PaulStoffregen/Time) - timekeeping functionality
* [Timezone_Generic.h](https://github.com/khoih-prog/Timezone_Generic) - for time zones and automatic handling of daylight saving
* [Sunrise.h](https://github.com/chaeplin/Sunrise)  - for predicting sun rise/set times
* [sunpos.h](https://github.com/k3ng/k3ng_rotator_controller/tree/master/libraries/sunpos) - solar position, taken from the K3NG rotator controller
* [moon2.h](https://github.com/k3ng/k3ng_rotator_controller/tree/master/libraries/moon2) - lunar position from K3NG rotator controller  
* [rotary.h](https://bitbucket.org/Dershum/rotary_button/src/master/) - rotary encoder library with push-button feature