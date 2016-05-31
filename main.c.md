##Introduction
This is the Telldus-communication file of the project, this file contains the following methods
* sensorEvent
* registerTelldus
* qTelldus
* main

##What happens here

###main
The following code initializes the program, and creates a loop that keeps the program running and removes uneeded queued data from Telldus when coming back from the interrupt created by the Telldus-core.

Here is the code:
```c

int main(void) {
    printf("starting up...\n");
    createConnectionSQL();
    
    //Register for callback
    registerTelldus();
    printf("Done \n");
    //Our own simple eventloop
    
    while(1) {
	if(!paused){
	    sinceLast+=1;
	    if(comingFromCallback){
		sinceLast = 0;
		comingFromCallback = 0;
	    }
	    if(sinceLast > 5){
		sendTriggerToSQL();
		triggerdLoop();
	    }
	}
	sleep(1);
    }
    
    
    //Cleanup
    
    qTelldus();
    mysql_close(connection);
    
    return 0;
}
```

###registerTelldus
The following code reigsters that we want to use the Telldus-core and etablishes the communictation, and then saves the id for the callback we get from establishing.
```c

void registerTelldus(){
    tdInit();
    callbackId = tdRegisterSensorEvent((TDSensorEvent)&sensorEvent, 0);
}
```
###qTelldus
The following code closes the communication between our program and the Telldus-core with the help from the callback id.
```c

void qTelldus(){
    tdUnregisterCallback(callbackId);
    tdClose();
}
```
###sensorEvent
The following code runs when we get data from telldus-core. The data is filtered so only the data from our unit-id is read. 
The Code sees if the data comes from the unneeded queue with old messages we talked about earlier, If the messages are not  the queue it checks if it is a "Still here" message or if the alarm has been triggered.

if it is the alarm triggered we call the getLastTriggerFromSQL to see if the alarm is on, and then sendTriggerToSQL triggerdLoop if the alarm is on.

if it was the "Still here" message it sets the time since last "still here" message to 0.
```c

void WINAPI sensorEvent(const char *protocol, const char *model, int sensorId, int dataType, const char *value, int ts, int callbackId, void *context) {
    //prints when not equal to  90, so not cool
    if(sensorId != 187)
	return;	
    
    if(strcmp("90.0",value) && !comingFromCallback){
	comingFromCallback = 1;
	
	paused = 1;
	//tdUnregisterCallback( callbackId );
	if(getLastTriggerFromSQL() == 1){
	    sendTriggerToSQL();
	    triggerdLoop();
	}
	paused = 0;
    }
    // prints when not -27, soo... cool
    else if(strcmp("-27.0", value) && !comingFromCallback){
	sinceLast = 0;
    }
}
```