* **Enalbe postfix in multiple instances mode** 
  * The above command will append the below lines in main.cf 
```
postmulti -e init
```
    
 
```
multi_instance_wrapper = ${command_directory}/postmulti -p – multi_instance_enable = yes
```