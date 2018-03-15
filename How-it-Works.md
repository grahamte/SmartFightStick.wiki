![](https://raw.githubusercontent.com/grahamte/SmartFightStick/master/Images/joystick%20and%20button%20schematic.png)

>DISCLAIMER: The actual button and joystick doesn't actually look like this. This was made to show off the wirings, rather than the actual pieces. This is also at the time of the Midterm.

First, you have to connect your button to the desired pin, depending on what controller button you want to use it for. In my case, I use the "Square" button found on PlayStation controllers. 

Next, I need to connect the joystick to the desired pins. Connecting the joystick was a challenge because it caused for a lot of rewiring of the system, but I ended up learning - and writing down - which wires go where. 

From there, the provided drivers should be installed. 

The Arduino is then flashed into the Device Firmware Update Mode, which basically means that the Arduino changes how it is recognized. In order to get into this mode, you must short the two standout pins closest to the USB port with a wire or a metal object. 

After doing so, the Unojoy FightStick Code should be uploaded onto the Arduino. Between the libraries and the code, the process is basically preparing the Arduino to run as a controller. Once compiled and uploaded, the Processing sketch can be used to test inputs. The Arduino is then shorted the same way again. 

Next, a batch file is run (TurnIntoAJoystick.bat) to update the firmware of the Arduino to a joystick. Once that is successful, the Arduino is now recognized as a controller. Unplugging and replugging the Arduino finishes the process. 
The device will not change from controller mode until you short the two pins and run the TurnIntoAnArduino.bat file, meaning that you will not be able to upload any sketches to it while it is in controller mode. 