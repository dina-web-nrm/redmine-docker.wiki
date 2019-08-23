# Before you start
0. Tested on GNU/Linux -> Ubuntu 18.04.3 LTS
1. check your 'docker' version (tested with 'Docker version _19.03.1_, build 74b1e89')
2. check your 'docker-compose' version ( tested with 'docker-compose version _1.22.0_, build f46880fe')
3. check your 'make' version (tested with 'GNU Make 4.1')

***
1. you need to start a 'proxy-server' (nginx) with the certs.

***
Relying on a mail-server
1. address
2. credentials

Change the settings in the configuration-file (copied in to ... )
0. /usr/src/redmine/config/configuration.yml
1. find the section '=== SMTP server at using TLS (GMail) and 'email_delivery'

##  database credentials
the .env-file

`cp .env.template to .env `

and fill in the credentials 

# Run the targets in the Makefile

1. make up            (starts the database and the redmine-server)
2. make fetch         (fetches themes and plugins from archive.org)
3. make post-install  (to get the agile-plugin working)
4. make test-db       (can you access the database? - relying on the .env-file) 
5. make test-ping     (can you 'ping' the mail-server?)
6. make test-openssl  (can you connect to the mail-server with ssl?)

## Redmine settings
1. login as an admin
2. press 'Administration', press 'Settings '

### Theme
The themes is set from within redmine

3. Choose the tab 'Display'
4. choose a theme; i.e 'Flatly light redmine-0.1'

###  Sending mail : (Mail and mail-address)

3. Choose the tab 'Email Notifications ' (settings?tab=notifications) 
4. set the 'Emission email address ' to i.e 'support@mail.dina-web.net '
5. set for instance :  'Issue added', 'Note added', 'News added', 'Message added'
6. check the function by pressing the link ' Send a test email' (placement: bottom-to-the-right)
7. check your mail-account that you have received a mail (check the spam-filter)

### pre-requirments for the mail-func ->  configuration.yml (copied in from the docker-compose.yml-file)
1. \# email_delivery:
1.   delivery_method: :smtp
1.   smtp_settings:
1.   enable_starttls_auto: true
1.   address: mail.dina-web.net
1.   port: 587
1.   domain: mail.dina-web.net
1.   authentication: :plain
1.   user_name: support@mail.dina-web.net
1.   password: \<psw\>



***


# backup strategies

## backup to 'isit' using cron
cronjob is owned by 'root'

`30 13 * * * cd /root/repos/redmine-docker && ./backup-to-isit.sh`

## if backup to internat-archive (ia) is used, use crypt-password

0. install 'ia' : https://internetarchive.readthedocs.io/en/stable/cli.html 
1. see the script backup-to-ia.sh
2. uses the file .passfile_backup 
3. cp .passfile_backup.template .passfile_backup
4. fill in the password ...

