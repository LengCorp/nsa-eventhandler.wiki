#nsa_eventhandler wiki!

##Introduction
nsa_eventhandler is the repository for the alarm-signal handler unit for the NSA UNO. That is the link between the database in the nsa_homepage's database and the nsa_arduino

To build the project you will need 3 things:

* An machine running linux. We used a raspbberry pi 2 but it should work with other machines running linux too.
* An mysql-database to write to and read from. 
* Telldus-core installed and functioning.

***And here is the wiring:***

##The code
The project contains 2 C files (.c), one file to compile it (compile.sh) files:

* [main.c](https://github.com/LengCorp/nsa-eventhandler/wiki/main.c) - Contains the Telldus-core communication for the eventhandler system.
* [sql.c](https://github.com/LengCorp/nsa-eventhandler/wiki/sql.c) - Contains the mysql communication for the eventhandler system.  
* [compile.sh](https://github.com/LengCorp/nsa-eventhandler/wiki/compile.sh) - Contains a command that compiles [main.c](https://github.com/LengCorp/nsa-eventhandler/wiki/main.c) and [sql.c](https://github.com/LengCorp/nsa-eventhandler/wiki/sql.c) so you can run the eventhandler-system.

##Basic concept
This project is supposed to work as an eventhandler that recieves data from the nsa-arduino-system that either states that the arduino-system still is there or that the system has been triggered. We will receive a "still here" message every 4 seconds. 
###There are two indata states:
* 90 degrees - This is the "Still here" that states that the unit has not lost contact.
* -27 - the alarm is triggered and we write to the database and say that the alarm is triggered and then wait until alarm-reset. 
