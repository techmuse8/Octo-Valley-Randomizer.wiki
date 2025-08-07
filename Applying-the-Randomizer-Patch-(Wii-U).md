# Intro
This page will teach you how to apply the randomizer patch if you're using a Wii U. If you want to apply the randomizer patch for playing on Cemu, follow [this guide](https://github.com/techmuse8/Octo-Valley-Randomizer/wiki/Applying-the-Randomizer-Patch-(Cemu)) instead.
## Requirements:

* A Wii U with Aroma custom firmware
* [SDCafiine](https://github.com/wiiu-env/sdcafiine_plugin) for Aroma, required for applying the randomized files onto the game
* [CodePatchPlugin](https://github.com/theawesomecoder61/CodePatchPlugin), which is required if you enabled the weapon randomizer


## Applying the Randomizer

1. Navigate to the `Wii U` folder, then go into the folder with your appropriate randomizer seed.
<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_wiiu_step1.png?raw=true" width="60%">

2. Select both the `codepatches` and `sdcafiine` folders, then copy those 2 items to the `wiiu` folder on the root of your SD card.
    * If the weapon randomizer isn't enabled or it landed on a non-Hero Shot hero weapon, there won't be a codepatches folder.
<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_wiiu_step2.png?raw=true" width="60%">

3. With the SD card being inserted into your Wii U with the randomizer patch, launch the game. From there you'll see the SDCafiine modpack menu, and from there you can select the randomizer patch, named `Octo Valley Randomizer - Seed {randomizer seed}`.
<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_wiiu_step3.png?raw=true" width="60%">

4. If all went right, you should now be greeted to an edited title screen with a custom logo for the randomizer, and you're free to enjoy the mod from there! 
<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_wiiu_step4.png?raw=true" width="60%">

  * Assuming that the weapon randomizer is enabled and landed on a non-Hero Shot hero weapon, then you should also see the text `Applied patches` and `Loaded "OctoValleyWeaponPatches.hax"` in the top left corner of the screen. If you don't see this text and you have a `codepatches` folder in the `wiiu` directory on your SD card, ensure that the CodePatchPlugin is properly installed, then try booting the game again.
  * If starting from a fresh save file, you'll be greeted to some custom text for the first 2 tutorial messages beforehand.