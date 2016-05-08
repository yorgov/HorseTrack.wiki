## Step 1 (Start it)
Double click the exe (or shortcut if you made one)  
![Step 1](https://github.com/yorgov/HorseTrack/blob/master/Wiki%20Files/Step1.png)

## Step 2 (Add a horse spot)
![Step 2](https://github.com/yorgov/HorseTrack/blob/master/Wiki%20Files/Step2.png)

After clicking the menu item this window will be shown  
![Add new spot dialog](https://github.com/yorgov/HorseTrack/blob/master/Wiki%20Files/Step%202%20Result.PNG)  
Name the spot however you want.

## Step 3 (Starting up the timers)
The spot will be created after you click the Ok button on the previous dialog box.  
![Step 3](https://github.com/yorgov/HorseTrack/blob/master/Wiki%20Files/Step%203.PNG)  
**NOTE:** _Currently the app is configured for Croxus Server only, but soon a possibility to choose a server will be implemented_

You can see the channel names.  
The spots for all channels are the same, but the re spawn times of the wild horses differ from channel to channel.

***

To start a timer you click the "+" button, a timer will be added for that channel and it will start counting.

To remove a spot click the "X" button left of the spot name.  
![Timer Started](https://github.com/yorgov/HorseTrack/blob/master/Wiki%20Files/Step%203%20Result.PNG)

**NOTE:** _The timer will stop counting when it reaches 2 hours. This is the current re spawn time of a wild horse_  
**NOTE 2:** _You can start up to 5 timers. The reason behind this is because I've not seen more than 5 wild horses at one spot until now._ 
 
The "R" button next to the timer is used to reset it.  
The "X" button is used to remove it  

**NOTE:** _The "X" button is always deactivated for the first timer_  

If a channel has more than 1 timer started, you can hide them by clicking the channel name (only clickable if more than 1 timers are started)  
The time displayed next to the label name displays the highest time among all timers started in the channel.

## Additional Info
After closing the program it will save the current state of all started timers for each spot. Upon restarting the program it will resume the timers from the saved state.

For example:

    [At 16:01 (4:01 PM)]
    Spot1
    Velia C1
        1 - 00:00:08
        2 - 00:00:04

    [At 16:05 (4:05 PM)]
    Spot1
    Velia C1
        1 - 00:04:08
        2 - 00:04:04