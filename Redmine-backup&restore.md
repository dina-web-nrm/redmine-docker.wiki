# Backup and Restore

https://www.redmine.org/projects/redmine/wiki/RedmineBackupRestore

***

## Step-1 : the database dump
migrate using mysqldump to the file -> redmine_\<YYYY-MM-DD\>.sql 

1. copy sql-file from the host-system to the container (redmine_database) 
1.1 $ docker cp redmine_\<YYYY-MM-DD\>.sql redmine_database:tmp 
2. log into the container : docker exec -it redmine_database bash
3. #mysql -u root -p 'mydatabase' < redmine_\<YYYY-MM-DD\>.sql
4. #exit

## Step-2 : the files 
1. the files are mapped in the docker-compose.yml-file (redmine-server, volumes)
2. `- ./redmine-files:/usr/src/redmine/files`
3. #tar -xvf redmine-files_YYYY-MM-YY.tar

