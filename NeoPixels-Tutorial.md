# Introduction
This wiki contains instruction on how to setup and use Blocky blocks to illuminate a NeoPixel strip using BlockyDuino and the extensions from this repository.

# Hardware Requirements
* Arduino Uno - ([http://store-usa.arduino.cc/products/a000066](http://store-usa.arduino.cc/products/a000066))
* Adafruit NeoPixel Strip - ([https://www.adafruit.com/products/1376](https://www.adafruit.com/products/1376))
* Jumper Wires ([http://www.amazon.com/Jumper-Wires-Premium-200mm-Female/dp/B008MRZSH8](http://www.amazon.com/Jumper-Wires-Premium-200mm-Female/dp/B008MRZSH8)

# Software Requirements
* Follow original BlockyDuino instructions
* Python 2.7+
* Adafruit NeoPixel library
* Download the zip file for this repository or clone it

# Installation Instructions
1. Download and install Arduino IDE - ([https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software ))
2. Follow the instructions for installing the Adafruit NeoPixel Arduino library. - ([https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library](https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library))
3. Download or clone this repository - ([https://github.com/bickster/BlocklyDuino/archive/master.zip](https://github.com/bickster/BlocklyDuino/archive/master.zip))
4. Extract the zip file
5. Launch a CMD prompt or terminal shell
6. Windows: "set PATH=<path to arduino binary>:%PATH%"
   Linux, Mac: "export PATH=<path to arduino binary>;$PATH"
7. CD into the BlockyDuino directory 
8. Run the the web server. "python arduino_web_server.py"
9. Fire up a browser and go to [http://127.0.0.1:8080](http://127.0.0.1:8080)

# Blocky Tutorial
Below are the steps to illuminate your NeoPixel strip with any type of animation or color without writing any Arduino code.