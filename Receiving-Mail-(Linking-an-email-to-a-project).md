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

## Files:

1. By editing the file receive_imap.sh.
credentials are in the file .env in the same directory

###  default setup in receive_imap.sh
the file receive_imap.sh gives you the syntax of the command.

* port 993
* mail-host is set in .env
* mail-user is set in .env
* mail-psw is set in .env
* project=Myproject (For testing purposes: you must create the 'Myproject' project in Redmine)
* Tracker=Support (only issues of type 'Support' is created)

### Redmine UI

1. create the project 'Myproject' 
2. add members to the project : 'Settings' -> 'Members'-tab 
 - for instance member with email = redmine@redmine.org



redmine harvesting mail and creating issues:

    when sending mails that becomes issue in project x , remember that the mail must be sent from an account that is a registered user in the current redmine-project (in the support.dina-web.net-system)
    obs. the receive_imap.sh must use the port 993
    NB if you read the incoming mail in i.e. thunderbird then redmine will not read and create an issue from that incoming email


**NB:** before going to production, remove the log-files