![](https://github.com/grahamte/SmartFightStick/blob/master/Images/Inside%20of%20Final%20FightStick.jpg)

First, I connected the buttons to the desired pins, based on the PlayStation Controller. At the time of the midterm, I used the "Square" button. Now, I completed the rest of the buttons, meaning L1, L2, R1, R2, Triangle, Cross, Circle, Square, Start, and Select. 

Next, I connected the joystick to the desired pins. Connecting the joystick was a challenge because it caused for a lot of rewiring of the system, but the joystick comes with a guide on which wires correspond to which directional inputs. 

From there, the provided Unojoy drivers were installed. 

The Arduino Mega was then flashed into the Device Firmware Update Mode, which basically means that the Mega changes how it is recognized. In order to get into this mode, I shorted the two standout pins closest to the USB port with a wire or a metal object. 

After doing so, the Unojoy FightStick Code was uploaded onto the Mega. Between the libraries and the code, the process is basically preparing the Mega to run as a controller. Once compiled and uploaded, the Processing sketch can be used to test inputs. The Mega is then shorted the same way again. 

Next, a batch file is run (TurnIntoAJoystick.bat) to update the firmware of the Mega to a joystick. Once that is successful, the Mega is now recognized as a controller. Unplugging and replugging the Mega finishes the process. 
The device will not change from controller mode until you short the two pins and run the TurnIntoAnArduino.bat file, meaning that you will not be able to upload any sketches to it while it is in controller mode. 

As for the touchscreen menu, most was coding the Arduino using the various libraries that you can see in the code. Then, it's an easy upload to display onto the screen. 

![](https://github.com/grahamte/SmartFightStick/blob/master/Images/TouchScreen%20Menu.jpg)