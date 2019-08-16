**ANO TYPE LOG -- vi /etc/rsyslog.conf and add this lines**  

** Local configuration only
* Add this template:  
```
template(name="anoTemplate" type="string" string="timestamp=\"%timegenerated:::date-mysql%\", hostname=\"%HOSTNAME%\", syslogtag=\"%syslogtag%\", msg=\"%msg:::drop-last-lf%\" \n")
```    

* Apply the template to the mail log like this:  
```
mail.* -/var/log/ANO_maillog;anoTemplate
```

** Local and remote config
 
* Server config:
```
# Provides TCP syslog reception
$ModLoad imtcp
$InputTCPServerBindRuleset remote
$InputTCPServerRun 514

## Specifc ruleset for remote log
template(name="anoRemoteTemplate" type="string" string="%msg:::drop-last-lf% \n")
$Ruleset remote
*.*     /var/log/Remote-maillog;anoRemoteTemplate

### Switch back to default ruleset
$Ruleset RSYSLOG_DefaultRuleset

#### GLOBAL DIRECTIVES ####
template(name="anoTemplate" type="string" string="timestamp=\"%timegenerated:::date-mysql%\", hostname=\"%HOSTNAME%\", syslogtag=\"%syslogtag%\", msg=\"%msg:::drop-last-lf%\" \n")

```

* Client Config
```
### template
template(name="anoTemplate" type="string" string="timestamp=\"%timegenerated:::date-mysql%\", hostname=\"%HOSTNAME%\", syslogtag=\"%syslogtag%\", msg=\"%msg:::drop-last-lf%\" \n")

### Send to remote server
mail.*  @@192.168.1.10:514;anoTemplate
```