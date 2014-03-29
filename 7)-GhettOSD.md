You can plug an OSD to the Ghettostation and handle it on ground side.

There's many advantage on this:
 - only one OSD hardware for all your fleet.
 - less hardware & wire on the uav, less source of problems.
 - Minomosd is quiet UHF unfriendly (433 noise)
 - You can still try to bring back your plane in case of video loss.

Install GhettOSD on the minimosd hardware: https://github.com/KipK/GhettOSD/archive/master.zip <br>
Use provided GhettOSD Configurator to setup your OSD.

Solder jump the pads for powering it in 5V only (no need of dual power there).<br>
More info on powering minimosd with 5v only here: http://copter.ardupilot.com/wiki/common-minim-osd-quick-installation-guide/#OPTIONAL_setup_for_critical_cooling_conditions<br>

And connect the minimosd Rx pad to your Mega uart2 Tx pad, or Teensy digital pin 14.
(See wiring schemes [here](https://github.com/KipK/Ghettostation/wiki/2)-Hardware-Setup))
Teensy only have one uart port so we need to use SoftwareSerial for that.

As soon as the Ghettostation receives valid telemetry data, GhettOSD will displays them on screen.


[![GhettOSD video](https://secure-b.vimeocdn.com/ts/469/309/469309531_295.jpg)](https://vimeo.com/90241529)