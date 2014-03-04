You can plug an OSD to the Ghettostation and handle it on ground side.

There's many advantage on this:
 - only one OSD hardware for all your fleet.
 - less hardware & wire on the uav, less source of problems.
 - Minomosd is quiet UHF unfriendly (433 noise)
 - You can still try to bring back your plane in case of video loss.

Install GhettOSD on the minimosd hardware: https://github.com/KipK/GhettOSD/archive/master.zip <br>
Use provided Minimosd gui to configure the OSD screen.
Not all data are available in GhettOSD, but most of them.

Solder jump the pads for powering it in 5V only (no need of dual power there).<br>
More info on powering minimosd with 5v only here: http://copter.ardupilot.com/wiki/common-minim-osd-quick-installation-guide/#OPTIONAL_setup_for_critical_cooling_conditions<br>

And connect the minimosd Rx pad to your Mega uart2 Tx pad, or Teensy digital pin 14.
Teensy only have one uart port so we need to use SoftwareSerial for that.

As soon as the Ghettostation is receiving valid telemetry data, GhettOSD will displays them on screen.

