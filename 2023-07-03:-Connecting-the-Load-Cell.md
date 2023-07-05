I selected this [10-kg load cell with a hook](https://www.sparkfun.com/products/21669) to measure the weight of the bird feeder. The max load I'll want to measure (full bird feeder with a few birds on it) is less than 1 kg, but the other load cells I found with the hook form factor had resolutions the same as or worse than this one. Furthermore, those load cells came from other providers and I preferred to order from SparkFun, given the good experiences I've had with them in the past. 

Internally, the load cell consists of four strain gauges connected in a Wheatstone bridge. The resistances of the strain gauges change in response to a load, and the Wheatstone bridge converts that to a change in output voltage. This load cell is commonly paired with an [HX711 load cell amplifier](https://www.sparkfun.com/products/13879). In addition to making the signal from the Wheatstone bridge more measurable, the HX711 also performs analog-to-digital conversion. 

#### Making Connections

Time to set up a test circuit! The HX711 breakout board is labeled to match the colors of the load cell wires, making it easy to connect the load cell to the HX711. To connect the HX711 to my microcontroller, I consulted the [Load Cell Amplifier HX711 Breakout Hookup Guide](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide) and the [Adafruit Feather Huzzah ESP8266 Pinouts](https://learn.adafruit.com/adafruit-feather-huzzah-esp8266/pinouts). 

The HX711 has pins for VDD, the digital supply voltage used to set the logic level, and VCC, the analog voltage to power the load cell. According to the docs, VCC and VDD need to be connected to 2.7-5 V. It turns out that connecting them both to 3.3 V is enough to power the load cell. It also ensures that the logic signals sent to the Feather are 3.3 V, so I don't need the logic level shifter I had been using in my [previous prototype circuit](https://github.com/ajander/bird-behavior/wiki/2023%E2%80%9006%E2%80%9016:-Sending-Sensor-Data-to-AWS-IoT-Core). I connected the HX711 pins to the Feather as follows:

| HX711 | Feather |
| :---: | :---: |
| VDD | 3V |
| VCC | 3V |
| DAT | GPIO14 |
| CLK | GPIO12 |
| GND | GND |

Note: On the Feather, 3V is the output from the 3.3V regulator.

<img src="https://github.com/ajander/urban-umbrella/blob/master/assets/load_sensor_prototype_circuit3.png" alt="load cell prototype circuit" width="400">

#### Calibration

The HX711 Hookup Guide includes a calibration sketch using the HX711 Arduino Library by Bogdan Necula ([github repo](https://github.com/bogde/HX711)). Starting from an initial value, the calibration sketch allows you to adjust a calibration factor until you get accurate readings in the desired weight units. It entails hanging a series of known weights (at least two) from the load cell hook and adjusting the calibration factor up or down based on the current reading. Oh, how I miss the physics lab I had access to in my previous career as a physics teacher! A ring stand and a set of standard masses would have made this so much easier. As it was, though, I ended up using using this set-up:

<img src="https://github.com/ajander/urban-umbrella/blob/master/assets/load_sensor_calibration.png" alt="load cell calibration" width="400">


The load cell has free-dangling wires and the HX711 comes without headers, so it was time to pull out the trusty ol' soldering iron. My partner, who has more recent soldering experience than I do, did a lot of the hands-on work at this stage. He also suggested including a connector between the load cell and the HX711, to easily separate the circuitry from the sensor hook apparatus. With the headers attached to the HX711 and the load cell connected to the 

[^1]: In the vernacular. Technically, grams measure mass, not weight. 