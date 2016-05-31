##Introduction
This is the sql-communication file of the project, this file contains the following methods
* createConnectionSQL
* sendTriggerToSQL
* getLastTriggerFromSQL
* triggerdLoop

##What happens here

###Connecting to MySQL-server
The following code establishes a connection with the MySQL-database. the program will shutdown if the connection failed to establish, You will get an error-code that will describe the problem if this happenes. 
```C
static MYSQL *connection;

/**	
 *  creates connection to NSA-SQL Database
 *  if it doesnt work the program will close because 
 *  there is no need for it tu be running without the SQL connection.
 */
void createConnectionSQL(){
    connection = mysql_init(NULL);
    if (mysql_real_connect(connection, "localhost", "simon", "lammkott","nsa-uno-db", 0, NULL, 0) == NULL) {
    	fprintf(stderr,"fail connection\n\n %s [%d]\n",mysql_error(connection), mysql_errno(connection));         
        mysql_close(connection);
	exit(1);
    }
}
```

###Reading data from database
The following code reads the latest entry in the event-table in the database and returns what ID the event had.
Here is the code:
```c

/** 
 *  fetches the last trigger type from database and returns it
 *  returns event type if successful or -1 if fail or NULL.
 */
int getLastTriggerFromSQL(){
    
    if(mysql_query(connection, "SELECT type FROM event ORDER BY id DESC LIMIT 1;")){
	fprintf(stderr,"fail connection\n\n %s [%d]\n",mysql_error(connection), mysql_errno(connection));
	mysql_close(connection);
	exit(0);
    }
    MYSQL_ROW row;
    MYSQL_RES *result = mysql_store_result(connection);
    
    if((row = mysql_fetch_row(result))){
	int  resultvalue = atoi(row[0]);
	mysql_free_result(result);
	return resultvalue;
	
    }
    mysql_free_result(result);
    return -1;
}
```
###Writing data to database
The following code writes a trigger to the database. This code will only be run if the alarm has been triggered.
Here is the code:
```c
/**	
 *  sends data to NSA-SQL Database
 *  if it doesnt work the program will close because 
 *  there is no need for it to be running without the posibility to send data SQL.
 */
void sendTriggerToSQL(){
    if(mysql_query(connection, "INSERT INTO event(type) VALUES(3)")){
	fprintf(stderr,"fail connection\n\n %s [%d]\n",mysql_error(connection), mysql_errno(connection));
        mysql_close(connection);
        exit(0);
    }
}
```
###Loop for when triggered
The following code runs when the alarm has been triggered after we have sent a trigger with sendTriggerToSQL.
It checks if the value from getLastTriggerFromSQL has been changed since we sent the trigger. it breaks out of the loop if it has been changed.
```c
void triggerdLoop(){
    while(1){
	int value = getLastTriggerFromSQL();
	if(value!=3 && value!=-1){
	    return;
	}
	sleep(2);
    }
}
```