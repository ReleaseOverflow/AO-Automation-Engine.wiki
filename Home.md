# Welcome to the AO Automation Engine wiki!

![](https://github.com/ReleaseOverflow/AO-Automation-Engine/blob/direct_source5.2/AE.png)


This application base serves as a means to send multiple commands to up to 6 different Anarchy Online instances at once; even while these windows are minimized or otherwise not in focus.

Its main purpose is to be used for doing AFK Inferno missions or the like.

One of the coolest features of this software is that once you launch it, it performs a scan and any already open Anarchy Online clients are added to the loop list [(AOID list)](https://github.com/ReleaseOverflow/AO-Automation-Engine/wiki#aoid-list-controls) automatically. This means, if you launch a new AO client after you open Automation Engine, that client will not be on the AOID list automatically, so it will not be sent commands -- freeing you to go and do other things (talk, twink, raid, sell, buy, farm, etc) while your main multibox does the work for you elsewhere; however, at any point in time, you can manually update all open AO windows to the AOID list by pressing the "Update AOID list" button, even after the fact.





## Installation / Setup

1. Download the latest release from the Git Repo's Release section, [here](https://github.com/ReleaseOverflow/AO-Automation-Engine/releases).

2. Unpack the AutomationEngine folder inside of the zip file somewhere (preferably an extra harddrive if you have one, but you can unzip it anywhere if you do not have any extra drives). The zip file's password is 123.

3. Run the AutomationEngine.exe found inside of the folder, let it construct the GUI assets, bug reporter, and ini configuration file with hard-coded defaults. The application GUI will automatically open for you after this construction process completes. 

3.a You will want an assist script / macro to the assist script on your hotbar(s) of the other character(s) (besides the RaidLeader of course) you wish you use in your multibox.

4. Configure your desired in-game AO hotbar slot key-bindings to match the hotkeys available here in the Automation Engine GUI, using the F10 menu in-game and going to the "key bindings" tab.




## FEATURES

All features of the Engine are comprised of one of two categories; GUI-based options, and options configurable inside of the looper_core.ini file (automatically generated inside the Engine's application folder any time this file does not exist).


## LOOP CONTROL PANEL (GUI-BASED OPTIONS)

This is where you can select which commands you want to be piped to your AO windows. 

### KEYS / KEY SPEED OPTIONS
------

* Activating a checkbox next to any key will mark this key as selected, and when you press the "_On_" button (Or press the HOME key) to begin the loop, all of the selected (checkmarked) keys will be sent to your active Anarchy Online instances.

* Each Key will have a "_speed box_" beneath it in the GUI, which can be used to control how often that specific key is sent to your AO clients. These boxes accept time in the format of milliseconds.

* Beneath each speed box, there is a "_time conversion label_" that converts the given number of milliseconds in the corresponding speed box for that key, into a format of HOURS:MINUTES:SECONDS - to allow the user to not be forced to perform math each time they want to select how many seconds/minutes/hours they want that specific key to be sent at.

To convert the time you've entered into a speed box into this label, either press the "_CALCULATE MS_" button, or the "_ON_" button (but the "_ON_" button starts the looper sequence, so the calculate button is better for testing time conversion quickly)

### LOOP CONTROLS
------

* The "_ON_" button is what you use to start the looping sequence - to send all activated (checkmarked) selected keys to your AO clients. The key you can use to alternatively activate the loop, instead of using the GUI button is the "HOME" key. When you press the "_ON_" button (or use the HOME key) all current speed box values (for each key present in the GUI) are automatically converted to the time conversion labels (Hours:Minutes:Seconds) for each key.

* The "_OFF_" button is what you use to stop the looping sequence. The key you can use to alternatively stop the loop, instead of using the GUI button is the "END" key.

* The "_Save Speeds_" button allows you to automatically save all of the current speeds in each speed box for every key in the GUI directly to the looper_core.ini file, settings these speeds as the current defaults. So closing the application and then later re-opening it will automatically have the speed profiles you set and saved earlier loaded in, meaning you do not have to re-input your desired custom speeds.

* The "_Calculate MS_" button allows you to manually convert the speed box values of each key present in the GUI into their corresponding time conversion label (Hours:Minutes:Seconds) beneath each key's speed boxes - without having to press the "_ON_" key to start the loop. This allows you to enter random millisecond values into a speed box and then calculate how many hours, minutes, or seconds you've currently input into a box; so you can get an idea of how many milliseconds would equal to how much time without having to do any math.

* The Loop State icon indicates whether or not the looping sequence of the Engine is currently active (Green Checkmark) or inactive (Red Stop Sign).

### RAID LEADER
------

The Raid Leader is the only character that will send the TAB key (if its currently selected when you begin the looping sequence).

The box here indicates the current Raid Leader as indicated inside of the looper_core.ini file. It will be "Raidleader" by default. Here, you may enter the name of the character that is leading your Multi-Box setup. This box is Case-Sensitive - so do be mindful of the capitalization in your character's name.

After entering the name of your desired Raid Leader, pressing the "_SAVE RAIDLEADER_" button will push the entered name to your looper_core.ini file, setting that character as the default TAB-spammer. On any subsequent runs of the Engine, you will see your input Raid Leader indicated in the box.

### AOID LIST CONTROLS
------

* The "_UPDATE AOIDs_" button will make the Engine automatically loop through all of the current AO clients running, and add them to the loop list. Useful when you only want to add just the currently open AO clients to the looper, but not any newly launched AO instances.

* Activating the checkmark here will make the Engine automatically loop through all of the current AO clients running - every 3.5 seconds, and add them to the loop list.  Useful when you launch a new instance of AO and want it to be part of the loop automatically. 

### REPORT A BUG
------

This button will open up a small GUI that will allow you to submit user bug reports on issues you're having with the Engine, directly to me via email.

### QUICK LAUNCH CONTROLS
------

* The "_OLD CLIENT_" button with an X'd Steam icon will allow you to launch Old Client Anarchy Online instances quickly (but you must first provide the Engine with the directory of your AO client; in an automated setup - which saves the directory you give it directly to the looper_core.ini file.) 

After initial setup, the engine will not prompt you for input on future clicks, and will simply just work.

* The "_AOIA_" button will allow you to launch Anarchy Online Item Assistant + quickly (but you must first provide the Engine with the directory of your AOIA client; in an automated setup - which saves the directory you give it directly to the looper_core.ini file.) 

After initial setup, the engine will not prompt you for input on future clicks, and will simply just work.

* The "_OLD CLIENT_" button with a Non-X'd Steam icon will allow you to launch Old Client Anarchy Online instances through Steam (provided you have Steam) without any user-input necessary, as it uses Steam Browser Protocol to launch.


## LOOPER_CORE.INI (INI-BASED OPTIONS)

All options inside of the ini file will come with pre-written descriptions of what each command will do.  Each command is BOOLEAN: 1 to enable, 0 to disable.

Options of interest, I will list below:

### SOUND
------

* LoopStart = 1

Set this to 0 to disable playing a sound on the start of the Engine's loop sequence (the "_ON_" button / HOME key)


* LoopEnd = 1

Set this to 0 to disable playing a sound on the end of the Engine's loop sequence (the "_OFF_" button / END key)


* QuickLaunch_AOoldEngine = 1

Set this to 0 to disable playing a sound on clicking of the Quick Launch AO "Old Engine" Non-Steam button.


* QuickLaunch_AOoldEngineSteam = 1

Set this to 0 to disable playing a sound on clicking of the Quick Launch AO "Old Engine" Steam button.


* QuickLaunch_AOIA = 1

Set this to 0 to disable playing a sound on clicking of the Quick Launch "AOIA" button.


## HOTKEYS

| HOTKEY        | DESCRIPTION   |
| ------------- |:-------------:|
| HOME          | Start Key Loop |
| END           | End Key Loop      |

## TROUBLESHOOTING

#### Scenario A: 
#### You've started the key loop sequence, but it doesn't appear to be sending any keys to your AO clients!
####

**Possible Solution:** 

Press the "UPDATE AOIDs" button to manually add all of your currently running AO clients to the Engine's AOID list.
You can verify if your selected keys are being sent to your AO clients by simply pressing ENTER while in-game as if you were going to start chatting, and then waiting to see if you notice the selected keys being automatically typed in chat.
------

#### Scenario B: 
#### You've selected your keys, set their loop speeds individually, and started the key loop sequence, have verified that the keys are indeed being sent by checking chat utilizing ENTER (Scenario A), but your characters are not doing anything!
####

**Possible Solution:** 

Press F10 and go to key bindings, then double check that the hotbar key binds that you wish to activate are correctly bound to your desired / selected keys inside the Automation Engine GUI's Loop Control Panel.
------

## CONTACT

For Inquiries, suggestions, or general questions...

You can contact me in-game on one of my main characters:  
##### Trackjock  (RK5 - Not new server)
