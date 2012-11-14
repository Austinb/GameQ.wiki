#GameQ Wiki
### Project Status
Version 2 has been officially released.  It was rebuilt using PHP 5.3 as its base but it will still run on PHP 5.2.17. If you have any issues operating the library please post a [new issue](https://github.com/Austinb/GameQ/issues/new).

### Requirements
* PHP 5.2 (Recommended 5.3+)

Extras you might need:
* Bzip2 - Used for A2S Compressed responses (http://www.php.net/manual/en/book.bzip2.php)
* Zlib - Used for AA3 (before version 3.2) compressed responses (http://www.php.net/manual/en/book.zlib.php)

### Information
* [[Usage & Examples v2]] - Version 2 Usage and Examples
* [[Supported Servers List v2]] - List of (un)supported servers (game & voice) for GameQ version 2.x.
* [[Donations & Support]] - If you wish to donate some money to help support this project please donate via [PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=VAU2KADATP5PU). Any amount will help. 
* [[How to Contribute]] - Info on how to add your own servers to this program and/or fix any issues.
* [[License]] - GNU v3 License information

### Known Issues & Solutions
GameQ is meant to be used by game server administrators that have direct control over or the ability to access and manage the servers and networks being used by the servers that are being queried.  Using GameQ to query other servers may not be as consistent as expected due to network routing issues and firewalls blocking query ports. For some common issues and possible solutions please see the following list:

* [[Issue: Socket open error creating socket to server]]
* [[Issue: GameQException with message length OOB]]

### Archived Sections
Old wiki pages not being updated any longer.  Left for historical reference.

* [[Supported Games List]] - List of (un)supported games for GameQ version 1.x (Not being developed, will merge pull requests).
