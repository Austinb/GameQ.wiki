### Available Options
* timeout - Default: 3 seconds. Amount of time a server has to respond to a query before assuming the server is offline.
* debug - Default FALSE. When TRUE the program will exception out if there is an error with any of the servers being queried. When FALSE any server specific exceptions are ignored and that server is assumed to be offline and returned as such.

### Available Filters
* Normailise - Normalize all of the common data across game servers.  For example this filter will always return keys such as gq_online, gq_address, gq_hostname, etc...
* Stripcolor - Mainly used to strip special characters in a player's name which changes the color of the text within the game. Mainly found in Quake and Unreal based games. When this filter is applied it returns the player's name as plain text.

## Examples