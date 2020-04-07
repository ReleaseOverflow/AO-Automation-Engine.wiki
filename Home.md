# Welcome to the AO Automation Engine wiki!

This application base serves as a means to send multiple commands to up to 6 different Anarchy Online instances at once; even while these windows are minimized.

Its main purpose is to be used for doing AFK Inferno missions or the like.

## Installation / Setup

1. Download the latest release from the Git Repo's Release section, [here](https://github.com/ReleaseOverflow/AO-Automation-Engine/releases).

2. Unpack the AutomationEngine folder inside of the zip file somewhere (preferably an extra harddrive if you have one, but you can unzip it anywhere if you do not have any extra drives). The zip file's password is 123.

3. Run the AutomationEngine.exe found inside of the folder, let it construct the GUI assets, bug reporter, and ini configuration file with hard-coded defaults. The application GUI will automatically open for you after this construction process completes. 


## FEATURES

All features of the Engine are comprised of one of two categories; GUI-based options, and options configurable inside of the looper_core.ini file (automatically generated inside the Engine's application folder any time this file does not exist).

### LOOP CONTROL PANEL (GUI-BASED OPTIONS)

This is where you can select which commands you want to be piped to your AO windows. 


**KEYS / KEY SPEED OPTIONS**

* Activating a checkbox next to any key will mark this key as selected, and when you press the "_On_" button to begin the loop, the selected keys will be sent to your active Anarchy Online instances.

* Each Key will have a speed box beneath it in the GUI, which can be used to control how often that specific key is sent to your AO clients. These boxes accept time in the format of milliseconds.

* Beneath each speed box, there is a time conversion label that converts the given number of milliseconds in the corresponding speed box for that key, into a format of HOURS:MINUTES:SECONDS - to allow the user to not be forced to perform math each time they want to select how many seconds/minutes/hours they want that specific key to be sent at.


**LOOP CONTROLS**

* The "_ON_" button is what you use to start the looping sequence - to send all activated (checkmarked) selected keys to your AO clients. The key you can use to alternatively activate the loop, instead of using the GUI button is the "HOME" key. When you press the "_ON_" button (or use the HOME key) all current speed box values (for each key present in the GUI) are automatically converted to the time conversion labels (Hours:Minutes:Seconds) for each key.

* The "_OFF_" button is what you use to stop the looping sequence. The key you can use to alternatively stop the loop, instead of using the GUI button is the "END" key.

* The "_Save Speeds_" button allows you to automatically save all of the current speeds in each speed box for every key in the GUI directly to the looper_core.ini file, settings these speeds as the current defaults. So closing the application and then later re-opening it will automatically have the speed profiles you set and saved earlier loaded in, meaning you do not have to re-input your desired custom speeds.

* The "_Calculate ms_" button allows you to manually convert the speed box values of each key present in the GUI into their corresponding time conversion label (Hours:Minutes:Seconds) beneath each key's speed boxes - without having to press the "_ON_" key to start the loop. This allows you to enter random millisecond values into a speed box and then calculate how many hours, minutes, or seconds you've currently input into a box; so you can get an idea of how many milliseconds would equal to how much time without having to do any math.

