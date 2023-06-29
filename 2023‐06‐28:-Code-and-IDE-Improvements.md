In my [previous update](https://github.com/ajander/bird-behavior/wiki/2023%E2%80%9006%E2%80%9016:-Sending-Sensor-Data-to-AWS-IoT-Core), I described a successful POC to send sensor data to AWS IoT. But the code for that POC was cobbled together from multiple sources and I didn't understand some of it, and that was bothering me - especially since it involves communication between my home network and the outside world. I was also getting pretty sick of the Arduino IDE and if I was going to spend more time with this code, I really wanted to find a better option. 

### IDE Improvements

My IDE of choice for non-embedded projects is Visual Studio Code. Sure, I can write my `.ino` files in there, but how do I compile and upload? Load new boards and libraries? Open a serial monitor console? It turns out this can all be done from the command line using [Arduino CLI](https://arduino.github.io/arduino-cli/0.33/). 

I installed Arduino CLI using the pre-built binary from the [Installation](https://arduino.github.io/arduino-cli/0.33/installation/) page. Adding the location of the extracted file to my path allowed VSCode to find it when I type `arduino-cli` commands in the VSCode terminal. The [Getting Started](https://arduino.github.io/arduino-cli/0.33/getting-started/) instructions included everything I needed in order to get my set-up configured.

The Arduino CLI commands I've been using the most are compile, upload, and open a serial monitor:
* `arduino-cli compile --clean --fqbn esp8266:esp8266:huzzah /Users/adrienneanderson/bird-behavior/BirdFeeder`
* `arduino-cli upload -p /dev/cu.SLAB_USBtoUART --fqbn esp8266:esp8266:huzzah /Users/adrienneanderson/bird-behavior/BirdFeeder`
* `arduino-cli monitor -p /dev/cu.usbserial-02856F70 -c baudrate=115200`

These are a bit wordy, so I ended up writing a couple of bash scripts to run the commands more succinctly. 

There were a few things that tripped me up temporarily. For one thing, Arduino expects the `.ino` file to have the same name as its parent directory, so `arduino-cli` won't be able to find it if that's not the case. It was also a bit mysterious to me where `arduino-cli` was looking for the libraries used in my sketch. I eventually figured out that it uses the libraries folder in the downloads directory specified in the Arduino CLI `config.yaml`, although I still feel like there's more I need to understand about how these files get used during the compile process. 

Lastly, as I was changing and testing my code, I had some surprising and frustrating moments when the `arduino-cli` uploaded an older version of the code rather than the current version! Apparently, there is some caching going on. I've been using the `--clean` flag in the compile command to clean up the build folder so that it doesn't use any cached build. There also appears to be an [`arduino-cli cache clean` command](https://arduino.github.io/arduino-cli/0.33/commands/arduino-cli_cache_clean/) but I haven't tried that out yet. Why anyone would want this caching feature is beyond me. 

### Code Improvements

