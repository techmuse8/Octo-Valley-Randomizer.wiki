# Using the Randomizer

<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/using_rando_screenshot2.png?raw=true" width="75%">

Upon starting the randomizer after having all the required dependencies installed, you will be greeted to this window. From here, you can select your clean dump of the 2.12.1 update from Splatoon 1 for any region. **Any other version/modified files will not work.** Currently the randomizer checks for the validity of the following files:

* `Static.pack` and `Layout.pack` found in the `Static` folder
* All of the `LayoutMsg` and `CommonMsg` .szs files in the `Message` folder

You can also choose to input your own randomizer seed or generate one randomly, useful if you want to do things such as randomizer races with friends. If left blank, the randomizer will generate a seed for you upon randomization.

## Options

Here are all of the options the randomizer currently has:

- Kettles - Shuffles around all of the kettles in the game (bosses as well, though the boss kettles are randomized with each other with the exception of DJ Octavio, who is still the final boss)
- Ink colors - Randomizes the ink color sets with the option to choose the color sets from either Octo Valley or multiplayer battles)
- Mission dialogue - Randomizes all of the stage dialogue with Cap'n Cuttlefish, DJ Octavio, and Agent 1/2
- Stage music - Randomizes all of the singleplayer music tracks
- Hero Weapons - Randomly selects the Hero Shot, Hero Roller, and Hero Charger to be used throughout the entire playthrough. (NOTE: Only the Hero Shot can be upgraded out of all the main weapons.)

You can also choose which platform you are planning to play the randomizer on, either a real Wii U console with Aroma custom firmware or the Cemu emulator. The platform you choose determines how the randomizer is outputted, so be sure to choose the correct one.

## Applying the Randomizer
After randomizing the game, the output randomizer patch will be placed in `output/<platform> which can be found in the directory of the randomizer program. For a tutorial on how to apply the randomizer onto your game, consult the guides below depending on your platform of choice.

- [Wii U](https://github.com/techmuse8/Octo-Valley-Randomizer/wiki/Applying-the-Randomizer-Patch-(Wii-U))
- [Cemu](https://github.com/techmuse8/Octo-Valley-Randomizer/wiki/Applying-the-Randomizer-Patch-(Wii-U))