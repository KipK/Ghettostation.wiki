You can plug an OSD to the Ghettostation and handle it on ground side.

There's many advantage on this:
 - only one OSD hardware for all your fleet.
 - less hardware & wire on the uav, less source of problems.
 - Minomosd is quiet UHF unfriendly (433 noise)
 - You can still try to bring back your plane in case of video loss.

Solder jump the pads on the minimosd for powering it in 5V only (no needs of dual power there).<br>
More info on powering minimosd with 5v only here: http://copter.ardupilot.com/wiki/common-minim-osd-quick-installation-guide/#OPTIONAL_setup_for_critical_cooling_conditions<br>

Install GhettOSD on the minimosd hardware: https://github.com/KipK/GhettOSD/archive/master.zip <br>
Use provided GhettOSD Configurator to setup your OSD:

![](https://imagizer.imageshack.us/v2/704x597q90/849/7lov.png)
![](http://imageshack.com/a/img849/3383/7lov.png http://imageshack.com/a/img46/4621/40e8.png)

And connect the minimosd Rx pad to your Mega uart2 Tx pad, or Teensy digital pin 14.<br>
Refers to wiring schemes [here](https://github.com/KipK/Ghettostation/wiki/2)-Hardware-Setup.

As soon as the Ghettostation receives valid telemetry data, GhettOSD will displays them on screen.


[![GhettOSD video](https://secure-b.vimeocdn.com/ts/469/309/469309531_295.jpg)](https://vimeo.com/90241529)