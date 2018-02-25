_**Hue Dimmer Switches**_
![Hue Dimmers](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/Hue%20Dimmers.PNG)

  These can added to your home assistant by using the [Rest Sensor](https://home-assistant.io/components/sensor.rest/).
The Resource would be your hueip/api/userid/sensor# from the hue.
You can get this following these directions [Hue Developor](https://developers.meethue.com/documentation/getting-started)
Then you can use/abuse a [Template Sensor](https://home-assistant.io/components/sensor.template/). I have gotten last updated, last button push and battery level with the templates. You can see this in action in my [Master Bath Package](https://github.com/Vasiley/Home-Assistant-Main/blob/master/packages/master_bathroom.yaml)

  I have several Hue dimmer switches that are used for varying purposes. 

1. **Kitchen Table**

      Turns off/on light

2. **Master Bath**

     _On Button_ .... Activates a automation_(Mode I will explain House Modes seperate) that runs **Shower Time** 
                           which

          A. Turns on all lights in Bath
          B. Turns on a wemo light switch that controls a extractor fan
          C. Turns on all lights in Master Bedroom
          D. Closes Blinds in Master Bedroom
          E. Disables automations that would turn off lights if no motion 

     _Dim Up Button_  ... Activates **Getting Dressed**

         A. Closes Blinds
         B. Turns on Master Bedroom Lights
         C. Turns on Master Bath Lights 

     _Dim Down Button_  ... Activates **Preshower Warmup**

         A. Runs a automation that activates Broadlink rm pro to turn on a ceramic heater 
            to warm up Master Bedroom and bath prior to shower/bath to preset temp.

     _Off Button_   ..... Activates **Shower Time Off**

         A. Opens Blinds
         B. Resets automations so that lights will act on motion again
         C. Turns off Bathroom Lights

3. **Kitchen Counter**

     _On Button_ ....      Opens Kitchen Blinds 
                           
     _Dim Up Button_  .... Turns on Kitchen undercabinet leds that match the House Mode
         
     _Dim Down Button_  ... Turns off Kitchen undercabinet leds

     _Off Button_   .....    Closes Kitchen Blinds

4. **Kids Bathroom**

     _On Button_ ....      Activates Kids shower time (lights will stay on) 
                           
     _Dim Up Button_  .... nothing at moment 
         
     _Dim Down Button_  ...nothing at moment

     _Off Button_   .....  Turns Off Kids Shower Time

![Battery](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/battery.PNG)
![Dimmer Status](https://github.com/Vasiley/Home-Assistant-Main/blob/master/home_assistant_main_screenshots/dimmer_last_update.PNG)