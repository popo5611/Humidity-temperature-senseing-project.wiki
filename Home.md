Welcome to the Humidity-temperature-sensing# # -project wiki!

Over here we have given detailed information about our project. All this information is in the form of tasks. Following are the tasks of our project.

# Task 1

In task 1 we 1st ordered the required components for setting up the project. The order included - 

**5 Assembled Adafruit HUZZAH32 – ESP32 Feather Board - with Stacking Headers**

**5 DHT 11 temperature-humidity sensor + extras**

**1 Multicolored Dupont Wire 40pin Male to Female, 40pin Male to Male, 40pin Female to Female Breadboard Jumper Wires**


We need 5 esp32 feather huzzah because all these 5 esp32 are going to be used on different locations on campus for sensing temperature and humidity purposes.



# Task 2 

After receiving the order we started setting up our hardware. DHT11 is a 3 pin sensor in which pin 1 is Vcc, Pin 2 is data which will be connected to anyone of the GPIO pins of esp32 and 3rd pin is ground. The picture below shows the DHT11 sensor. 

![](https://components101.com/sites/default/files/component_pin/DHT11%E2%80%93Temperature-Sensor-Pinout.jpg) 


All the DHT11 sensors were connected to the esp32 correctly. The figure below shows the connection of the DHT 11 sensor to the feather huzzah

![](https://cdn-learn.adafruit.com/assets/assets/000/039/485/large1024/weather_dht22_fritzing.png?1487612855)

Once all the hardware was connected properly we started with the coding part.


# Task 3

In this task, we are going to talk about the coding involved in this project. Before starting the coding part of the project we need to install the Arduino IDE. We have chosen Arduino IDE because Arduino IDE supports esp32 and also it is very easy to use. 

### Step 1 

First, we need to install esp32 in Arduino IDE which you can find in the link below [How to install esp32 in Arduino IDE](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)

### Step 2 

After step 1 we need to install all the required libraries for this project. For installing the libraries go to sketch >> include libraries >> Manage libraries. After that install the following libraries:- 

**1)	Adafruit io Arduino library**


![](https://cdn-learn.adafruit.com/assets/assets/000/039/486/large1024/weather_Screen_Shot_2017-02-20_at_12.58.26_PM.png?1487613533)


**2)	Adafruit Unified Sensor library**

![](https://cdn-learn.adafruit.com/assets/assets/000/039/491/large1024/weather_unified_lib.png?1487614421)


**3)	DHT Sensor library**


![](https://cdn-learn.adafruit.com/assets/assets/000/039/490/large1024/weather_Screen_Shot_2017-02-20_at_1.06.56_PM.png?1487614354)



### Step 3

In this step, we will start the coding part. We have attached the code in the code section of this GitHub page.

**1)	Adafruit IO Config:-**
To configure the network settings in the sketch. You will need to set your Adafruit IO username in the IO_USERNAME define, and your Adafruit IO key in the IO_KEY define and you can find this key in the settings section. We are using adafruit.io as an online IoT platform to monitor and manage the data. We will discuss this more in the next task which involves setting up Adafruit.io. The picture below shows the network config code part.


![](https://cdn-learn.adafruit.com/assets/assets/000/039/317/large1024/adafruit_io_03_config.png?1487185264)

**2)	WiFi Config:-**
Now we will start the WIFI config part. We will need to modify the WIFI_SSID (WIFI name)  and WIFI_PASS (WIFI password) options in the sketch which is shown in the picture below.


![](https://cdn-learn.adafruit.com/assets/assets/000/039/318/large1024/adafruit_io_04_wifi.png?1487185900)


**3)	Setup feeds for the respective ESP32 boards:-**
Comment out the lines for the respective ESP32 board. Ex:  If you are using the first ESP32 board we need to make use of the feeds temperature_1 and humidity_1 only.


![](https://storage.cloudconvert.com/tasks/bd759c51-600e-47dd-8226-2b80df82ba35/Picture14.jpg?AWSAccessKeyId=cloudconvert-production&Expires=1607876362&Signature=6U8HRiwm3%2FmA9KJN5B4WTJeJzZY%3D&response-content-disposition=inline%3B%20filename%3D%22Picture14.jpg%22&response-content-type=image%2Fjpeg)


**4)	Upload the code to ESP32 Feather:-**
Upload the sketch to your board, and open the Arduino Serial Monitor. Your board should now connect to Adafruit IO. You should now see the temperature and humidity values being sent to Adafruit IO.

![](https://storage.cloudconvert.com/tasks/7b99815a-c62b-444f-b13b-0a675c11d57e/Picture16.jpg?AWSAccessKeyId=cloudconvert-production&Expires=1607876529&Signature=1F4iHeHaQDoZGDTJV%2F4peEVVEPI%3D&response-content-disposition=inline%3B%20filename%3D%22Picture16.jpg%22&response-content-type=image%2Fjpeg)


After completing this task we are going to start with setting up Adafruit.io.

# Task 4
In this task, we are going to set up adafruit.io for monitoring and managing the data. First create a new account on adafruit.io and then follow the steps below:-  

1)	log in to Adafruit io and create a new dashboard
2)	Create a feed called Temperature


![](https://cdn-learn.adafruit.com/assets/assets/000/039/481/large1024/weather_Screen_Shot_2017-02-20_at_11.55.45_AM.png?1487610143)


3)	Then create a feed called Humidity


![](https://cdn-learn.adafruit.com/assets/assets/000/039/482/large1024/weather_Screen_Shot_2017-02-20_at_11.56.11_AM.png?1487610192)

4)	Now add a new Line Chart block to a new or existing dashboard. Make sure that you have selected both the Temperature and Humidity feed as the data sources for the block.

![](https://cdn-learn.adafruit.com/assets/assets/000/039/483/large1024/weather_Screen_Shot_2017-02-20_at_12.00.54_PM.png?1487610350)


5)	We have set the Hours of History to 24 hours. You can name the block whatever you would like. When you are finished editing the form, click Create Block to add the new block to the dashboard.


![](https://cdn-learn.adafruit.com/assets/assets/000/039/484/large1024/weather_Screen_Shot_2017-02-20_at_12.01.31_PM.png?1487610536)

6)      After this Check your dashboard on Adafruit IO, and you should see the line chart update with the changes in temperature and humidity.

![](https://storage.cloudconvert.com/tasks/f2564600-df45-46ff-88f4-ef87fe106cba/Picture17.jpg?AWSAccessKeyId=cloudconvert-production&Expires=1607879286&Signature=ChlgefklyKyiPyeWolJw3QZYbR8%3D&response-content-disposition=inline%3B%20filename%3D%22Picture17.jpg%22&response-content-type=image%2Fjpeg)

# Task 5

In this task, Our team decided to test one of the five esp32 boards to verify whether the project setup is working properly or not and also to detect any kind of fault and to rectify them in the future. So we decided to test the setup at KL022 Marksapce wood storage at the University of Dayton because woods get easily rotten in improper temperature and humidity and they require special care and devices to maintain appropriate temperature and humidity. The picture below shows the live feed of one of the sensors which is in the wood storage.


![](https://storage.cloudconvert.com/tasks/16971804-273f-429a-b8b6-94d897ae8fc9/pppp.jpg?AWSAccessKeyId=cloudconvert-production&Expires=1607880835&Signature=aILAAh0yJpHSrNgAd0ksbLU6tKM%3D&response-content-disposition=inline%3B%20filename%3D%22pppp.jpg%22&response-content-type=image%2Fjpeg)

