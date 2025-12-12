Note that due to limitations in the fastLED library, requiring the number of LEDs to be a constant at compile time, this can only be changed by editing the value of NUM_LEDS in globals.h before compiling and flashing.

Values can be edited as follows (values without comments do not need to be edited here):\
LEDsBrightness=2\
LEDsFlashingRPM=6000 -> The RPM above which the LED strip flashes red\
LEDsFlashingSpeed=50 -> The time between switching state (between on and off) for the LED strip when flashing in ms.\
airDensity=1.225 -> Air density in kg/m^3\
dragCoeff=0.39 -> Drag coefficient\
frontalArea=1.98 -> Frontal area in m^2\
loggingRate=500 -> interval to log data at in ms, note that lowering it too far can have performance and file size impacts.\
mass=1215 -> mass of the car in kg, set this to the full weight of the car and everything inside it except for fuel.\
screen=0\
screenBrightness=100\
fuelWarningLevel=5 -> The fuel percentage to show a warning at.
autoLoggingThreshold=70 -> The throttle pedal percentage to trigger autologging at.
autoLoggingToggle=0\
autoLogCloseAfterTimeMS=10000 -> The time under the autoLoggingThreshold to stop autologging after.