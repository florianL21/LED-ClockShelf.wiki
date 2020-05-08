# LED-ClockShelf

This is the software of a variation of the LED clock from [here.](https://www.instructables.com/id/How-to-Build-a-Giant-Hidden-Shelf-Edge-Clock/)
With some reconfiguration it should be possible to use this code also for the original version.

I decided to code it completley from scratch as I wanted to use an ESP32 instead of the Arduino Nano and RTC that is used in the original project.
This enables some cool features like smartphone app control, OTA updates and fetching of the time using the internet.

Additionally this has full support for animations. By default I provide all needed anmiations for a 12h clock to morph one digit into another soothly.
Further animations can be easily added and existing animation can be adjusted to your liking.

The whole codebase is highly modular and configurable and can be tweaked exactly to your liking.

# Where to start:
1. [Install the developement environment and all needed libraries](https://github.com/florianL21/LED-ClockShelf/wiki/The-Development-environment)
2. [Configure the code to fit your needs](https://github.com/florianL21/LED-ClockShelf/wiki/Configuring-the-Code)
3. [Understanding, modifying and crating Animations](https://github.com/florianL21/LED-ClockShelf/wiki/Tweaking-and-adding-animations)