1.	Detection and sensing
2.	Tracking
3.	Movement
4.	Cleaning or collecting
5.	Stroring of trash


             |Tracking| 	|Cleaning or collecting	Movement|	|Storing|     |Detection and sensing|
             |--------|         |-------------------------------|       |--------|    |---------------------|
|Data |      |     YES|        	|  NO	|                                  |  NO|       |      NO|
|Energy|
	         |NO|	            |NO|	                          |    NO	|             |NO|
|Material|
	NO	NO	       NO	NO
|Spatial|
	YES	NO	      NO	NO

•	The information about the presence of trash is sent to tracking and movement section.
•	The wires are connected between sensing and tracking parts.
		Detection and sensing	Cleaning or collecting	Movement	Storing
Tracking 	Data
	NO	YES
	YES	NO
	Energy
	YES	YES	YES	NO
	Material
	NO	NO	NO	NO
	Spatial
	YES	YES	YES	NO
•	The battery linked up gives energy to detection and sensing section.
•	The sifter gets switched on when the bot reaches near target.
•	The sifter gets energy from battery.
		Detection and sensing	Tracking 	Movement	Storing
Cleaning and collecting
	Data
	YES	NO	NO	NO
	Energy
	NO	NO	NO	NO
	Material
	NO	NO	NO	YES
	Spatial
	NO	NO	NO	YES
•	The picked trash notifies about the bin notification.
•	The conveyor belt drops the trash to the storage.
•	The storage bin is attached to end of the Collecting sub system.

.
Movement		Detection and sensing	Tracking	Cleaning	Storing
	Data	NO	NO	      YES	NO
	Energy
	NO	NO	       NO	NO
	Material
	NO	NO	       NO	NO
	Spatial
	NO	NO	      NO	NO
•	The movement subsystem sends data to cleaning and collecting subsystem .


Storing		Detection and sensing	Tracking	Cleaning	Movement
	Data	YES	NO	      NO	NO
	Energy
	NO	NO	       NO	NO
	Material
	NO	NO	       NO	NO
	Spatial
	NO	NO	      NO	NO
•	The storing function sends  the information that bin is filled to sensing subsystem.

