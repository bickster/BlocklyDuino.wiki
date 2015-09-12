# Introduction
This wiki contains instruction on how to setup and use Blocky blocks to illuminate a NeoPixel strip using BlockyDuino and the extensions from this repository.

# Hardware Requirements
* Arduino Uno - ([http://store-usa.arduino.cc/products/a000066](http://store-usa.arduino.cc/products/a000066))
* Adafruit NeoPixel Strip - ([https://www.adafruit.com/products/1376](https://www.adafruit.com/products/1376))
* Jumper Wires - ([http://www.amazon.com/Jumper-Wires-Premium-200mm-Female/dp/B008MRZSH8](http://www.amazon.com/Jumper-Wires-Premium-200mm-Female/dp/B008MRZSH8)

# Software Requirements
* Arduino IDE 1.6.5 - ([https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software ))
* Python 2.7+ - ([https://www.python.org/downloads/](https://www.python.org/downloads/))
* Adafruit NeoPixel library - (see below)
* Zip file for this repository (see below)

# Installation Instructions
1. Follow original BlockyDuino instructions
2. Follow the instructions for installing the Adafruit NeoPixel Arduino library. - ([https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library](https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library))
3. Download this repository - ([https://github.com/bickster/BlocklyDuino/archive/master.zip](https://github.com/bickster/BlocklyDuino/archive/master.zip))
4. Extract the repository zip file

# BlockyDuino Setup Instructions
1. Launch a CMD prompt or terminal shell
2. Add the arduino executable to the system PATH.  On Mac it's in the _Contents/MacOS_ directory. On Linux it's in the TBD. On Windows it's in the _C:\Program Files (x86)\Arduino_
   * Windows: "`set PATH=path to arduino binary;%PATH%`"
   * Linux, Mac: "`export PATH=path to arduino binary:$PATH`"
3. Plug-in your Arduino Uno into the USB port on your computer
4. Launch the Arduino IDE
5. Go to Tools->Boards and select the **Arduino Uno**
6. Go to Tools->Ports and select the port the Arduino Uno is plugged into and write down the port. On Mac/Linux the port will be something like _/dev/xxxx_ On Windows it will be _COM6_ where the 6 could be any number.
3. In the CMD prompt or terminal cd into the BlockyDuino directory 
4. Run the the web server. "`python arduino_web_server.py --port=/dev/xxxx or --port=COM6`"
5. Fire up a browser and go to [http://127.0.0.1:8080](http://127.0.0.1:8080).  You should see the BlockyDuino web interface.

# Arduino Uno & NeoPixel Setup Instructions
Quick Test Program
# Blocky Tutorial
Below are the steps to illuminate your NeoPixel strip with any type of animation or color without writing any Arduino code.