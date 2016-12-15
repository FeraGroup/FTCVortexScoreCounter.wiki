# **Requirements**
## Software
This program has been tested and works with Windows 7 or Later.
Please download and install the following Third Party Programs (if not already installed):
###[Java 8 or Later](https://www.java.com/en/download/)
 * On the Java download page, click “Free Java Download”.

 ![Free Java Download](http://projects.feragroup.com/FTC-2016-Score/freejava.png)

 * On the Java download page, click “Agree and Start Free Download”.

    ![Agree and Start Free Download](http://projects.feragroup.com/FTC-2016-Score/agreestart.png)
   
 * Run the downloaded .exe file.
 * Follow the onscreen instructions to install Java.

###[Logitech F310 Driver](http://support.logitech.com/en_us/product/gamepad-f310 - download)
 * Run the downloaded .exe file.
 * Follow the onscreen instructions to install the drivers. 

##Hardware
This program was designed to be run on a Windows laptop with 4 Logitech F310 gamepads connected to the laptop through USB powered hubs.

Please make sure to have the following hardware (per field)
* Laptop with Microsoft Windows
* 4 Logitech F310 gamepad controllers (with switches set to "X" mode)
* 2 USB Extension Cables (Up to 15 Feet)
* 2 Powered USB Hubs
* An External Monitor for Displaying the Goal Counts
* Amplified Speakers (for audio cues during the match)
* Optional VGA Splitter
* Optional Projector

# **Download**
[Go to GitHub to download the Latest Release.](https://github.com/FeraGroup/FTCVortexScoreCounter/releases)

Under the Latest Release download FTC_Goal_Counter-\<VER\>.zip where \<VER\> is the Version number of the release you would like

![GitHub Download Page](http://projects.feragroup.com/FTC-2016-Score/Version.png)

# **Before you Start**

Open the Zip File and Extract the contents

![Goal Counter Zip File](http://projects.feragroup.com/FTC-2016-Score/extract.png)

Select a Location to Extract the Files, usually in a New Folder on the Desktop

![Extraction Path](http://projects.feragroup.com/FTC-2016-Score/filepath.png)

Plug in the Extension Cables into the laptop and at the field corners plug in the POWERED USB hubs if applicable.

Plug the controllers into the USB Hubs (make sure to plug in ALL of the controllers that you want to use).

Connect an external Monitor and/or Projector to display the counts, use the VGA splitter if need.

![Example Setup Diagram](http://projects.feragroup.com/FTC-2016-Score/setup.png)

# **Starting the Program**

Open the folder containing the extracted files and double click “FTC_Goal_Counter”.

![Goal Counter File Location](http://projects.feragroup.com/FTC-2016-Score/file.png)

The Main Goal Counter UI and Settings will Open

![Opening the Goal Counter](http://projects.feragroup.com/FTC-2016-Score/startup.png)

Now select the Joysticks for the correct location

![Select the Joystick](http://projects.feragroup.com/FTC-2016-Score/joystickselect.png)

Select the Buttons you want to use for counting that Goal

![Settings Screen](http://projects.feragroup.com/FTC-2016-Score/settings.png)

This is how the Joystick will be Mapped, for Reference you can click the Joystick Map Button:
* Button Pad – A to Increase, B to Decrease
* Left Trigger – LB to Increase, LT to Decrease
* Right Trigger – RB to Increase, RT to Decrease
* Timer Control – Start to Start/Stop Timer, Back to Reset, X to Switch Mode

![Joystick Map](http://projects.feragroup.com/FTC-2016-Score/joystickmap.png)

Timer Controls will Enable/Disable Timer Start/Stop Button on the Joystick

Reset will Enable/Disable the Reset Button on the Joystick

Mode Change will Enable/Disable the Mode Button on the Joystick

Re-Pull Joysticks is to get all of the Controllers plugged into the computer 

# **Audience Display**

In the Settings Select the Screen Resolution for the Audience Display

![Screen Resolution Select](http://projects.feragroup.com/FTC-2016-Score/screensize.png)

Then click Display on the Goal Counter Main UI

![Main UI Lower Quarter Buttons](http://projects.feragroup.com/FTC-2016-Score/buttons.png)

Click Toggle Full screen in the Settings to toggle the screen full size. When the Audience Display window is selected, you can also enter fullscreen by pressing F5 and exit using ESC.

![Toggle Full Screen Button](http://projects.feragroup.com/FTC-2016-Score/togglefullscreen.png)

Preview of Audience Display

![Audience Display Preview](http://projects.feragroup.com/FTC-2016-Score/audiencedisplay.png)

# **Main Goal UI**

![Main UI Preview](http://projects.feragroup.com/FTC-2016-Score/mainui.PNG)

Match Timer shows the current time

The Spinners (See Arrow) can be used to Manually count the Particles that go through the Vortex for the specific goals or show you the current counts of those Vortex

The color boxes around the counter are used to give you the status of the Joysticks and is also reflected on the Audience Display:

* Grey means that The Program was Started or Pulled without Joysticks
* Red means that controller was lost or no Buttons are mapped in the Settings
* Orange means the same Buttons are map to two or more different Joysticks
* Green means that the Joysticks are Good with no Mapping Conflict

Start/Continue and Pause/Resume are used to Control the Timer

Settings will Open the Settings Menu

Reset will reset everything to the start of a Match

About will Open the About Screen with Version Information, Copyright and License Information

Autonomous Period and Driver-Controlled Period will select the mode that the Match is in (Note: Mode Change is Automatic depending on the Timer)