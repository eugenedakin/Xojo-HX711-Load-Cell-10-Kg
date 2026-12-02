# Xojo-HX711-Load-Cell-10-Kg
Uses an HX711 module with a 10 Kg maximum mass on a Raspberry Pi. This also uses the lgpio library and Eugene's lgpio wrapper.
![](https://github.com/eugenedakin/lgpio-GPIO)

Below is an example of the program reading a load cell with a weight.

![](https://github.com/eugenedakin/Xojo-MX711-Load-Cell-10-Kg/blob/main/LiveReadingLoadCell.gif)

Here is a picture of the wiring diagram:
![](https://github.com/eugenedakin/Xojo-MX711-Load-Cell-10-Kg/blob/main/wiringDiagram.png)

The lgpio library can be installed Raspberry Pi OS (28 Feb 2020) and instructions are available at https://github.com/joan2937/lg (updated 2024)

Install instructions are:

1. install Raspberry Pi OS (64-bit)
2. Open a terminal and type the following commands:
3. sudo apt install swig python3-dev
4. sudo apt install python3-setuptools
5. sudo apt install libunwind8
6. wget https://github.com/joan2937/lg/archive/master.zip
7. unzip master.zip
8. cd lg-master
9. make
10. sudo make install
11. Place a small resistor and LED on GPIO pin #26
12. create a Blink example program and copy the program and libraries to the RaspberryPi Desktop (make a 64-bit version)
13. give the executable permission to run with something like: 'sudo chmod +x Blink'
14. run the program with something like: 'sudo ./Blink'
