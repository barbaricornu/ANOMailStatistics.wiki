* **Enalbe postfix in multiple instances mode** 
  
```
   postmulti -e init

     * The above command will append the below lines in main.cf 
         multi_instance_wrapper = ${command_directory}/postmulti -p – multi_instance_enable = yes
```
* **Create Secondary instance**
```
   postmulti -I postfix-secondary -e create  
    OR  
   postmulti -i postfix-secondary -G postfix -e  

   * This will add below line in mail.cf
      multi_instance_directories = /etc/postfix-secondary
```
* **Enable the secondary instance.**
```
    postmulti -i postfix-secondary -e enable
```
* **Assign separate IP address for each instance**
```
  * vim /etc/postfix/main.cf 
    inet_interfaces = localhost, 192.168.0.1 

  * vim /etc/postfix-secondary/main.cf 
    inet_interfaces = localhost, 192.168.0.2
```