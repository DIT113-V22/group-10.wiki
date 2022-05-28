## **Installation Guide for Open Source Developers**
## **1. Install an IDE**
It is suggested to use either of the two options below:
* [Arduino IDE](https://www.arduino.cc/en/software)
* [PlatformIO on VsCode](https://platformio.org/install/ide?install=vscode)
## **2. Install SMCE**
In order to download and install SMCE follow this link: [SMCE](https://github.com/ItJustWorksTM/smce-gd/releases)
## **3. Set up SMCE**
Click on the links below to get set up instructions:
* [Windows](https://github.com/ItJustWorksTM/smce-gd/wiki/Windows-setup)
* [MacOS](https://github.com/ItJustWorksTM/smce-gd/wiki/MacOS-setup)
* [Linux](https://github.com/ItJustWorksTM/smce-gd/wiki/Debian-based-Linux-setup)
## **4. Set up emulator's map**
1. Download Mod-package.zip from this link: [SmartCar City](https://drive.google.com/drive/folders/1X9YekyKpCDLUlYhUHkxzEvPvUZvsJs87?usp=sharing)

2. Unzip the package.

3. Go to pck folder and add the Hermes_city.pck file to the following folder:

     Finder> Go> press and keep option key> Library folder shows up, open it> Application Support> find Godot> then app_userdata> SMCE> mods and put the 
     downloaded Hermes_city.pck inside the mod folder.

   The complete path will be like the following:

   Users/something/Library/Application\ Support/ Godot/app_userdata/SMCE/mods/Hermes_city.pck

4. Open the SMCE and Switch the running map on emulator to the Hermes map.

## **5. Install Android Studio**
* Download and install [Android Studio](https://developer.android.com/studio/install)
* Set up [SDK](https://developer.android.com/about/versions/11/setup-sdk)
## **6. MQTT**
Download and install [Mosquitto Broker](https://mosquitto.org/download/)
## **7. Get Started**
1. Get the Hermes app via one of the following ways:
*  Clone the repository by running this command in the terminal: git clone https://github.com/DIT113-V22/group-10.git
* Download the Zipfile
2. Open Hermes app in Android studio and run it.
3. Open the smartCar.ino in SMCE emulator.
4. Switch the map.
5. Compile the sketch.
6. Click on start to see the car.
## **Database**
The data related to created accounts, submitted deliveries and user feedbacks are stored in a MongoDB database. For getting more information about the inner works of the database go to [MongoDB](https://www.mongodb.com/) and sign in with this credentials to see the database details:

email: hermesDeliveryApp@protonmail.com

password: hermesApp

## **Libraries**
* [smartCar shield](https://www.arduinolibraries.info/libraries/smartcar-shield)
* [Zerokol Joystick View](https://blog.zerokol.com/2012/03/joystickview-custom-android-view-to.html)


