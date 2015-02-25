Contents
----

List of Applications Folder
----

__No applications at the moment.__

Applications' Location
----

The applications are located in `src > Applications`.

Each application will have it's own folder located `src > Applications > APPLICATION_NAME`, with the application \*_app.c and \*_app.h files within. The application files should be appended with _app.

Creating a new application
----

_This needs to be updated._
#### Notes

* Applications are saved in the folder ../src/Applications/"Application Name"/
* All application \*.c and \*.h files should be saved in the relevant application folder
* The application needs to include a function to run xTaskCreate, portTASK_FUNCTION, and portTASK_FUNCTION_PROTO
* Add '#include <"Application Name"/\*.h> into main_full under "BLUESAT APPLICATIONS"
* Start the application in main_full()
* _**Important**_: 'vTaskNameTask' must be exactly the same in all cases below.
* _**Important**_: 'vStartTaskNameTasks' must be exactly the same in main_full() and the application \*.c and \*.h files.

#### In the Application \*.c and \*.h files

##### *portTASK_FUNCTION_PROTO*
```c
static portTASK_FUNCTION_PROTO( vTaskNameTask, pvParameters );
```
Change:

* 'vTaskNameTask' to the name of the application, retain the 'v' at the front and 'Task' at the end. 

##### *Starting the Application*

```c
void vStartTaskNameTasks( UBaseType_t uxPriority )
{
	short sTask;
	
	for( sTask = 0; sTask < intgNUMBER_OF_TASKS; sTask++ )
	{
		xTaskCreate( vTaskNameTask, "TaskName", intgSTACK_SIZE, ( void * ) &( xTaskCheck[ sTask ] ), uxPriority, ( TaskHandle_t * ) NULL );
	}
}
```
Change:

* 'vStartTaskNameTasks' to the name of the application with the 'vStart' at the front and 'Tasks' at the end.
* 'vTaskNameTask' to the name of the application, retain the 'v' at the front and 'Task' at the end. 
* 'TaskName' to the name of the application.

Have a look at the [freeRTOS page on xTaskCreate](http://www.freertos.org/a00125.html) for more information on xTaskCreate and its parameters. 

##### *portTASK_FUNCTION*

_This is just an overview of the structure; missing error handling._

```c
static portTASK_FUNCTION( vTaskNAmeTask, pvParameters )
{
	for( ;; )
	{		
		// Application code goes inside here
	}
}
```

Change:

* 'vTaskNameTask' to the name of the application, retain the 'v' at the front and 'Task' at the end. 

#### In main_full()

```c
/* BLUESAT APPLICATIONS - INCLUDES */
#include <TaskName/TaskName_app.h>
```
```c
void main_full( void )
{
	...
	/* BLUESAT APPLICATIONS - START*/
	vStartTaskNameTasks( tskIDLE_PRIORITY );
	...
}
```
Change:

* 'TaskName' to the name of the application.
* 'vStartTaskNameTasks' to the name of the application with the 'vStart' at the front and 'Tasks' at the end.
