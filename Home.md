# **Welcome to the EzDSP_IoT_Starter_kit_Dew_Mobility wiki!**


This repository explains about processing data in ezDSP kit of Texas Instruments and the processed result will be stored in cloud by IoT starter kit MW302 of Marvell. Here data is sent by an android application to WAMP server. Tested codes are included with this repository.


## 1. Android Application Setup

1. Download android app from https://github.com/Prashant-Kmr/EzDSP_IoT_Starter_kit_Dew_Mobility/blob/master/HelloWorld.zip?raw=true.
2. Import HelloWorld application in Android Studio.
3. Connect your android mobile to laptop or PC and make sure that you have installed necessary USB drivers and enabled USB debugging mode in Developer options of Device Settings.
4. Enable hotspot of your mobile device and connect your laptop to mobile hotspot.
5. Check IP address by typing _ipconfig_ in command window and press enter.
6. Note down IPv4 address.
7. Open config.java class which is in java folder in android studio.
8. Change IP address according to your IP address (e.g if your IPv4 address is 192.168.1.1 then change URL_ADD="http://192.168.43.226/Text/addText.php"; to URL_ADD="http://192.168.1.1/Text/addText.php";).
9. Load the application in your android device.


## 2. Setting up WAMP server

1. Download WAMP server in your laptop or PC.
2. Download necessary php files from https://github.com/Prashant-Kmr/EzDSP_IoT_Starter_kit_Dew_Mobility/blob/master/Text.zip?raw=true
3. Extract Text folder and place it in _www_ folder of _wamp_.
4. Start WAMP server and start http://localhost/phpmyadmin/ in your browser.
5. Create a database _textdb_ and import _textdb.sql_ from Text folder. 

Once the setup is over, your android application to wamp connection will be established. Now type any text in android application and tap on _Add Text_ button. You'll see a toast message "Text added successfully", now you can see the updated text in _wamp_ server in _textdb_ database _text_ table.

## 3. Setting up Code Composer Studio 4

1. Install CCSv4 from Development kit CD given
2. Follow the instruction from http://www.ti.com/lit/mp4/sprc943
3. Then follow the instruction from http://www.ti.com/lit/mp4/sprc946
4. Once the project is created, copy and paste the files attached to the directory inside
5. This app will read the text message from Mysql which was sent through Android device.
6. One must change the db settings like db name, table name, user name, password, etc.,
7. Once the project successfully compiles, test it on EZDSP attached.


## 4. Setting up AWS IoT support environment with MW302

1. As per our observations we found that MAC OS and Linux platform are suitable for developing IoT applications over Windows platform.
2. First step to start development and testing with IoT starter kit is to setup development host. Follow the link https://github.com/prafullawadaskar/aws_starter_sdk/wiki/Development-Host-Setup for development host setup.
3. Download or clone aws_starter_sdk by git command: git clone https://github.com/prafullawadaskar/aws_starter_sdk.git
4. Connect marvel kit to USB port of your system and you can see two green LED's glowing and an yellow LED blinking slowly.
5. Setup serial console.
6. Create AWS account and go to AWS IoT in management console after successfu signin to AWS.
7. Now follow the link https://github.com/marvell-iot/aws_starter_sdk/wiki/Getting%20Started%20Guide to start with simple board LED control demo.
8. To test the sensors demo follow the link https://github.com/prafullawadaskar/aws_starter_sdk/wiki/Marvell's-AWS-IoT-Starter-Kit-to-Interface-Grove-Sensors