# Description

The Multi Face GPS Clock is an Arduino Mega with a 20 x 4 LCD taking time and position data from a GPS. The user can change between 40+ different screens showing local time, UTC, position, solar and lunar position, their rise and set times, moon phase, date for Easter Sunday in Gregorian and Julian calendars and more. A more in-depth description is found in the form of [several blog posts](https://la3za.blogspot.com/search/label/Arduino%20clock).

# Clock faces supported

The different clock faces are shown according to the variable in the code that selects them. This variable is always prefixed with ‘Screen’ and then a few words that describe the screen. 

## Original in v1.0.0 (2021-09-24)

0. ScreenLocalUTC:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/00-LocalUTC.jpg" width="40%">    

1. ScreenUTCLocator:   

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/01-UTCLocator.jpg" width="40%"> 

1. ScreenLocalSun. Here is local time, and actual, civil, and nautical rise and set times for the sun, i.e. when the sun touches the horizon, and is 6 and 12 degrees below the horizon. To the right is shown solar elevation (-22 degrees) right now, local time at solar noon (13:09), and solar elevation at local noon (27 degrees):   

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/02-LocalSun.jpg" width="40%"> 
 
1. ScreenLocalSunMoon:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/LocalSunMoon.jpg" width="40%"> 
  
1. ScreenLocalMoon. Elevation and azimuth right now (line 2), next set (or rise) time and its azimuth, distance in 1000 km, which is 99% relative to maximum possible distance. The "(" denotes the shape of the illumination  and the dashed arrow that it is about to decrease, i.e. "waning crescent". 51% is the illumination:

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

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/10-Bar-2.1.jpg" width="40%"> 
       
1. ScreenMengenLehrUhr, [link](https://en.wikipedia.org/wiki/Mengenlehreuhr):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/11-MengenLehrUhr.jpg" width="40%"> 

1. ScreenLinearUhr, [link](https://de.wikipedia.org/wiki/Linearuhr):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/12-LinearUhr-2.1.jpg" width="40%"> 

1. ScreenInternalTime  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/InternalTime.jpg" width="40%">

1. ScreenCodeStatus  

    New in v 2.1 is PPS (pulse per second) interrupt 1 or 0. [More documentation on blog.](https://la3za.blogspot.com/2024/02/more-eccuarcy-for-multi-face-gps-clock.html)

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Status-2.1.jpg" width="40%"> 
    
1. ScreenUTCPosition:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/15b-UTCPosition.jpg" width="40%"> 
 
1. ScreenNCDXFBeacons2, [link](https://www.ncdxf.org/beacon/):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/16-NCDXFBeacons.jpg" width="40%"> 

1. ScreenNCDXFBeacons1:  

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/17-NCDXFBeacons.jpg" width="40%"> 

1. ScreenWSPRsequence, [link](https://physics.princeton.edu//pulsar/K1JT/doc/wspr/wspr-main.html#BANDHOPPING):

   <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/18-WSPRSequence-2.1.jpg" width="40%"> 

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
23. ScreenLocalSunSimpler. Local sunrise/set (line 2), civil rise/set (-6 degrees relative to horizon), and nautical (-12 degrees): 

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

1. ScreenPlanetsInner. Elevation and azimuth right now, % illumination, and astronomical magnitude (absolute illumination):

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/InnerPlanetsSolar.jpg" width="40%"> 


    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/InnerPlanetsLunar.jpg" width="40%"> 

1. ScreenPlanetsOuter 

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/PlanetsOuter.jpg" width="40%"> 

1. ScreenISOHebIslam. Gregorian, Julian, Islamic, and Hebrew calendars. The Islamic and Hebrew calendars agree to within a day or so, e.g. here 1. of the month in the Islamic and 2. in the Hebrew calendar. This is because they both follow the moon, and here we are near the beginning of the month as the moon has just started to wax.

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/IslamicJewish.jpg" width="40%"> 


    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/IslamicJewish2.jpg" width="40%"> 

1. ScreenGPSInfo. Here "3D" means a 3D fix (alternatives None, 2D or 3D) and "A" means valid GPS Data where V means invalid.

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/GPSStatus.jpg" width="40%"> 

[See also explanation here.](https://la3za.blogspot.com/2022/11/planet-positions-for-multi-face-gps.html)  

## New in v1.6.0 (2023-04-14):
39. ScreenChemical

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Chemical.jpg" width="40%"> 

[See also explanation here.](https://la3za.blogspot.com/2023/04/clock-cycles-through-chemical-elements.html)  

## New in v2.1.0 (2024-01-21):
40. ScreenBigNumbers2

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/2x3-local.jpg" width="40%">

41. ScreenBigNumbers2UTC

42. ScreenBigNumbers3

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/3x2-local.jpg" width="40%">

43. ScreenBigNumbers3UTC

44. ScreenReminder

    Screen shown before and after the program  'EEPROMReminder' has been run

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Reminder0.jpg" width="40%">


    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Reminder1.jpg" width="40%">

## New in v2.2.0 (2024-06-09):

45. ScreenEquinoxes

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Equinox.png" width="40%">

46. ScreenSolarEclipse

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/SolarEclipse.png" width="40%">

47. ScreenNextEvents

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/NextEvents.png" width="40%">

## New in v2.3.0 (2025-02-04):

48. ScreenProgress
    
    6th week and 36th day of the year. EU format with Wednesday as 3rd day of week and US format with Wednesday as 4th day of week:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Progress-EU.png" width="40%">

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Progress-US.png" width="40%">


## New in v2.4.0 (2025-04-06)

49. ScreenLocalMonth
    
    Month shown using 3-letter abbreviations. Order of day-month-year according to Time Format setting. New in this version is also 12 hour clock showing AM/PM (selectable from menu), with leading zero suppressed in V2.4.1:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/LocalMonth-EU.jpg" width="40%">

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/LocalMonth-US.jpg" width="40%"> 

50. ScreenFactorization
    
    The mm:s part of time-field is treated as a 3-digit number and analyzed: Prime number or if not, show prime factors. Is the number a square, a cube, or a power of 2? A factorial, a perfect number, or a Fibonacci number? The first example is 002 which is a prime, 2-factorial (2!), and the 3. Fibonacci number. The second example is 004 which is 2*2 and 2^2.

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Prime-factorial-Fibonacci.jpg" width="40%"> 

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Power2.jpg" width="40%"> 

## New in v1.3.0 (2022-04-05):

51. ScreenDemoClock

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/Demo.png" width="40%">

Demo of all screens in "Random" order (may increment or decrement also), and with 10 seconds per screen. 

Here's a YouTube video showing 24 screens of the Favorites subset of clock faces, using the Demo mode with 10 seconds per screen: https://youtu.be/AJEWBOJmE1E




# Local languages supported
The day name when local time is displayed may be shown in one of the following languages in addition to English. 

## Original in v1.0.0 (2021-09-24)

1. English:

    <img src="https://github.com/la3za/Multi-Face-GPS-Clock/blob/master/Images/engelsk.jpg" width="40%"> 

1. Norwegian bokmål (and Danish) with display of ø:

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

In addition Dutch and Norwegian nynorsk. The software also has options which needs to be uncommented in order to show day names in Faroese,  Norse, or Arabic (Levantine).


# Hardware Options

## 20 x 4 LCD display

In the file _clock_options.h_, choose only one of these and comment out the other one
* #define FEATURE_LCD_I2C for serial interface to 20x4 LCD on 0x27 I2C address.
* #define FEATURE_LCD_4BIT  for parallel interface to 20x4 LCD.

Note that starting with ver 2 of the software, there is no need to edit any of the files for an ordinary user, except the kind of LCD (above), and pin numbers (see below). All other parameters can be set by using the rotary encoder. 

## Rotary encoder, push buttons

Version 1.0.0 of the code used two push buttons to increase/decrease the screen number to be displayed. Starting from version 1.1.0, a rotary encoder with a push button is also supported which can be used by itself or in addition to the push buttons. The variables in _clock_options.h_ are:
* #define FEATURE_ROTARY_ENCODER  // enable rotary encoder with push button
* #define FEATURE_BUTTONS         // two push buttons increase/decrease screen number

Either the rotary encoder or push buttons are needed (or both). The menu system which was new in version 2, requires the rotary encoder.

## Pin numbers

Assign pin numbers for the rotary encoder, analog button string, parallel interface to LCD if chosen, and PWM output for LCD backlight in _clock_pin_settings.h_

## GPS baud rate

Starting from version 2., it can be set from the menu system, by a short press on the rotary encoder push button. 

## Buttons 

Menu+ grounds the analog input and Menu- provides a voltage of 5V * 1/11 = 0.46 Volts. The function analogbuttonread() in _clock_helper_routines.h_ counts values in a range 0...1023 corresponding to 0...5 Volts. If the value is less than 50 (corresponding to 5 Volts * 50/1023 = 0.24 Volts) it returns Menu+ and if the value is between 51 and 130 (0.25-0.63 Volts) it returns Menu-.

## GPS output voltage

The Arduino Mega expects 5 Volts logic as from the QRPLabs QLG1 and QLG2, and will not read GPS properly if the GPS has a 3.3 V output. 


***

# Software Options

Starting with version 2 of the software, an ordinary user does not need to edit any of the files for choosing options. [See link to YouTube video on main page for setup] (https://github.com/la3za/Multi-Face-GPS-Clock) of GPS baudrate, PPS interrupt on/off (v 2.1 software), timezone, date format, local language, backlight level, 

# Arduino Libraries

These libraries need to be installed properly according to how the [Arduino environment expects them.](https://docs.arduino.cc/software/ide-v1/tutorials/installing-libraries): 
* [TinyGPS++.h](http://arduiniana.org/libraries/tinygpsplus/) - for GPS data interpretation 
* [Timelib.h](https://github.com/PaulStoffregen/Time) - timekeeping functionality
* [Timezone_Generic.h](https://github.com/khoih-prog/Timezone_Generic) - for time zones and automatic handling of daylight saving
* [moon2.h](https://github.com/k3ng/k3ng_rotator_controller/tree/master/libraries/moon2) - lunar position from K3NG rotator controller  
* [rotary.h](https://bitbucket.org/Dershum/rotary_button/src/master/) - rotary encoder library with push-button feature
controller
* Versions 2.2.2 and later:
  * [xxx]
* Versions 2.2.0 and later:
  * [SolarCalculator.h](https://www.arduino.cc/reference/en/libraries/solarcalculator/) - for predicting sun rise/set times and solar position 

Obsolete:
* Versions 1.0-2.2.1: 
  * [NewLiquidCrystal I2C](https://bitbucket.org/fmalpartida/new-liquidcrystal/downloads/)
* Versions 1.0-2.1.0:
  * [Sunrise.h](https://github.com/chaeplin/Sunrise) - for predicting sun rise/set times
  * [sunpos.h](https://github.com/k3ng/k3ng_rotator_controller/tree/master/libraries/sunpos) - solar position, taken from the K3NG rotator 


# Acknowledgment

Some screens made with online [LCD Display Screenshot Generator](https://avtanski.net/projects/lcd/) - LCD over I2C