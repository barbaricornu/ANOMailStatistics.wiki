## Installation Prerequisites and Requirements

**6. ANO TYPE LOG -- vi /etc/rsyslog.conf and add this lines**  
* Add this template:  

```
   template(name="FileFormat" type="string" option.sql="on" string="datetime=%timestamp:::date-mysql%, hostname=%HOSTNAME%, syslogtag=%syslogtag%%msg:::sp-if-no-1st-sp%%msg:::drop-last-lf%\n")
```    

* Apply the template to the mail log like this:  
	
```
    mail.* -/var/log/mail;FileFormat
```  