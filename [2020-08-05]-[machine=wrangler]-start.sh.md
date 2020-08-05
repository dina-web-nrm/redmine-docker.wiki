# /root/repos/start.sh

```
#!/bin/sh -e
NOW=`date +"%Y-%m-%d"`
echo "$NOW : test script for reboot " >> reboot_logger.log

services="dw-proxy mail-docker redmine-docker sbt-jekyll"
for service in $services
do
    echo "Launching $service..."
    cd $service && make up && cd ..
    sleep 5
    echo "... done"
done
```