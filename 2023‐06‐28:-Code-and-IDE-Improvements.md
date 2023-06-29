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

My code questions revolved mainly around two specific sections of the sketch. The first was a section related to certificate validation: 

```
BearSSL::X509List cert(cacert);
BearSSL::X509List client_crt(client_cert);
BearSSL::PrivateKey key(privkey);
```

Which library did this come from, and what do all these things mean? It turns out that `Bear SL::WiFiClientSecure` is a class in the [`ESP8266WiFi` library](https://arduino-esp8266.readthedocs.io/en/latest/libraries.html), and there's [good documentation](https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/bearssl-client-secure-class.html#bearssl-wificlientsecure-class) describing what all of these methods do. Ok, first problem solved. 

That documentation actually helped answer my second question as well. In ESP8266 tutorials I found online, I kept seeing this section in people's code: 

```
time_t now;
time_t nowish = 1510592825;

void NTPConnect(void)
{
  Serial.print("Setting time using SNTP");
  configTime(TIME_ZONE * 3600, 0 * 3600, "pool.ntp.org", "time.nist.gov");
  now = time(nullptr);
  while (now < nowish)
  {
    delay(500);
    Serial.print(".");
    now = time(nullptr);
  }
  Serial.println("done!");
  // struct tm timeinfo;
  // gmtime_r(&now, &timeinfo);
  // Serial.print("Current time: ");
  // Serial.print(asctime(&timeinfo));
}
```

I didn't completely understand this code, but I got the gist that it was retrieving the current time. I didn't care about the time, I just wanted to get sensor data and connect to WiFi and AWS to send it. But trial and error showed that if I didn't use the `NTPConnect` function, I couldn't connect to AWS. What the heck? So I was going to have to figure out what this code did and why I needed it. 

Why I needed it was answered by the `BearSSL::WiFiClientSecure` docs:

> For setTrustAnchors and CertStore, the current time (set via SNTP) is used to verify the certificate against the list, so SNTP must be enabled and functioning before the connection is attempted. If you cannot use SNTP for some reason, you can manually set the “present time” that BearSSL will use to validate a certificate with this call where now is standard UNIX time.

Ok, but why so much code just to set the time? And what is this business with `now` and `nowish`? I went down a few rabbit holes and eventually found [this enlightening conversation](https://forum.arduino.cc/t/getting-time-from-ntp-service-using-nodemcu-1-0-esp-12e/702333) with some very lengthy example code. My new personal hero Werner Rothschopf performed a great service to the community by boiling the example down to [the absolute essentials](https://werner.rothschopf.net/202011_arduino_esp8266_ntp_en.htm), and I was able to replace the entire code snippet above with three lines:

```
#define MY_NTP_SERVER     "pool.ntp.org"             // Source: https://www.pool.ntp.org/zone/us
#define MY_TZ             "CST6CDT,M3.2.0,M11.1.0"   // Source: https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv
```

and 

```
configTime(MY_TZ, MY_NTP_SERVER);
``` 
within my `connectAWS()` function.

### Conclusion

I didn't make much forward progress in my project in this update, but I do feel a lot happier about my IDE and the current state of my code. I can now use VSCode to write my Arduino code and I can use the integrated terminal for `arduino-cli` and `git` commands, so my code is now easy to upload and run and to keep version-controlled. I also feel better about the code now that I know what all the pieces in it are for and where they come from. Here is the current version:

```
#include <ESP8266WiFi.h>        // https://arduino-esp8266.readthedocs.io/en/latest/esp8266wifi/readme.html
#include <WiFiClientSecure.h>   // https://github.com/esp8266/Arduino/blob/master/libraries/ESP8266WiFi/src/WiFiClientSecure.h
#include <PubSubClient.h>       // https://pubsubclient.knolleary.net/
#include <ArduinoJson.h>        // https://github.com/bblanchon/ArduinoJson
#include "secrets.h"

const int trigPin = 14;
const int echoPin = 12;

long duration;
int distance;

#define AWS_IOT_PUBLISH_TOPIC   "feather/pub"

// Configuration of NTP
// See https://werner.rothschopf.net/202011_arduino_esp8266_ntp_en.htm
#define MY_NTP_SERVER     "pool.ntp.org"             // https://www.pool.ntp.org/zone/us
#define MY_TZ             "CST6CDT,M3.2.0,M11.1.0"   // https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv
 
WiFiClientSecure wifi_client;
 
BearSSL::X509List cert(cacert);
BearSSL::X509List client_crt(client_cert);
BearSSL::PrivateKey key(privkey);
 
PubSubClient mqtt_client(wifi_client);

void connectAWS()
{
  WiFi.mode(WIFI_STA); 
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.println("Connecting to Wi-Fi");

  while (WiFi.status() != WL_CONNECTED){
    delay(500);
    Serial.print(".");
  }
  Serial.println();

  Serial.print("Setting time using SNTP");     // needed for certificate validation
  configTime(MY_TZ, MY_NTP_SERVER);
  Serial.println();

  Serial.print("Connecting to AWS IOT");

  wifi_client.setTrustAnchors(&cert);
  wifi_client.setClientRSACert(&client_crt, &key);
  mqtt_client.setServer(MQTT_HOST, 8883);

  while (!mqtt_client.connect(THINGNAME)) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();

  if(!mqtt_client.connected()){
    Serial.println("AWS IoT Timeout!");
    return;
  }

  Serial.println("AWS IoT Connected!");
}

void publishMessage()
{
  //Create a JSON document of size 200 bytes, and populate it
  //See https://arduinojson.org/
  StaticJsonDocument<200> doc;
  doc["time"] = millis();
  doc["distance"] = distance;
  char jsonBuffer[512];
  serializeJson(doc, jsonBuffer);
 
  mqtt_client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);
}

void setup() {
  delay(3000)
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(115200);
  connectAWS();
}

void loop() {

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);        // trigger trigPin
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);  // read echoPin
  distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  publishMessage();

  if (!mqtt_client.connected())
  {
    connectAWS();
  }
  else
  {
    mqtt_client.loop();
  }
  delay(1000);
}
```

