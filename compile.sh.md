##Introduction
This is the compile file of the project that contains the correct way to compile the nsa-eventhandler project. 
´´´sh
gcc main.c $(mysql_config --cflags) -o main $(mysql_config --libs) -Wall -ltelldus-core
´´´