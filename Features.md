*  **Antenna Tracker**: 
<br>Handles different types of pan/tilt configuration:<br>
       * 360° Pan | 90° Tilt
       * 180° Pan | 180° Tilt
       * any other custom configuration<br>
**Warning:** Do not work with continuous servo. You need normal r/c servos.
* **Easy configuration trough LCD menu**
* **4 bank of settings** to handle different kind of antenna mounts, or telemetry/baudrate settings.
* Handle protocols from most opensource flightcontrollers:
  * **UAVTalk**: OpenPilot; Taulabs
  * **MAVLink**: Arducopter, Arduplane, PixHawk, Autoquad
  * **MSP**:     Multiwii, Baseflight
* Internal Protocol optimized for really low baudrate links ( works well with 1200 bauds )
LightTelemetry (LTM) send enough data for a full ground osd or gcs software. 
<br>Supported in Taulabs & Baseflight fork from my github repo:
  *  [Taulabs](https://github.com/KipK/TauLabs/tree/ltmenabled) : ltmenabled branch activate ltm modules by default for all boards. LTM is also merged in official Taulabs tree. You need to enable it for your board before compiling.
  *  [Baseflight (naze32)](https://github.com/KipK/baseflight/tree/LTelemetry) : use LTelemetry branch
  *  [Compiled binaries](https://docs.google.com/folderview?id=0B3Tguk9Y4xCaRHNaMWozLXFNYnM&usp=docslist_api) : Taulabs & Baseflight builds with LTM enabled
* **Ground based On Screen Display** (GhettOSD)
<br>Add your Minimosd hardware to the Ghettostation, load it with GhettOSD, and do not care of wiring an osd on all your r/c stuff anymore.
* Support **Arduino Mega 2560** or **Teensy++2** boards ( Teensy++2 only have one serial,so softserial is used for osd output. Mega already have many hardware uart available => better )