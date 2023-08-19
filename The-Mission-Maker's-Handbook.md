This is written to create transparency and understanding for the mission makers process
along with the quality assurance that we do to make sure the mission is up to a set standard
in several parameters. It is quite long and includes a lot of insight in how we create our
missions and some of the reasoning behind it. There are tips for sound mission design as
well as standard practices that mission makers are expected to follow.

# Modpack for creating the mission
For creating missions you need to import the baseline mission making mod preset found in
#mission-making-resources. After that, any approved content/map mods are added. No
client-side mods such as JSRS Soundmod are to be loaded to avoid dependencies. If you
choose to use a mod for mission making that isn't included in the modpack, you need to
make sure that it doesn't create any dependencies and doesn't have to be installed on the
server. See [here](https://github.com/SP-TonyB/Mission-Maker-Wiki/wiki/Modpack-Information-and-Rules) for rules regarding alterations to our standard modpack.

# Eden Vs Zeus
We allow both missions fully created in Eden and those created on the fly as Zeus (with
some preparation beforehand), and every mission created in Eden needs to have a backup
Zeus who can fix problems should they arise. Then why would you create a mission in
Eden? Eden allows for more things to be done, such as scripted events, and allows the
mission maker to take part as a player in a supporting role rather than as a Zeus exclusively.
It also provides a fairly good overview of how the mission will play out, and therefore issues
can be avoided while making the mission. If you intend to create the mission as Zeus, you
are expected to provide an overview of objectives and your vision of the mission in
comments.

# Core Concepts of Mission Making

## Objectives/Tasks
The objectives or tasks define what the players are supposed to do. There are many
different tasks you could give the players, as well as many different ways to go about making
sure the tasks and objectives work.

Defining the task can for example be done by a task module, map markers or verbal
briefings. Being clear in your communication with the players so they know how a task is
accomplished is important. If the completion of a task module is linked to a specific condition
it is important to communicate this, just the same as communicating that a map marked task
is done when x, y and z have been done.

## Presentation of Objectives

Different methods in which you can present your mission objectives to the players include the following:
* Predetermined order of objectives - which is easier to balance but takes away some of the
creative freedom of planning by Command.
* Free choice in which objectives are done and which order they are done in (having main
objectives and optional objectives) - more interesting for Command elements as well as
replayable.
* Split or concentrated friendly forces - helps to determine which assets are given and which
organisatory adaptations need to be taken, if any are needed.
* Intel based objectives - not all the information is revealed from the start, therefore Command
elements need to think quickly.
## Special Factors
One way of keeping missions fresh is by introducing special factors such as night time,
scripted features, special insertions, changing objectives mid-mission and so on. These
need to be thought out and they need to be properly weighed out. They can provide
ambiance, difficulty or just fresh ways of doing things, however they can also deduct from
the experience in several ways. Things can become too difficult, the game can break,
confusion can arise around features and so on.

## Flashpoints vs Objectives
A flashpoint is an area where AI are clustered together, usually in the form of fortifications,
bases and garrisons, with patrols nearby.
It is recommended to space out your flashpoints. AI placement areas should be at least 2km
apart (with recommended dynamic simulation settings), preferably much more. This is to
prevent flashpoints from merging unintentionally, which can turn engagements into slogs and
possibly activate too many AI at once, and to allow Command room to manoeuvre without
activating two flashpoints at once.

## AI density
The following numbers are rather conservative and will work on unoptimized, unfinished
maps (e.g. Chernarus 2035). On well-optimized maps the total number of AI can reach 150
without impacting server performance negatively, but it is advised to stick to the lower
numbers provided below. When in doubt, ask in _#mission-makers-chat_.

For simple Ops where player units are expected to stick together, keep the total number of
AI at 100 or less per flashpoint, minus AI that is always active and not hidden (e.g. an air
patrol, artillery). With QRFs and reinforcements that number should not exceed 120. For
larger, complex Ops where player units are expected to split up and tackle 2 or more
flashpoints simultaneously, keep the total number of AI at 100 or less for all flashpoints that
can be active simultaneously. Again, with QRFs and reinforcements that number should not
exceed 120.

Objectives are the goals that the players can or need to accomplish. They can be set up
using Task modules and triggers or by placing markers on the map. A Zeus can create tasks
and make them succeed or fail on the fly.

# Mission balance
Balancing an ARMA mission is not always straightforward as there are many factors that
play into the difficulty of a mission. Some factors the mission maker can directly influence,
some are more out of your hands (e.g. how well communication between player elements
works).

## Force Multipliers and Counters
Force Multipliers are units that greatly increase the firepower of a given side. E.g. MBTs,
attack helicopters, artillery. Counters are units designed to take out specific targets
effectively and efficiently. E.g. attack helicopters vs. vehicles in general (depending on
loadout, vs. MBTs, infantry, and/or helicopters). When used correctly, CAS in players' hands
can soften enemy resistance and make the infantry's job easier or even manageable at all.
However, CAS can also turn flashpoints into cakewalks if there are no counters to them to
begin with. Ideally, CAS needs infantry to disable enemy AA so it can engage targets that
infantry are vulnerable to (like IFVs and artillery). Finding the right balance is the key.
## Recon and Intel
There are several options for the mission maker on how to provide intel to the players, and
how reliable it is. He can also have the players be responsible for their intel to a large degree
by providing them with recon units.

Intel can be provided in the form of a briefing document published before the mission is
played (e.g. as a Google Doc or a PDF), as a briefing document accessible inside the game,
or verbally during the command briefing by the mission maker.

Recon data can also be provided by the mission maker using pre-placed markers, including
timestamps or info about reliability/accuracy of the data (e.g. satellite data using thermal
imagery that is 12 hours old, recon drone data using visual identification only that is up to
date).

Player recon can likewise be done before the regular mission starts (usually 1-2 hours early),
and/or during the mission with appropriate equipment. Pre-Op recon runs the risk of
unintentionally triggering QRFs, this can be mitigated or avoided with special trigger
conditions. However, the mission maker can also set up QRFs specifically to hunt player
recon units.

## AI Information Sharing
An important factor in having AI units work together effectively is in providing them with
radios for sharing information on player targets, a feature that is provided by LAMBS but isn’t
active for infantry by default. Artillery spotters on foot and mortar crews need this to work
together effectively. To enable it, either double-click on a group or on a unit to open their
attributes, scroll down to Object: LAMBS Danger.fsm, and enable “Has Radio”.

# Setting Up Your Mission

## Layers
It is strongly recommended to use layers in the Editor to sort and organize the units and
props placed in the Editor. Layers are basically folders that can be named and also be set so
their contents can't be edited (thus preventing accidental deletions) and/or hidden from view.
The Show / Hide module can be set to apply to a layer so you don't need to sync it manually
to each unit.

To create a layer, open the Entities tab in the left-hand side of the Editor (or hit the "e" key).
Select the units you want to create a layer for and click New Layer (the symbol is a folder
with a plus sign). Arma will name the layer automatically (Layer #), rename it by simply
double-clicking the layer.

Units are placed in a layer either by selecting them and then clicking New Layer, or by selecting them and dragging-and-dropping them into an existing layer in the Entities tab. The following layer structure is recommended:
* Mission modules - for Game Master, Headless Client, Cover Map.
* Tasks/Objectives - for props and units (with their associated modules) related to a
given task/objective. If using Create Task and Set Task State modules, these and
their associated triggers go here as well. Using a sub-layer for props such as
sandbags, walls, bunkers etc. is recommended for each task, objective or area.
* QRFs - for Show / Hide modules with their associated triggers. Units with their
associated modules should go into a sub-layer.
! Don't place Show / Hide activation triggers into layers hidden by Show / Hide
modules !
* Players - for playable units, player vehicles, resupplies. Using sub-layers for vehicles,
resupplies, props (e.g. player base buildings) is recommended.
* QA Passes - Comments from QA will be placed here and organized into sub-layers.
* Changelog - Recommended to document changes done by the mission maker
between revisions. This can also be placed directly in QA Passes or in a sub-layer
there.

## Editor settings
<details>
<summary><H3>Attributes - General</H3></summary>
Under ATTRIBUTES in the menu bar, hit Multiplayer. Apply the following options:

```
* Under Presentation give your mission the proper title and mark your authorship. You can set how the INDNFOR
(Independents) stance towards BLUFOR and REDFOR at the start of the mission with the icons at the bottom.

* Under Misc check "Editable Objects (Zeus)".

* Make sure "Binarize Scenario File is UNCHECKED
```

</details>

<details>
<summary><h3>Attributes - Environment</h3></summary>
Under ATTRIBUTES in the menu bar, hit Environment. Apply the following options:
```
*Under Date, set Time. For a daylight mission, leave at least 4 hours of daylight, preferably
more. Expect the mission to be up for  around1 hour before OP start, therefore you need to plan
the time you set, or pause time progression in Zeus on startup if dawn/dusk is a key
component.
*Use Fog sparingly and with great care, as it can cause massive FPS loss for players. Recommend not setting it at more than 10%.
```

</details>

<details>
<summary><h3>Attributes - Multiplayer</h3></summary>

Under ATTRIBUTES in the menu bar, hit Multiplayer. Apply the following options:

**Type**
```
* Game Type: Zeus
* Min Players: 0
* Max Players: Set equal to player slots.
```
**Lobby**
```
* Uncheck "Enable AI".
```
**Respawn**
```
* Respawn Settings: "Respawn on Custom Position"
* Checkmark on "Select Respawn Position".
* Set "Respawn Delay" between 3 and 10 seconds.
* Checkmark on "Subtract tickets upon death".
* Make sure "Allow Manual Respawn" is checked.
* Checkmark on "Save Loadout".
* Respawn Tickets: For players' side, recommend 1 ticket per player for an easy mission, 1
ticket per 2 players for a moderately difficult mission, or 1 ticket per 3 players for a difficult
mission.
```
**Revive**
```
* Revive Mode: Disabled.
```

</details>
<details>
<summary><h3>Attributes - Performance</h3></summary>
Under ATTRIBUTES in the menu bar, hit Performance. Apply the following options:

**Garbage Collection**:
 As a guideline, 2 different settings are provided below.
- Aggressive settings, prioritize performance over immersion. E.g. wrecks may vanish in
vicinity of players so they can't be used for cover.
```
 Minimum distance: Recommend leaving at 0.

 Character Corpses
  * Mode: All scenario objects or Only objects that cannot respawn.
  * Limit: Recommend 15.
  * Min Delay: Recommend 5 seconds (00:00:05).
  * Max Delay: Recommend 5 minutes (00:05:00).

 Vehicle Wrecks
  * Mode: All scenario objects or Only objects that cannot respawn.
  * Limit: Recommend 5.
  * Min Delay: Recommend 5 seconds (00:00:05).
  * Max Delay: Recommend 5 minutes (00:05:00).
```
* Relaxed settings, prioritize immersion over performance. E.g. wrecks may be used for
cover and will only vanish when players are further away.
```
Minimum distance: 500 or more.

Character Corpses
  *Mode: All scenario objects or Only objects that cannot respawn.
  *Limit: Recommend 50.
  *Min Delay: Recommend 15 minutes (00:15:00).
  *Max Delay: Recommend 60 minutes (01:00:00).

Vehicle Wrecks
  *Mode: All scenario objects or Only objects that cannot respawn.
  *Limit: Recommend 25.
  *Min Delay: Recommend 15 minutes (00:15:00).
  *Max Delay: Recommend 60 minutes (01:00:00).
```

* Dynamic Simulation
```
Enable Dynamic Simulation: Checked.

Activation Distance Settings
  * Characters: Recommend 1000-1200m, but depends on map, terrain in mission area, visibility (lines of sight, fog).
  * Manned Vehicles: As above, or 1500-3000m, depends on player assets (ATGMs, attack helicopters), 
    map, terrain in mission area, visibility (lines of sight, fog).
  * Props: Recommend 100-250m.
  * Empty Vehicles: Recommend half of Manned Vehicles setting.

Activation Distance Modifiers
  * Is Moving: Recommend 1x.
  * Limit by View Distance: Checked.
```
</details>
<details>
<summary><h3>Preferences</h3></summary>

Under SETTINGS in the menu bar, hit Preferences:
```
Binarize New Scenario Files needs to be unchecked.
```
</details>

## Optional - Addon Options

* Mod setup should be done after importing the settings files. Click Settings in the menu bar,
then Addon Options.
* Make sure MISSION is selected at the top, then hit the IMPORT button on the bottom left,
copy-paste the latest ACE Settings from #mission-makers-resources. Some settings you
as a mission maker can change, however have a dialogue with the QA team about what you
are altering.
* Do the same under the SERVER tab.

## Mission Modules
### Place Zeus Entity
On the right side under Assets, make sure you are in the F5 mode (Systems) and then
select the MODULES submenu (gear wheel symbol)
Open the Zeus Subsection at the bottom and place a Game Master module into the world
(any place will do).

Double-click on placed module to open its details, under Owner (NOT NAME!) add
"#adminLogged" to enable the admin to enter Zeus mode. That way an admin can assist or
replace you if something goes wrong (e.g. an Internet outage, TFAR Zeus bug).
Select "All addons (including unofficial ones)" to enable access to everything included in the
modpack.
Add a separate Game Master module for your Steam profile. To do this, copy your Steam
UID (found in the URL of your Steam profile) and paste it into the Owner field. Name it
"Zeus_<your name>".
If you do not want a physical presence in the game at all, activate Forced Interface.
### Place Headless Client Module
On the right side under Assets, select LOGIC ENTITIES submenu (flag symbol).
Open the Virtual Entities Subsection at the bottom and place a Headless Client module into
the world (any place will do).
Double-click on placed module to open its details, under Variable Name enter "hc" and check
Playable.

### Respawn Position(s)
On the right side under Assets, make sure you are in the F5 mode (Systems) and then
select the MODULES submenu (Gearwheel Symbol).
Open the Multiplayer Subsection and place a Respawn Position where you want
respawns to happen.
Double-click on the placed module to open its details.
Leave the Variable Name at the top blank.
Name is whatever you like, e.g. HQ, Base.
Type: Infantry
Side is whatever side the players are, e.g. BLUFOR, OPFOR.
Show to: Everyone or The side and its allies (for TvT scenarios)
Notification: Enabled
You can set up multiple respawn positions, either in the Editor or via the Zeus interface.
Every respawn needs its own UNIQUE (!) Name or Variable Name.
If you add a respawn position via scripting, e.g. in a unit's Init field, the Variable Name is
respawn_<side>_<name>, e.g. respawn_west_FOB. Respawn scripts (using the function) don't work together with respawn modules!

### Optional: Cover Map
The Cover Map module places an overlay on the map that darkens everything outside of the
module's area. This is useful to define the mission's AO. It is recommended to set the
boundaries generously, e.g. don't have the boundary begin just 1 km away from an objective.
## Reserve area
Establish a Zeus reserve area away from the AO. Copy all player vehicles (minus any
scripted respawn points) and supply boxes, and paste them into the reserve area. Why
should you do that? To quote MadLetter's wisdom on player assets:

“ARMA Rule #1: Even if you have something that can respawn, you still place extra copies
because at some point the respawn script may fuck up and end in an explosive loop and
then you are fucked. Unless you were smart and pre-un-fucked yourself by placing extra
copies.”


