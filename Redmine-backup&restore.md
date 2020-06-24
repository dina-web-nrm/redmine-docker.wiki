# Backup and Restore

https://www.redmine.org/projects/redmine/wiki/RedmineBackupRestore

***
## backup
1. check the cronjob (crontab -l)
 - 30 13 * * * cd /root/repos/redmine-docker && ./backup-to-isit.sh

2. The scripts tales a backup of the database + the files =>   tar and zip
3. TODO 
  - support-test.machine -> cronjob for ia first
  - support-test.machine -> remove the last week zip-files

### backup-to-isit.sh
Backup to the biobackup-machine at nrm <p>
result  on the biobackup should be something like this <p>
`-rw-r--r-- 1 ingierli ingierli 21706855 Jun 24 13:31 backup_2020-06-24.tar.gz `

### backup-to-ia.sh
Backup to the internet-archive (using the cli-tool 'ia') <p>


*** 
pre-requisite for 'ia'
1. install python -> `sudo apt install python` 
2. `python --version`  (this version : Python 2.7.15+)
3. to quit a python-terminal -> `exit()`

*** 

[HowTO : Install ia](https://internetarchive.readthedocs.io/en/stable/cli.html)
1. `cd ~`
2. `mkdir bin`
3. `cd bin` 
4. fetch ia -> `curl -LOs https://archive.org/download/ia-pex/ia `
5. executable -> `chmod +x ia`
6. `~/bin/.ia -version` (this version : 1.8.5)

[HowTO : configure ia](https://internetarchive.readthedocs.io/en/stable/quickstart.html#configuring)

6. `~/bin/.ia configure` (you need to have an account at archive.org,configure => archive.org credentials) 
7. creates the file : ~/.ia 
8. test the 'ia'-program.
 - `touch mytestfile-3.txt && ./ia upload 3a.20190826 mytestfile-3.txt --metadata="mediatype:texts" --retries 2`
   - 3a.20190826:
   - uploading mytestfile-3.txt 
9. Verify: Login to [archive.org](https://archive.org) and check if your file ha been uploaded

*** 
NB: the script backup-to-ia.sh uses gpg2 to encrypt the file before uploading to archive.org
1. install gpg2 > `sudo apt-get install gnupg2 -y`

**IA and the cronjob:**
1. `20 16 * * * cd /home/dina/repos/redmine-docker/scripts && ./backup-to-ia.sh`
2. check the log ->  grep CRON /var/log/syslog 



## Restore Step-1 : the database dump
migrate using mysqldump to the file -> redmine_\<YYYY-MM-DD\>.sql 

1. copy sql-file from the host-system to the container (redmine_database) 
 - $ docker cp redmine_\<YYYY-MM-DD\>.sql redmine_database:tmp 
2. log into the container : docker exec -it redmine_database bash
3. #mysql -u root -p 'mydatabase' < redmine_\<YYYY-MM-DD\>.sql
4. #exit

## Restore Step-2 : the files 
1. the files are mapped in the docker-compose.yml-file (redmine-server, volumes)
2. `- ./redmine-files:/usr/src/redmine/files`
3. #tar -xvf redmine-files_YYYY-MM-YY.tar

