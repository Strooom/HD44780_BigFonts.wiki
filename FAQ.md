Q : Can I use this BigFont library with any LCD-library ?

A : No, you'll have to use my HD44780 library. The reason is that BigFont needs a number of services from the LCD-library, and those are not standardized... But take a look at HD44780, I think you will like it.


Q : Why do you use awkward names like HD44780 instead of LCD ?

A : Well, because they are better describing what they are... The HD44780 is the LCD-driver-chip name, and all displays built around that driver will work with the lirary. 'LCD' on the other hand is very vague, and you can find many LCDs with other driver chips, which won't work with the Arduino LCD library. So when we write drivers for devices based around a certain device, I think it is best to name the driver based upon the device...

Q : Does your library support multiple fonts ?

A : Yes, there are several fonts included, but in one project only one font is supported at a time. The reason is that the HD44780 only provides 8 user-defined characters, and a single font needs all 8. The scenario where you have multiple displays (which is supported by HD44780) and different fonts on each display is considered uncommon and thus is not supported. 