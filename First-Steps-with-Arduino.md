# Install Arduino IDE

The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions, and a series of menus. It connects to different boards’ hardware to upload programs and communicate with them.

You need to download and install Arduino IDE you can find it [here](https://www.arduino.cc/en/software) for different O.S.

![Arduino](https://upload.wikimedia.org/wikipedia/commons/8/87/Arduino_Logo.svg)

After installing Arduino IDE you will see the next window.

![](https://user-images.githubusercontent.com/107638696/202252432-d51ea194-d24b-4bf7-9149-3dfa44ced0f9.png)

## Install Arduino Boards using Arduino Boards Manager 

- Open the "Boards Manager" that is in **Tools>Board>Boards Manager**.
- Now write "Nano Mbed" (without quotes) in the search bar.
- Click in install, just wait to finish installing, and only close the window. 

![](https://docs.arduino.cc/static/7b971f21a2676a06b2f13cd4770635ae/4ef49/install_mbed_img03.png)

- In **Tools>Boards**, scroll down in the boards' list you can see the Arduino boards with Nano Mbed and NanoConnect RP2040.

![duinobomber](https://docs.arduino.cc/static/fbc1aa7f283646cdad3f0942fc32615b/4ef49/install_mbed_img04.png)

## Selecting the port
Now, let's make sure that our board is found by our computer, by selecting the port. Regardless what kind of program we are uploading to the board, we always need to choose the port for the board we are using. This is simply done by navigating to Tools > Port, where you select your board from the list.

![selectport](https://docs.arduino.cc/static/c6a13762a03a146cad975d48285fd084/4ef49/install_mbed_img05.png) 

This will look different depending on what kind of operative system you are using.

- For Windows users, it could look like this:

`<COM14> (Arduino Nano BLE)`
- For MAC users, it could look like this:

`/dev/cu.usbmodem14112 (Arduino Nano BLE)`

## Uploading a example
You are now ready to start using your board! The easiest way to check that everything is working, is to upload just a example to your board. This is done by navigating to File > [Examples](https://github.com/ElectronicCats/Badge-BugCON-2022/tree/main/Hardware).