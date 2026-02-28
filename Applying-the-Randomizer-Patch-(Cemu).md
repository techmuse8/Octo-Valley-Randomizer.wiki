# Intro
This page will teach you how to apply the randomizer patch if you're using Cemu. If you want to apply the randomizer patch for playing on console, follow [this guide](https://github.com/techmuse8/Octo-Valley-Randomizer/wiki/Applying-the-Randomizer-Patch-(Wii-U)) instead.

## Applying the randomizer
1. Navigate to the `output` folder found in the root directory of the randomizer, go into the `Cemu` directory, then go into the folder named after your appropriate randomizer seed.
Inside this folder you'll find the following:

- `Octo Valley Randomizer - Seed {seed}` - The folder containing the randomized game files
- `Patched RPX` - The folder containing the game executable patched with the randomizer's custom code

<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_cemu_step1.png?raw=true" width="80%">

2. Select the folder `Octo Valley Randomizer - Seed {randomizer seed}`, then copy it to the `graphicsPack` folder found in your Cemu folder. You can find your Cemu folder by going to `File -> Open Cemu folder` in Cemu, which should then pop up an explorer window in the Cemu folder.

<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_cemu_step2.png?raw=true" width="70%">

3. In Cemu, right click Splatoon in the title list, then select `Update directory`, which should then pop up an explorer window.
4. Go into the `code` folder, then rename `Gambit.rpx` to `Gambit.rpx.bak`. This keeps a backup of the original executable in case you want to the mod later.
5. In the directory mentioned in step 1, go into the folder named `Patched RPX` and copy over the `.rpx` in said folder to the `code` folder of the update directory.
    - A backup of the vanilla RPX can be found in the `original_rpx` folder found in the randomizer's root directory.
6. In Cemu, right click Splatoon in the title list, then select `Edit graphic packs`.
<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_cemu_step6.png?raw=true" width="30%">

7. In the graphic packs menu that appears, enable the pack `Octo Valley Randomizer` under the category `Mods`. 
<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_cemu_step7.png?raw=true" width="80%">

8. From here you can just launch the game in Cemu with the randomizer enabled. If all went right, you should be greeted to some text on the top-left corner of the screen displaying your current seed!
<img src="https://github.com/techmuse8/Octo-Valley-Randomizer/blob/main/wiki_assets/img/applying_rando_wiiu_step4.png?raw=true" width="75%">

  * If starting from a fresh save file (recommended, but not required), you'll be greeted to some custom text for the first 2 tutorial messages beforehand.