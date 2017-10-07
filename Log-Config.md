**1. Click on Settings and Mail Log**  
* Click on the add button
  * Select between "Default Log Format" and "ANO Log Format"
     * **"Default Log Format"** - This is rsyslog default format for maillog
     * **"ANO Log Format"** - This is a [custom rsyslog template](https://github.com/andreidemian/ANOMailStatistics/wiki/Rsyslog) optimized for ANO Mail Statistics
  
  * **"Log Path"** - Add your postfix log path
  * **"Log Description"** - Add a description for your log proccess, this is necessary for **PID CREATION**  
  * **"Number Of Iteration"** - Specify the number of iterations until inserting to DataBase
  * **"Log Rotate"** - Enable daily or weekly log rotate ( IMPORTANT: USE ANO LOG ROTATE AND DISABLE LINUX LOG ROTATE FOR POSTFIX LOG )    
  * **"Daily Rotate Time"** - Add a time of day for log rotate ( 0:00 to 23:59 )   
  * **"Weekly Rotate Day"** - Enable weekly rotate and specify the day of week
     * To enable weekly set a number from 1 - 7 where 1 is Monday and 7 is Sunday
     * To disable weekly set the value to 0
  * **"Del from DB records older then days"** - Delete logs older then x number of days from database  
  * **"Del Logs older then days"** - Delete postfix log files older then x number of days  
  * **"Active"** - Check the box to enable the log config  
 

  
![screenshot](https://user-images.githubusercontent.com/17200386/31274576-1f331b8a-aa9c-11e7-9d03-119405b505fb.png)  