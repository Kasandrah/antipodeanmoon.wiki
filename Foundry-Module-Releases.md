This page describes the steps required to release a new or updated module to Foundry.

# Pre-Release Testing
The following tests must be performed prior to packaging a Foundry module for release.

## Wall Controls
Explore the map using a player login and the [Wall Controls](https://github.com/Kasandrah/antipodeanmoon/blob/main/am-1886-imperial-hotel-ph-wall-controls.zip) layout.
- [ ] Check the player token cannot traverse through bidirectional walls from either side. The player token should only be able to pass through one-way walls from the open side and not from the closed side.
- [ ] Terrain walls must limit light, the player token's line of sight when inside the token's vision radius, and sound.
- [ ] Invisible walls (e.g. windows) allow light and line of sight to pass through but not player tokens.
- [ ] Ethereal walls allow the player token to pass through but not light or line of sight.
- [ ] Open and close all the doors. Ensure the player token can fit through all open doors. All locked doors must remain closed and impassable and provide a door rattle sound when trying to open them.

## Line of Sight
- [ ] When inside, line of sight from the player token must pass through all unobstructed windows out to the vision radius of the token or the nearest outside line of sight obstruction.
- [ ] When outside, line of sight must reach the vision radius, an obstruction, or the edge of the map - whichever is closest.

## Roof Tiles
- [ ] Roof tiles vanish when a player token is moved under them and reappear when the token is moved out from under the roof tile.

Module Packaging

Post-Release Testing