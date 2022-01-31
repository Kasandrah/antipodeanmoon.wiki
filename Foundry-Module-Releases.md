This page describes the steps required to release a new or updated module to Foundry.

# Pre-Release Testing
The following tests must be performed prior to packaging a Foundry module for release.

## Wall Controls
Explore the map using a player login and the Wall Controls layout.
- [ ] Open and close all the doors. Ensure the player token can fit through all open doors. All locked doors must remain closed and impassable and provide a door rattle sound when trying to open them.
- [ ] Check the player token cannot traverse through bidirectional walls from either side. The player token should only be able to pass through one-way walls from the open side and not from the closed side.  

Module Packaging

Post-Release Testing