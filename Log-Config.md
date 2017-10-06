**1. Click on Settings and Mail Log**  
* Click on the add button
  * Select between "Default Log Format" and "ANO Log Format"
     * The "Default Log Format" is rsyslog default format for maillog
     * The "ANO Log Format" is a [custom rsyslog template](https://github.com/andreidemian/ANOMailStatistics/wiki/Rsyslog) optimized for ANO Mail Statistics
  
  * Add your log location to "Log Path" like in the image below
  * Add a description to "Log Description", this is necessary for **PID CREATION**  
  * Add a number of iterations to "Number Of Iteration" this option, inserts in databases after x numnber of lines parsed of the log
  * Select "Log Rotate" if you wish to rotate the log daily or weekly ( IMPORTANT: DO NOT LET THE SYSTEM ROTATE THE LOG )  
 

  
![screenshot](https://user-images.githubusercontent.com/17200386/31274576-1f331b8a-aa9c-11e7-9d03-119405b505fb.png)  