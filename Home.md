#**Ghettostation** 
The ultimate antenna tracker for opensourced uav projects

## Features

* Compatible protocols:
  * UAVTalk: OpenPilot; Taulabs
  * MAVLink: Arducopter, Arduplane, PixHawk, Autoquad
  * MSP:     Multiwii, Baseflight
  * LTM:     LightTelemetry is an internal protocol optimized for low baudrate links ( 1200/2400 baud )
              Supported in Taulabs & Baseflight ( fork from my github repo ).

*  Antenna Tracker: 
   Handles different types of pan/tilt configuration:
       * 360° Pan | 90° Tilt
       * 180° Pan | 180° Tilt
       * any other custom configuration 

   **Warning:** Do not work with continuous servo. You need normal r/c servo
 