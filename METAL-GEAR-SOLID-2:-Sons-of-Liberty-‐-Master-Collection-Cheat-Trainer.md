# Welcome to the MGS2-Cheat-Trainer wiki!

## Background
This app was developed with several different intents:

* Learning how MGS2 works for modding purposes
* Having fun doing silly stuff in MGS2
* Practicing EE/BB runs in a better way than just having a series of saved games

At this time, I've managed to get just about everything I initially set out to do finished. I may add more stuff from time to time in the future, but I welcome and encourage anyone and everyone to contribute if they're interested!

***
## App Requirements

* Using a Windows computer(not sure if something could be used to use Linux, but currently this app relies on Windows API)
* Own the Master Collection version of Metal Gear Solid 2!

***
## Installing the Trainer

Installation can be done any of three ways:

1. Download [setup.exe](https://github.com/sagefantasma/MGS2-Cheat-Trainer/blob/release/clickonce_releases/setup.exe) from my release directory, and install the app locally. This will allow you to _automatically check for and download any updates to the app that may come in the future_! It will automatically install to your `AppData/Local/Apps` folder for the currently logged-in user.
2. Clone this repository and build it locally.
3. Download any of the [releases available here](https://github.com/sagefantasma/MGS2-Cheat-Trainer/tree/release/clickonce_releases/Application%20Files), remove all the `.deploy` extensions from all files that have it, and run it from there.

***
## Connecting the Trainer to MGS2

Presently, there are two ways connecting the trainer to MGS2: **auto-launching MGS2**, and **manually launching MGS2 from within the app**. _In the future, I am planning to make it possible to run MGS2 entirely separately from the trainer, but I have yet to implement this functionality yet, sorry_

### How to enable auto-launching:
1. Open the MGS2 Cheat Trainer
2. Open the `Options` menu within the trainer

![image](https://github.com/sagefantasma/MGS2-Cheat-Trainer/assets/8712389/cf3b71cb-af88-46a6-8df0-dda1b4f76968)

3. Select `Modify Config` within the Options menu

![image](https://github.com/sagefantasma/MGS2-Cheat-Trainer/assets/8712389/c26a8c2c-4dcc-4a12-9f3e-a2c41e0018ea)

4. In the form that pops up, select the checkbox `Launch MGS2 on Trainer Launch?` to enable auto-launch. Be sure to verify the `MGS2 Executable Location` at this point to make sure it's pointed at your copy of MGS2

![image](https://github.com/sagefantasma/MGS2-Cheat-Trainer/assets/8712389/75b8bdbe-e5fc-4d13-9e3d-35d8b8a61d20)

(If it is NOT pointed to your copy of MGS2, press the `Browse` button, find and select `METAL GEAR SOLID2.exe` on your machine in the form that opens, then press `Open`)

5. If desired, you may also instruct the trainer to close MGS2 when you close the trainer, or to close the trainer when you close MGS2

6. Press `Save Changes`

Now, the next time you launch the trainer, MGS2 will automatically launch with it! (If you purchased it on Steam and Steam isn't already running, Steam will launch on the first time you launch the trainer, but MGS2 won't successfully launch. This is normal and _ONLY happens if Steam isn't already running_)


### How to manually launch MGS2 from within the app:
1. Open the MGS2 Cheat Trainer
2. Open the `Options` menu within the trainer

![image](https://github.com/sagefantasma/MGS2-Cheat-Trainer/assets/8712389/cf3b71cb-af88-46a6-8df0-dda1b4f76968)

3. Select `Launch MGS2` within the Options menu

![image](https://github.com/sagefantasma/MGS2-Cheat-Trainer/assets/8712389/9bf9132e-d806-499e-ac78-7de866105a90)

The trainer will now attempt to launch MGS2 based off of the config's designated `MGS2 Executable Location`. If this does not work, check the `MGS2 Executable Location` within the `Modify Config` form found in the Options menu(see the above section). Your `METAL GEAR SOLID2.exe` file likely lives in a different location than the default.

***
## How to use the trainer with MGS2

Once you have launched MGS2 with the trainer(either manually or automatically), the trainer is ready to go! Once you've loaded into either the Tanker or Plant, you can (currently) change whether or not you have a item/weapon and how much of the item/ammo(if applicable) you have. There are **two different ways** to do this:

### Manual modification
1. Select either the `Items` or `Weapons` tab, based on what you're looking to give yourself
2. Double click on the item/weapon in the blue list on the left.
3. An image of the selected item/weapon will appear on your screen, along with anywhere from 1-3 more sections.
4a. To give yourself an item/weapon(or to remove it entirely!), toggle the `Enabled?` checkbox. If the item/weapon has a count and is enabled, the trainer will automatically give you 1 of the selected item/ammo for that weapon. If the item/weapon does not have a count and is enabled, it will simply add the item/weapon to your inventory.
4b. To set a specific amount of an item/weapon(if applicable), adjust the counter underneath `Current Count`, then click on the `Set!` button next to it. The trainer will automatically set the item/ammo count to your specified value(anywhere from 0-32767).
4c. To set a maximum amount of an item/weapon(if applicable), adjust the counter underneath `Max Count`, then click on the `Set!` button next to it. The trainer will automatically modify the game to allow you to carry anywhere up to your specified value(anywhere from 0-32767).
5. Go back to MGS2 and have fun!


### Controller modification(requires DirectInput controller, only tested on PS4 controllers so far)
1. While in the game, press the `OPTIONS` and `SHARE` button(or equivalent on your DI controller) on your controller simultaneously. MGS2 will freeze, and the Trainer will automatically show itself on top of MGS2.
2. Use `L1` and `R1`(or equivalent) buttons to change between Items/Weapons tabs.
3. Use the `X`(or equivalent) button to enter the currently shown tab.
4. Use the d-pad on your controller to navigate the blue list on the left.
5. When you are on the item/weapon you would like to modify, press the `X`(or equivalent) button to 'select' the item.
You can now do several different things: 
* press the `▲`(or equivalent) button to toggle the `Enable` checkbox
* press up on the d-pad to increase the currently selected counter by 10
* press right on the d-pad to increase the currently selected counter by 1
* press down on the d-pad to decrease the currently selected counter by 10
* press left on the d-pad to decrease the currently selected counter by 1
* press the `■`(or equivalent) button to change the currently selected counter(if applicable)[currently selected counter is highlighted in blue]
* press the `X`(or equivalent) button to set the currently selected counter to memory(if applicable)[currently selected counter is highlighted in blue]
* press the `○`(or equivalent) button to deselect the currently selected item/weapon and enable navigating between items
6. At any point when you are finished with the trainer menu, you can press the `OPTIONS` and `SHARE`(or equivalent) buttons on your controller simultaneously again. The trainer will automatically minimize itself and resume MGS2.

***
## FAQ/Common Problems/Help
Nobody else has used this yet, so no FAQs yet :)

If you run into any issues, please feel free to create an Issue on this repository, or join the [MGN Discord](https://discord.com/channels/1116856754920226876/1116861184235278366/1116863371346710529) and DM me on Discord(@sagefantasma) directly!
***

# I sincerely hope you enjoy!