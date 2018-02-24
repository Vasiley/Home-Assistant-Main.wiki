_**DIY**_

  I mounted under cabinet lighting use 5 meter Led stips ws2811 60 leds per meter strips. They are 12 volt and a data wire.
I put them in channels that you can find on amazon.
  I used [Bruh Automation](https://github.com/bruhautomation/ESP-MQTT-JSON-Digital-LEDs) for the code that is flashed to the esp8266 chip. The Home assistant platform is [Mqtt Json](https://home-assistant.io/components/light.mqtt_json/)
  The leds lights are controlled by automations in repo to come on when light level is low or motion is detected in this [Package Yaml](https://github.com/Vasiley/Home-Assistant-Main/blob/master/packages/kitchen_undercabinet_leds.yaml). I am also controlling them thru a Hue Dimmer which i will explain in another wiki.

![led](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/Kitchen%20leds.PNG)
![effects](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/led_effects.PNG)
![white](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/IMG_0792.MOV)