I have used a esp8266 and a relay board to Control Devices using [ESPEASY](https://www.letscontrolit.com/wiki/index.php/ESPEasy) in this example I show is wifes wax warmer and fan.
The relay and esp is stuffed inside a old Trip Lite surge protector. 

![Switches](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/4_relay_board.PNG)
![Switches](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/esp_8266.PNG)
![Switches](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/surge_relay.PNG)

The Homeassistant config is fairly simple have a look [Here](https://github.com/Vasiley/Home-Assistant-Main/blob/master/packages/master_bedroom.yaml#L129) It is a simple Mqtt. I am only using 2 of the relays as of now. One for the wax warmer to be on during daytime and a fan to be on when we are sleeping






