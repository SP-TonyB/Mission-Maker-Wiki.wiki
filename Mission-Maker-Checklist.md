# Overview

This checklist is intended to assist you with making sure all settings are correct before you send a mission for QA Testing. This makes the process much easier for the QA Tester and will prevent many issues that they will be checking for.

# File Name

The file name is standardised and provides several points of information separated by underscores. Construct the filename according to the examples below.

| Information | Example |
| --- | --- |
| 3 letter name tag of the mission maker (give yourself a unique one if it's your first mission with us) | MAD, NUB, FLO |
| ONLY CAMPAIGNS: Campaign number, mission number | c01_m01  |
| Side, faction (use BLUF, RED, GRE)  | BLU_NATO  |
| Era: (35 =2035; 2k =2000s; 90 =1990s; 80 =1980s etc.) | 2K
| Mission Name | OP_Last_Light |
| Revision number, starting with Rev0 for the initial version | Rev0; Rev1 |

This would result in:

MAD_c01_m01_BLU_NATO_2K_OP_Light_Light_rev0

When QA has been done, it will be returned to you as follows:

MAD_c01_m01_BLU_NATO_2K_OP_Light_Light_rev0_QA_NUB

# Editor Settings

## Attributes - General 
* INDFOR Alignment towards BLUFOR and REDFOR is set correctly for your scenario

## Attributes - Environment
* Time is right for the setting, expect the mission to be up for ~40 minutes before start and
therefore make sure that a night op does not get too light and a daytime op not too dark
(unless planned)
* Fog is not too thick.

## Attributes - Multiplayer

### Type
* Game Type: Zeus
* Min Players: 0
* Max Players: Set equal to player slots.

### Lobby
* Summary.
* "Enable AI" is unchecked

### Respawn
* Works

### Revive
* Revive Mode: Disabled

## Attributes - Performance
### Garbage Collection
* Enabled and changed to working settings.

### Dynamic Simulation
* Enabled and set to appropriate settings.
* “Is moving” set to 1x.

## Preferences
* Binarize New Scenario Files unchecked.

# Mission Modules
## Zeus Entity
* Game Master module with #adminLogged, and a Game Master module with mission maker's Steam UID.

## Headless Client Modules
* One playable headless client module is present, with the correct variable name hc
##Respawn Position(s)
* Respawn positions for players and vehicle assets are present and work.

## Optional - Cover Map
* Cover map module defines the AO.

# Object and unit attributes
## Props
* Correct damage and simulation settings are used for props. Targets to be neutralized from
afar, flags and other objects that move and need to be seen moving from outside the
dynamic simulation area are the only props that are to have normal simulation modes. The
rest should be either dynamic simulation or disabled simulation depending on the prop.

## Units
Dynamic simulation should be enabled for all AI units.
Exceptions are:
* Units synced to Show/Hide modules. Only the group leader may be synced to the module.

* Artillery that is always active.

* Long-range SAM + Radar that are always active.

* Air assets

## Player units:
* Playable enabled.
* Check traits (medic, engineer) both under Unit Traits and ACE Options.
* Role descriptions are accurate.
* Squad leaders have @Callsign after his role description, for example "Squad Leader@THOR".
* Loadouts are checked through.
* [DLC dependencies are checked](https://community.bistudio.com/wiki/Arma_3:_DLC_Restrictions)
Not all Scarlet Pigs players own the APEX DLC and only a minority owns CONTACT, thus it
is recommended to include equipment from these DLCs for player use sparingly or not at all.
## Player vehicles and supplies:
* Logistics have enough space for full resupplies. Might require tweaking the attributes.
* Attached assets have logistics to refuel, rearm and repair them.
* Enough supplies are provided.
* Check if supply boxes can be carried or dragged - If not reduce weight of their inventory.
* The mission maker's vision for how reinserts and rearms are available and to be used is
presented.


# Systems
* Modules are synced.
* Show/hide modules work and are synced correctly.
* All triggers are tested in a LAN server (to be tested on the actual server too).
* Not too many triggers are present (50 is our soft cap) due to network and server performance - also consider if you can reduce the frequency with which the trigger checks for activation.

# AI
* Flashpoints are spaced so that a player between them does not activate both.
* No more than 100-120 (150 for well optimized maps) AI are active at a time. Account for
planned splits of the player force.
* AI have waypoints or are synced to LAMBS modules.
* Patrol routes work.
* Statics are in positions which are not too mean or unrealistic. Neither are they going to fall over.

# Script files
* Any script files intended to be included as part of the mission are placed in the correct MPMissions folder - A list of useful scripts can be found [here]()