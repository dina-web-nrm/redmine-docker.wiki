1. wrangler
2. ubuntu-nrmbio-testing
 - backup -> DONE, does backups to ia (checked= ok)
 - remove local backups -> check : does it remove the local backups after 1 week ? (checked=?)

Copying a file from 2019-08-29 to the container ... then restore 
* docker cp backup-daily/2019-08-29/redmine_2019-08-29.sql redmine_database:tmp
* docker exec -it redmine_database bash
* mysql -uroot -p redmine < redmine_2019-08-29.sql