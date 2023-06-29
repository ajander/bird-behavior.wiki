In my [previous update](https://github.com/ajander/bird-behavior/wiki/2023%E2%80%9006%E2%80%9016:-Sending-Sensor-Data-to-AWS-IoT-Core), I described a successful POC to send sensor data to AWS IoT. But the code for that POC was cobbled together from multiple sources and I didn't understand some of it, and that was bothering me - especially since it involves communication between my home network and the outside world. I was also getting pretty sick of the Arduino IDE and if I was going to spend more time with this code, I really wanted to find a better option. 

My IDE of choice for non-embedded projects is Visual Studio Code. Sure, I can write my `.ino` files in there, but how do I compile and upload? Load new boards and libraries? Open a serial monitor console? It turns out this can all be done from the command line using [Arduino CLI](https://arduino.github.io/arduino-cli/0.33/). 

I installed Arduino CLI using the pre-built binary from the [Installation](https://arduino.github.io/arduino-cli/0.33/installation/) page. Adding the location of the extracted file to my path allowed VSCode to find it when I type `arduino-cli` commands in the VSCode terminal. The [Getting Started](https://arduino.github.io/arduino-cli/0.33/getting-started/) instructions included everything I needed in order to get my set-up configured.

The Arduino CLI commands I've been using the most are compile, upload, and open a serial monitor:
* `arduino-cli compile --clean --fqbn esp8266:esp8266:huzzah /Users/adrienneanderson/bird-behavior/BirdFeeder`
* `arduino-cli upload -p /dev/cu.SLAB_USBtoUART --fqbn esp8266:esp8266:huzzah /Users/adrienneanderson/bird-behavior/BirdFeeder`
* `arduino-cli monitor -p /dev/cu.usbserial-02856F70 -c baudrate=115200`

These are a bit wordy, so I ended up writing a couple of bash scripts to run the commands more succinctly. 