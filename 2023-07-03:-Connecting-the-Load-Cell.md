In this update, I connected the load cell to my microcontroller and got to see load cell readings for the first time.

#### Hardware Components

I selected this [10-kg load cell with a hook](https://www.sparkfun.com/products/21669) to measure the weight of the bird feeder. The max load I'll want to measure (full bird feeder with a few birds on it) is less than 1 kg, but the other load cells I found with the hook form factor had resolutions the same as or worse than this one. Furthermore, those load cells came from other providers and I preferred to order from SparkFun, given the good experiences I've had with them in the past. 

Internally, the load cell consists of four strain gauges connected in a Wheatstone bridge. The resistances of the strain gauges change in response to a load, and the Wheatstone bridge converts that to a change in output voltage. This load cell is commonly paired with an [HX711 load cell amplifier](https://www.sparkfun.com/products/13879). In addition to making the signal from the Wheatstone bridge more measurable, the HX711 also performs analog-to-digital conversion. 

#### Making Connections

Time to set up a test circuit! The HX711 breakout board is labeled to match the colors of the load cell wires, making it easy to connect the load cell to the HX711. To connect the HX711 to my microcontroller, I consulted the [Load Cell Amplifier HX711 Breakout Hookup Guide](https://learn.sparkfun.com/tutorials/load-cell-amplifier-hx711-breakout-hookup-guide) and the [Adafruit Feather Huzzah ESP8266 Pinouts](https://learn.adafruit.com/adafruit-feather-huzzah-esp8266/pinouts). 

The HX711 has pins for VCC, the analog voltage to power the load cell, and VDD, the digital supply voltage used to set the logic level. According to the docs, VCC and VDD need to be connected to 2.7-5 V. It turns out that connecting them both to 3.3 V is enough to power the load cell, and also ensures that the logic signals sent to the Feather are 3.3 V, so I don't need the logic level shifter I had been using in my [previous prototype circuit](https://github.com/ajander/bird-behavior/wiki/2023%E2%80%9006%E2%80%9016:-Sending-Sensor-Data-to-AWS-IoT-Core). I connected the HX711 pins to the Feather as follows:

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

The HX711 Hookup Guide includes a calibration sketch using the [HX711 Arduino Library](https://github.com/bogde/HX711) by Bogdan Necula. Starting from an initial value, the calibration sketch allows you to adjust a calibration factor until you get accurate readings in your desired weight units. The process entails hanging a series of known weights (at least two) from the load cell hook and adjusting the calibration factor up or down based on the current reading. Oh, how I miss the physics lab I had access to in my previous career as a physics teacher! A ring stand and a set of standard masses would have made this so much easier. With only household items available, I assembled this set-up:

<img src="https://github.com/ajander/urban-umbrella/blob/master/assets/load_sensor_calibration.png" alt="load cell calibration" width="400">

(You might also notice a connector between the load cell apparatus and the HX711 board so that I can easily separate them when needed. Credit goes to my partner for suggesting this idea and doing the soldering. 👍 )

After some fine-tuning, I found that a calibration factor of 244 resulted in relatively accurate readings in grams. When adjusting the calibration factor, it helps to remember that the raw sensor values are divided by the calibration factor to get the output reading. So if the reading is too high, it means you should increase the calibration factor so that the raw sensor value is divided by a larger number, resulting in a lower reading.

#### Conclusion

Seeing actual load cell readings gave me a more concrete feel for the level of precision I can expect:
* When the load is stationary, the readings vary by about +/- 1 g
* When the load is swinging (as my bird feeder often does), the readings vary by about +/- 3 g

For reference, a sparrow is about 20 g, and 1 g is equivalent to about 20 sunflower seeds. So this resolution should be good enough for me to detect birds arriving and departing. As far as measuring the rate at which they're eating seeds, I should be able to get good numbers for this at at an hourly level. Whether I'll be able to get more granular than that remains to be seen. 

It feels great to know that the load cell I bought will work for this project! I'll be doing some follow-up investigation, however, to try to answer a couple of questions:
* How much will the readings creep over time?
* How does temperature affect the sensor values? Do I need to develop a temperature-dependent calibration constant and add a sensor to measure temperature at the load cell location?