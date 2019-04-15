[Installation](https://github.com/poganyg/Glassify/wiki/Installation)

[Documentation](https://poganyg.github.io/Glassify)

___

# Software

The two main components of the software are a classification algorithm to detect the colour of the falling glass and a menu system which allows for the calibration of certain parameters. The system is always in either of these states, depending if a bottle has been detected at the input or not.

## Classification
OpenCV is used to process the captured images. A thresholding was impleneted based on the HSV values extracted from these images. 

Add a bit more to it, e.g. building up of a baseline, waiting for a few classification until the motor is turned

<p align="center">
  <img src="https://github.com/poganyg/Glassify/blob/master/Images/bottle03.jpg" alt="Bottle 3" height = 200> 
  <img src="https://github.com/poganyg/Glassify/blob/master/Images/bottle04.jpg" alt="Bottle 4" height = 200> 
  <img src="https://github.com/poganyg/Glassify/blob/master/Images/bottle05.jpg" alt="Bottle 5" height = 200> 
  </a>
</p>

## Menu
The menu has three options: 
+ calibrating the resting position of the exit chute, 
+ the angle between the rest position and the positions the chute turns to upon detecting amber or green glasses
+ and the length of time the chute spends at each position after a bottle has been classified.

These calibration values are then saved and loaded upon the boot-up of the system.
When a bottle is detected at the input the Menu is immediately terminated and the classification starts.
___


[Installation](https://github.com/poganyg/Glassify/wiki/Installation)

[Documentation](https://poganyg.github.io/Glassify)