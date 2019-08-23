# Background
1. Ability to create issues of the type 'support' by email
 - pros; user does not have to have an account on redmine
3. Link an email-address to a project
 - email  : see the file in the container : /usr/src/redmine/mail-script/.env 
 - project: see the file int the container : /usr/src/redmine/mail-script/receive_imap.sh

# Container cron-job
note: the cron-deamon is not started when the container is started.
1. /etc/init.d/cron status
2. /etc/init.d/cron start
3. /etc/init.d/cron status

**You can check the crontab by**
1. log in: docker exec -it redmine_server bash
2. crontab -l
 - `* * * * * /bin/bash -l -c '/usr/src/redmine/mail-script/receive_imap.sh'`

## Files:

1. By editing the file receive_imap.sh.
credentials are in the file .env in the same directory

###  default setup in receive_imap.sh
the file receive_imap.sh gives you the syntax of the command.

* port 993
* mail-host is set in .env
* mail-user is set in .env (support[@]gmail.redmine)
* mail-psw is set in .env
* project=Myproject (For testing purposes: you must create the 'Myproject' project in Redmine)
* Tracker=Support (only issues of type 'Support' is created)

### Redmine UI

1. create the project 'Myproject' 
2. register members to the project : 'Settings' -> 'Members'-tab 
 - for instance a member with email = 'redmine[@]gmail.redmine'
 - the registered members are the only ones able to send email to that project .... none other can
3. send an email from 'redmine[@]gmail.redmine' to the registered mail: 'support[@]gmail.redmine'
 - check the 'Myproject'-project overview : -> projects/myproject
 - look under the 'Support' 


**NB** if you read the incoming mail in i.e. thunderbird before the 'receive_imap.sh' has read it  then redmine will not be able to read the mail and an issue will not be created ...


**NB:** before going to production, remove the log-files