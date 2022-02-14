This page describes the steps required to release a new or updated module to Foundry.

# Pre-Release Testing
The following tests must be performed prior to packaging a Foundry module for release.

## Wall Controls
Download and unzip the [Wall Controls](https://github.com/Kasandrah/antipodeanmoon/blob/main/am-1886-imperial-hotel-ph-wall-controls.zip) file. Use the included wall controls layouts as a reference when testing each map. To learn more about walls, watch [this YouTube video](https://www.youtube.com/watch?v=X8h77qjQjjM).
- [ ] Player tokens must not be able to traverse through bidirectional walls from either side.
- [ ] Player tokens must only be able to pass through one-way walls from the open side and not from the closed side.
- [ ] Player tokens must not be able to take a diagonal step through wall corners from either side.
- [ ] Player tokens must not be able to occupy a square with a diagonal wall running through it from either side.
- [ ] Terrain walls must limit light, a player token's line of sight when inside the token's vision radius, and sound.
- [ ] Invisible walls (e.g. windows) must allow light and line of sight to pass through but not player tokens.
- [ ] Ethereal walls must allow player tokens to pass through but not light or line of sight.
- [ ] Open and close all the doors. Player tokens must be able to fit through all open doors.
- [ ] Closed doors must block light, line of sight, and sound.
- [ ] All locked doors must remain closed and impassable and provide a door rattle sound when trying to open them.
- [ ] Secret doors must be invisible and behave like walls unless revealed by the GM.

## Line of Sight
- [ ] When inside, line of sight from the player token must pass through all unobstructed windows and open doors out to the vision radius of the token, an obstruction, or the edge of the map - whichever is closest.
- [ ] When inside, line of sight must be obstructed by walls and closed doors. 
- [ ] When outside, line of sight must reach the vision radius, an obstruction, or the edge of the map - whichever is closest.
- [ ] On maps using the Levels module, players must be able to see other tokens in their line of sight that are not obstructed by walls, floors, roofs, or terrain, but are on a different level.

## Roof Tiles
- [ ] Roof tiles must vanish when a player token is moved under them and reappear when the token is moved out from under the roof tile.
- [ ] On maps using the Levels module, roof tiles must behave as above but also be transparent for players' line of sight when they are looking out of windows below verandah or window cover rooflines.    

## Lighting
Transition each map to darkness and check the lighting.
- [ ] Each light must be placed correctly over a light source - wall sconce, ceiling chandelier, fireplace, exterior lamp, etc.
- [ ] Lights must be obstructed by walls and closed doors but not by windows or open doors.

# Module Packaging

Packaging a module requires the following steps. These steps include key points from Foundry's [Content Creation Style Guide](https://foundryvtt.com/article/content-creation-guide/) and [Content Packaging Guide](https://foundryvtt.com/article/packaging-guide/).

## Clean Worlds
Creating content for Foundry VTT distribution should not be done with any modules enabled except ours unless those modules are going to be dependencies for our content. This keeps the data structures of our content clean and ensures that the users installing it will have an identical experience to what we intend.

When packaging scenes that don't use 3rd party modules, package in the Antipodean Moon - No Modules world here - C:\Users\User\AppData\Local\FoundryVTT\Data\worlds\antipodean-moon-no-modules. This world has only our modules enabled.

For scenes that have dependencies on the Levels module, use the Antipodean Moon - Levels world here - C:\Users\User\AppData\Local\FoundryVTT\Data\worlds\antipodean-moon-levels. This world has only our modules and the following 3rd-party modules enabled:
* [Better Roofs](https://foundryvtt.com/packages/betterroofs)
* [Levels](https://foundryvtt.com/packages/levels)
* [Wall Height](https://foundryvtt.com/packages/wall-height).

## module.json Files
There are two identical module.json files - one in the am-1886-imperial-hotel.zip file and one acting as the manifest file. These two module.json files must be identical in every line otherwise much grief ensues. Pay close attention to the version numbers. They must be the same in each module.json file.

## Local Foundry
- [ ] Go to Compendium Packs and create a new scene compendium named "Imperial Hotel 1886 Scenes". This will create an imperial-hotel-1886-scenes.db file in the \packs folder.
- [ ] Click on the new compendium's name and open it, drag all of the scenes to be packaged into the compendium, then close the compendium.

## File Explorer
- [ ] Copy the new imperial-hotel-1886-scenes.db file into the C:\Users\User\AppData\Local\FoundryVTT\Data\modules\am-1886-imperial-hotel\packs folder.
- [ ] Delete the old am-1886-imperial-hotel-scenes.db file.
- [ ] Rename the imperial-hotel-1886-scenes.db file to am-1886-imperial-hotel-scenes.db. This replaces the data for the old scenes with the data for the new scenes.

## Local Foundry
- [ ] Delete the new "Imperial Hotel 1886 Scenes" compendium - the one from the Scene (world) folder. This will delete the imperial-hotel-1886-scenes.db file from the \packs folder.

## File Explorer
- [ ] Open up the module.json file from the C:\Users\User\AppData\Local\FoundryVTT\Data\modules\am-1886-imperial-hotel folder in Notepad.
- [ ] Update the version number to the next highest [semantic version number](https://semver.org/).
- [ ] Save the updated module.json file.
- [ ] Zip up the C:\Users\User\AppData\Local\FoundryVTT\Data\modules\am-1886-imperial-hotel folder.
- [ ] Move the new am-1886-imperial-hotel.zip file to the C:\Users\User\OneDrive\Documents\GitHub\antipodeanmoon folder (replace the existing am-1886-imperial-hotel.zip file if any).

## GitHub Desktop
- [ ] Commit the updated am-1886-imperial-hotel.zip file to main.
- [ ] Push to origin (GitHub cloud).

## Visual Studio Code
- [ ] Update the module.json code with the next highest [semantic version number](https://semver.org/).
- [ ] Save, commit, and synchronise changes to GitHub (cloud).  

# Post-Release Testing
Post-release testing is conducted in both local and cloud Foundry.
  
## Local Foundry
- [ ] Delete all the old scenes from the Scenes Directory.
- [ ] Return to Setup and uninstall the AM 1886 Imperial Hotel module. This will delete the C:\Users\User\AppData\Local\FoundryVTT\Data\modules\am-1886-imperial-hotel folder and test a fresh install.
- [ ] Install the AM 1886 Imperial Hotel module using this manifest link - https://raw.githubusercontent.com/Kasandrah/antipodeanmoon/main/module.json.
- [ ] Check the version number is the new version.
- [ ] Launch the world and enable the AM 1886 Imperial Hotel module.
- [ ] Check the Imperial Hotel 1886 Scenes compendium is listed under the Compendium Packs.
- [ ] Import the compendium scenes into the Scenes Directory.
- [ ] Test each of the scenes and ensure the new updates are present.

## Foundry on the Forge
- [ ] Delete all the old scenes from the Scenes Directory.
- [ ] Update the AM 1886 Imperial Hotel module. This will test the module update process.
- [ ] Check the version number has been updated to the new version.
- [ ] Check the Imperial Hotel 1886 Scenes compendium is listed under the Compendium Packs.
- [ ] Import the compendium scenes into the Scenes Directory.
- [ ] Test each of the scenes and ensure the new updates are present.