# GameQ Supported Servers List Version 2
## Supported Game Servers
All games listed here should be working with the latest versions.  If not please [[let us know|https://github.com/Austinb/GameQ/issues/new]]!

List format: Game Name (Protocol(1)) - Relevant notes or information

* 7 Days to Die (A2S) - Server query port is server port + 1
* Age of Chivalry (A2S)
* Alien Swarm (A2S)
* America's Army (Gamespy v2) - Server query port is server port + 1
* America's Army 3 (A2S) - Default server query port is 27020, (Pre 3.2 = 39300)
* Armed Assault (Gamespy v2)
* Armed Assault 2 (Gamespy v2)
* Armed Assault 2: Operation Arrowhead (A2S)
* Armed Assault 2: DayZ Mod (A2S)
* Armed Assault 3 (A2S) Server query port is server port+1
* Brink (A2S) - Server query port is server port+1
* Battlefield 1942 (Gamespy v1) - Default server query port is 23000
* Battlefield 2 (Gamespy v3) - Default server query port is 29900, Is Gamespy v3 but challenge is not required
* Battlefield 2142 (Gamespy v3) - Default server query port is 29900
* Battlefield 3 (Custom) - Server default query port is client connect port + 22000
* Battlefield 4 (Custom) - Server default query port is client connect port + 22000
* Battlefield Bad Company 2 (Custom) - Default server query port is 48888
* Battlefield Bad Company 2: Vietnam (Custom) - Default server query port is 48888
* Battlefield Hardline (Custom) - Server default query port is client connect port + 22000
* Battlefield Vietnam (Gamespy v2) - Default server query port is 23000
* Call of Duty (Quake 3)
* Call of Duty 2 (Quake 3)
* Call of Duty 4 (Quake 3)
* Call of Duty: Modern Warfare 3 (A2S) - Note about Ports: The client connect and query ports can be the same or not. The query port can be changed via the server's command line. 
* Call of Duty: United Offensive (Quake 3)
* Call of Duty: World at War (Quake 3)
* Counter-Strike 1.5 (A2S)
* Counter-Strike 1.6 (A2S)
* Counter-Strike: Condition Zero (A2S)
* Counter-Strike: Source (A2S) 
* Crysis (Gamespy v3)
* Crysis 2 (Gamespy v3)
* Crysis Wars (Gamespy v3)
* DayZ Standalone (A2S) - Standalone version of Armed Assault 2: DayZ Mod
* Day of Defeat (A2S)
* Day of Defeat: Source (A2S)
* Doom 3 (Doom 3)
* Enemy Territory: Quake Wars (Custom)
* F.E.A.R. (Gamespy v2)
* Fortress Forever (A2S)
* Garry's Mod (A2S)
* Ghost Recon: Advanced Warfighter (Gamespy v2)
* Ghost Recon: Advanced Warfighter 2 (Gamespy v2)
* Gore (Gamespy v1)
* Half Life Deathmatch (A2S)
* Half Life 2: Deathmatch (A2S)
* Homefront (A2S)
* Insurgency (A2S) - Compressed Response(s): Rules
* Just Cause 2 Multiplayer (A2S) - No map available due to server response
* Killing Floor (Unreal 2)
* Left 4 Dead (A2S)
* Left 4 Dead 2 (A2S)
* Mafia 2 Multiplayer (Custom) - Query port is server_port + 1
* Medal of Honor: Allied Assault (Gamespy v1) - Query port = server port + 97. [Reference](http://www.modtheater.com/threads/mohaa-server-query-ports-need-information.35334/)
* Medal of Honor: Spearhead (Gamespy v1) - Query port = server port + 97. [Reference](http://www.modtheater.com/threads/mohaa-server-query-ports-need-information.35334/)
* Medal of Honor Warfighter (Custom) - Default server query port is 25200, protocol is same as Battlefield 3's protocol
* Minecraft (Gamespy v4) - Requires Minecraft 1.8+ server.properties must have enable-query=true & query.port=25565 (or some open port). See: https://github.com/xPaw/PHP-Minecraft-Query
* Minecraft (Minequery) - Requires [Minequery plugin](https://github.com/vexsoftware/minequery/downloads). See also [plugin info](http://forums.bukkit.org/threads/dev-minequery-1-5-a-query-server-that-responds-with-server-info-1185.1358/)
* Multi Theft Auto (ASE)
* Natural Selection (A2S)
* Natural Selection 2 (A2S) - Server query port is server port+1
* Quake 2 (Quake 2)
* Quake 3 (Quake 3)
* Quake 4 (Doom 3)
* Red Orchestra: Ostfront 41-45 (Gamespy v1) - Server query port is server port+10
* Red Orchestra 2 (A2S) - Server query port is 27015
* Return to Castle Wolfenstein (Quake 3)
* Rust (A2S) - Server query port is server port+1
* San Andreas Multiplayer (Custom) - Player information will not be returned if count is over 256. [Info](http://wiki.sa-mp.com/wiki/Query_Mechanism#Limitations)
* Soldat (ASE)
* Soldier of Fortune 2 (Quake 3)
* Starbound (A2S) - Appears it may use old challenge request, still testing.  No player or rule information available currently.
* Team Fortress Classic (A2S)
* Team Fortress 2 (A2S)
* Teeworlds (Custom)
* Terraria (Tshock) - Server query port = game_port + 101
* The Ship (A2S)
* Tribes 2 (Custom)
* Unreal Tournament (Gamespy v1)
* Unreal Tournament 3 (Gamespy v3) - Default port 6500
* Unreal Tournament 2004 (Unreal v2) - Server query port is server port+10
* Warsow (Quake 3)
* Wolfenstein Enemy Territory (Quake 3)
* Zombie Master (A2S) - Compressed Response(s): Rules
* Zombie Panic: Source (A2S)

A game server you want not listed here?  Fork and make your own or [[request it to be added|https://github.com/Austinb/GameQ/issues/new]].

## Supported Voice Servers
All servers listed here should be working with the latest versions. If not please [[let us know|https://github.com/Austinb/GameQ/issues/new]]!

List format: Voice Server Name (Protocol(1)) - Relevant notes or information

* Mumble (Custom) - Default query port is 27800
* Teamspeak 2 (Custom)
* Teamspeak 3 (Custom)
* Ventrilo (Custom) - Version 3.0.3+

A voice server you want not listed here?  Fork and make your own or [[request it to be added|https://github.com/Austinb/GameQ/issues/new]].

## Pending/Testing Game Servers
List of servers looking to support

List format: Game Name (Protocol(1)) - Relevant notes or information

* Aliens vs Predator 2 (Gamespy v1) - Class added but need public server to test
* Frontlines: Fuel of War (Custom) - Server query port is server port+2. Need server to test player info.
* Red Faction (Custom) - Class added but need public server to test
* Rune: Halls of Valhalla
* Savage: The Battle for Newerth
* Shattered Horizons (A2S)
* Synergy Mod (A2S)
* Star Wars Battlefront II
* Star Wars Jedi Knight II: Outcast
* Star Wars Jedi Knight: Jedi Academy
* Star Wars: Republic Commando
* Tom Clancy's Rainbow Six 3: Ravenshield (Unknown)
* Tribes (Custom)
* Tribes: Vengeance (Gamespy v2)

## Pending Voice Servers
List of servers looking to support

* Mohawk

## Unsupported Game & Voice Servers
* Breach - No info available
* Call of Duty: Black Ops - Requires server login to get info, need server to test with.
* Far Cry (ASE) - Too old
* Far Cry 2 (ASE) - Too old
* Unreal Tournament 2003 (Unreal v2) - Server query port is server port+10, No servers available for testing

### Footnotes
1. Protocol Types
    * A2S - [Valve Source Engine](https://developer.valvesoftware.com/wiki/Server_queries) Based Games (AKA Source)
    * ASE - All-seeing Eye
    * Custom - Uses a custom query protocol for the specific game only.
    * Gamespy vX - Specific Version of the GameSpy Query Protocol (Note: v3 seems to be the same as v4)
    * Minequery - [Minequery plugin](https://github.com/vexsoftware/minequery/downloads)
    * Quake X - Specific version of the Quake Query Protocol
    * Tshock - [Tshock plugin](https://tshock.atlassian.net/wiki/display/TSHOCKPLUGINS/Home)
    * Unreal X - Specific version of the Unreal Query Protocol


