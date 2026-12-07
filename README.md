                                           **GRAIN_STORAGE_MONITORING_SYSTEM**



*This are the steps on how to take the system online and operate it.*





STEP1, POWER:
  * Connect the esp32 to power via the USB cable and connect the 3, 4.2v batteries in the battery holder.





STEP2, NETWORK:


 * Change the SSID and password names in the file [config.h](grain_monitor/config.h#L7-L8)to a phone network available, no internet required. Connect any other      device(s) that you would like to control the system with to the same network.




STEP3, URL:


  * Fire up arduino IDE, or any other app that shows serial monitor via USB. 
  * If you do not have the ESP32 JSON file, paste [esp32 json link](https://espressif.github.io/arduino-esp32/package_esp32_index.json) in the top right 
  File-->Preference-->Additional boards manager URL's and hit ok (internet connection required).
  <img width="1917" height="515" alt="Adding ESP32 JSON link" src="https://github.com/user-attachments/assets/d8dc7704-adcb-489c-8198-05802c3c6bb4" />
  <img width="1917" height="657" alt="image" src="https://github.com/user-attachments/assets/24437a0b-cb80-406e-8b25-ae8c34d15e49" />


   * If you do not have the ESP32 board manager, go to board manager and write esp32.
  <img width="1917" height="577" alt="Installing ESP32 board manager" src="https://github.com/user-attachments/assets/c7a79b02-0c39-44e5-83d1-8cddd2829c56" />
   * Select the one from Espressif Systems.

   * Select the right baud rate the is in the code [monitor.ino](grain_monitor/grain_monitor.ino#L22) in serial monitor at the top right.
   * The url starting with http:// will be displayed.


STEP3, SERIAL MONITOR CONTROL:


   * USE the commands in[serial_cmd.cpp](grain_monitor/serial_cmd.cpp) for manual controls with serial monitor.

      
STEP4, WEBCONTROL:
   * With the device connected to the local network, paste the URL in your browser and it will be connected to the ESP32 webpage.
   * Can be operated manually or auto. In auto, you only type your thresholds and the system runs itself.

   

 
