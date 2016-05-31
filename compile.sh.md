##Introduction
This is the compile file of the project that contains the correct way to compile the nsa-eventhandler project. 
```sh
gcc main.c $(mysql_config --cflags) -o main $(mysql_config --libs) -Wall -ltelldus-core
```
###what does what
These parts of the code prints the needed libraries and flags for you to use the MySQL API in C.

```sh
$(mysql_config --cflags)
```
```sh
$(mysql_config --libs)
```
The following parts makes it possible to use the Telldus-core API in C.
```sh
-Wall -ltelldus-core
```