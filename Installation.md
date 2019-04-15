[Software](https://github.com/poganyg/Glassify/wiki/Software)

[Documentation](https://poganyg.github.io/Glassify)

[Testing](https://github.com/poganyg/Glassify/wiki/Testing)

___

The Glassify system is making use of a few 3rd party softwares which you will need to install on your Pi in order to be able to compile and run our code. These are: 
* [openCV](https://opencv.org/releases.html)
* [Raspicam](http://www.uco.es/investiga/grupos/ava/node/40?fbclid=IwAR3oNeb0COuL_Odd_C1q-Dq5YQPJ6SrulXHsiW9hHNv8-BaiqOYJpjWOB74)
* [WiringPi](http://wiringpi.com/download-and-install/)
* [CMake](https://cmake.org/install/)
* [Git](https://git-scm.com/downloads) (Optional, makes cloning this repository easier.)

The linked websites have installation instructions for all of these dependencies. Do make sure that these haven't already been installed on your Pi, as it can cause issues which are hard to track down. 

The rest of the code required to run the system is on this GitHub. This can be cloned to your own device by navigating to the folder on your Pi where you would like the cloned directory to be made and then running the following command in the terminal:

```
git clone https://github.com/poganyg/Glassify.git
cd Glassify
mkdir build
cd build
cmake ..
make
```
After rebooting the system (```sudo shutdown -r now```) the program will start automatically.

___

[Software](https://github.com/poganyg/Glassify/wiki/Software)

[Documentation](https://poganyg.github.io/Glassify)

[Testing](https://github.com/poganyg/Glassify/wiki/Testing)