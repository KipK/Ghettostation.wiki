Get [Arduino](http://arduino.cc/en/Main/Software#toc2) software if you don't have it already (really ?).
Teensy++2 users also need to get [Teensyduino](https://www.pjrc.com/teensy/td_download.html)

**Important note for Teensy++2 users:** There's a bug in Teensyduino you need to edit hardware\teensy\cores\teensy\new.cpp in your Arduino folder, and uncomment all the latest lines:

        int __cxa_guard_acquire(__guard *g) {return !*(char *)(g);};`
        void __cxa_guard_release (__guard *g) {*(char *)g = 1;};`
        void __cxa_guard_abort (__guard *) {}; `
        void __cxa_pure_virtual(void) {};`
