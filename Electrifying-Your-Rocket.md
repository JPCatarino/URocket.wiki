To fully become a uRocketeer, you'll have to equip your rocket with a electronic payload, designed by the uRocket team, to properly extrapolate data from your flights.

&nbsp;<img src="https://i.imgur.com/KCBlGHJ.png" width="450">

# Material List
* BMP280 - Pressure Sensor
* MPU-6050 - Accelerometer and Gyroscope
* ESP32 - WiFi and Bluetooth-enable microcontroller
* Lots of Jumpers 

# Wiring the Payload
## Breadboard
If you're a beginner in electronics, this is the scheme you want to follow. Connect the dots with your jumpers (directly or on a breadboard) and you'll be done in no time!
![Breadboard Scheme](https://i.imgur.com/h4g7LV2.png)

## PCB
If you're an expert and want to minimize the size of the payload to the bare minimum, you can follow this schematic to make your PCB.
![PCB Scheme](https://i.imgur.com/GajPHMo.png)

***

If these schemes are not to your liking and you think you can do better, feel free to download and tinker with them. The Fritzing Project is available to download on the URocket Repository [here](https://github.com/JPCatarino/URocket/tree/master/fritzing%20project).

**Be aware** that any changes to these will certainly imply changes to the scripts, so go and change those too!

# Preparing the Payload 
1. Download the [Arduino IDE](https://www.arduino.cc/en/main/software) and verify you have all the following libraries installed:
* Wire
* Adafruit_BMP280
* MPU6050_tockn
* Circular Buffer 
* Bluetooth Serial
2. Check you have your ESP32 Board of your choice selected under **Tools>Board**
3. Download main.cpp from the URocket repository and send it to the board.

# Inserting the payload
Place the electronic payload safely on the rocket payload bay, making sure it's tightly fit, to avoid it moving around too much. 
