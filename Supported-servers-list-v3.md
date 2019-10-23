## Supported Game Servers
List format: Game Name (Protocol(1)) - Relevant notes or information

* 7 Days to Die (A2S) - Server query port is server port + 1
* America's Army 3 (A2S) Version 3.2+ - Default server query port is 27020
* America's Army: Proving Grounds (A2S)
* ARK: Survival Evolved (A2S) - Server default query port is client connect port + 19238
* Armed Assault 2: Operation Arrowhead (A2S)
* Armed Assault 2: DayZ Mod (A2S)
* Armed Assault 3 (A2S) - Server query port is server port + 1
* Battalion 1944 (A2S) - Server query port is server port + 3
* Battlefield 1942 (Gamespy v1) - Default server query port is 23000
* Battlefield 2 (Gamespy v3) - Default server query port is 29900, Is Gamespy v3 but challenge is not required
* Battlefield 3 (Custom) - Server default query port is client connect port + 22000
* Battlefield 4 (Custom) - Server default query port is client connect port + 22000
* Battlefield Bad Company 2 (Custom) - Default server query port is 48888
* Battlefield Hardline (Custom) - Server default query port is client connect port + 22000
* Call of Duty 2 (Quake3)
* Call of Duty 4 (Quake3)
* Call of Duty: Modern Warfare 3 (A2S) - Server default query port is client connect port + 2
* Conan Exiles (A2S)
* Counter-Strike 1.5 (A2S)
* Counter-Strike 1.6 (A2S)
* Counter-Strike 2d (Custom) - Server default query port is the same as client connect port
* Counter-Strike: Condition Zero (A2S)
* Counter-Strike: Global Offensive (A2S) 
* Counter-Strike: Source (A2S) 
* Dark and Light (A2S) - Server default query port is client connect port + 19238
* DayZ Standalone (A2S) - Standalone version of Armed Assault 2: DayZ Mod
* Day of Defeat (A2S)
* Day of Defeat: Source (A2S)
* Days of War (A2S)
* Empyrion - Galactic Survival (A2S) - Server query port is server port + 1
* Enemy Territory: Quake Wars (Custom)
* Fortress Forever (A2S)
* Frontlines: Fuel of War (Custom) - Server query port is server port + 2. Player info unavailable.
* Garry's Mod (A2S)
* GRAV Online (A2S)
* GTA 5: FiveM - [https://fivem.net/](https://fivem.net/) (Custom)
* Half Life 2: Deathmatch (A2S)
* Just Cause 2 Multiplayer (Gamespy 3)
* Killing Floor (Unreal 2)
* Killing Floor 2 (A2S) - Server default query port is client connect port + 7777
* Left 4 Dead (A2S)
* Left 4 Dead 2 (A2S)
* Lost Heaven (Custom) - Server query port is client port + 1
* Medal of Honor Allied Assault - Server query port is client port + 97
* Minecraft (Gamespy v3) - Requires Minecraft 1.8+ [Reference](https://github.com/xPaw/PHP-Minecraft-Query). Requires server settings: *enable-query=true* & *query.port=25565*
* Minecraft PE/BE (Gamespy v3) - Default server query port is 19132
* Multi Theft Auto (ASE)
* Natural Selection 2 (A2S) - Server query port is client port + 1
* PixARK (A2S) - Server default query port is client connect port + 19238
* Project Reality: Battlefield 2 (Gamespy v3) - Default server query port is 29900.
* Quake 2 (Quake 2)
* Quake 3 (Quake 3)
* Quake Live (A2S)
* Red Orchestra 2 (A2S) - Server query port is 27015
* Rising Storm 2 (A2S) - Server query port is 27015
* Rust (A2S)
* San Andreas Multiplayer (Custom) - Player information will not be returned if count is over 256. [Info](http://wiki.sa-mp.com/wiki/Query_Mechanism#Limitations)
* Soldat (ASE) - Server query port is server port + 123
* Space Engineers (A2S)
* Squad (A2S) - Server query port is server port + 19378, query port can be defined by server
* Starmade (Custom)
* Star Wars Jedi Knight II: Outcast
* Star Wars Jedi Knight: Jedi Academy
* Team Fortress 2 (A2S)
* Teeworlds (Custom)
* Terraria (Tshock) - Server default query port is client connect port + 101
* The Forrest (A2S) - Sever query port is server port + 1
* The Ship (A2S)
* Tibia (Custom) - Server query response is XML
* Unturned (A2S) - Server query port is server port + 1
* Unreal Tournament (Gamespy v1) - Server query port is server port + 1
* Unreal Tournament 3 (Gamespy v3) - Default port 6500
* Unreal Tournament 2004 (Unreal v2) - Server query port is server port + 10
* Warsow (Quake 3)
* Wurm Unlimited (A2S) - Server query port seems to be 27016 regardless of the client port

Don't see your game on the list?  Many games from GameQ [v2](Supported-servers-list-v2) were not ported to version 3.  If you wish you have a game added back please open up a [new issue](https://github.com/Austinb/GameQ/issues/new).  If you want to request multiple games please open a new issue for each game request. Better yet build the class and tests yourself and submit a pull request.  More information available in the [contributing](Contributing) section. 

## Supported Voice Servers
List format: Game Name (Protocol(1)) - Relevant notes or information

* Mumble (Custom) - Default query port is 27800
* Teamspeak 2 (Custom) - Default query (master) port is 51234
* Teamspeak 3 (Custom) - Default query (master) port is 10011
* Ventrilo (Custom) - Version 3.0.3+

### Footnotes
1. Protocol Types
    * A2S - [Valve Source Engine](https://developer.valvesoftware.com/wiki/Server_queries) Based Games (AKA Source).  This also includes [Steamworks](http://www.steampowered.com/steamworks/)
    * ASE - All-seeing Eye
    * Custom - Uses a custom query protocol for the specific game only.
    * Gamespy vX - Specific Version of the GameSpy Query Protocol
    * Quake X - Specific version of the Quake Query Protocol
    * Unreal X - Specific version of the Unreal Query Protocol


