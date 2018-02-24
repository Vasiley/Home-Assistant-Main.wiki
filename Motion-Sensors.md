_**Phillips Hue Motion Sensors**_

These do not have native support in Home Assistant but you can use the [Binary Rest Sensor](https://home-assistant.io/components/binary_sensor.rest/) to expose the motion and just a [Rest Sensor](https://home-assistant.io/components/sensor.rest/) for the rest.
The Resource would be your hueip/api/userid/sensor# from the hue.
You can get this following these directions [Hue Developor](https://developers.meethue.com/documentation/getting-started)

Also there are several places in my packages folders that you can find examples. I dont expose the resource as its private.

The Motion sensor have several values that you can get.
1. Lux (Light Value in a room)
2. Temp
3. Motion
4. Battery Level

Each one of these have a separate sensor number in your hue api

As you browse my config you can see where I average the temps to know the house temps. I use the lux values in automations to know where a light should come on. And of course motion to turn on the light

![Motion](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/motion.PNG)
![Battery](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/battery.PNG)
![Temp](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/temp.PNG)
![Lux](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/Lux.PNG)