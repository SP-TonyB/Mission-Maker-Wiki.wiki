# AAR

We have access to AAR through OCAP. As the mission maker it is your responsibility to run the AAR command at the end of your mission.

Maps need to be manually uploaded to it for them to show up. This is something you need to message Ridder about if the map is not one we normally use.

At the end of the mission, you can save the AAR using the standard mission complete feature in Zeus or manually save using the script command on server side below. This option can be found in the Zeus module browser under "Development Tools" > "Execute Code" 

`["OPFOR Wins. Their enemies suffered heavy losses!"] call ocap_fnc_exportData;`

Or if you want to save the recording with a custom tag you can filter out in the recording selection menu on the AAR (Keep in mind east here just shows the winning side of the mission. Likely just set it to whatever the player side is.)

`[east, "OPFOR Wins. Their enemies suffered heavy losses!", "TAG_HERE"] call ocap_fnc_exportData;`

