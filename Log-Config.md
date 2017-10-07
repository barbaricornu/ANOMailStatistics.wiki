**1. Click on Settings and Mail Log**  
* Click on the add button
  * Select between "Default Log Format" and "ANO Log Format"
     * **"Default Log Format"** - The "Default Log Format" is rsyslog default format for maillog
     * **"ANO Log Format"** - The "ANO Log Format" is a [custom rsyslog template](https://github.com/andreidemian/ANOMailStatistics/wiki/Rsyslog) optimized for ANO Mail Statistics
  
  * **"Log Path"** - Add your log location to "Log Path" like in the image below
  * **"Log Description"** - Add a description to "Log Description", this is necessary for **PID CREATION**  
  * **"Number Of Iteration"** - Add a number of iterations to "Number Of Iteration" this option, inserts in databases after x numnber of lines parsed of the log
  * **"Log Rotate"** - Select "Log Rotate" if you wish to rotate the log daily or weekly ( IMPORTANT: USE ANO LOG ROTATE AND DISABLE LINUX LOG ROTATE FOR "maillog")  
  * Add a time to "Daily Rotate Time" from 0:00 - 23:59
  * If you  
 

  
![screenshot](https://user-images.githubusercontent.com/17200386/31274576-1f331b8a-aa9c-11e7-9d03-119405b505fb.png)  