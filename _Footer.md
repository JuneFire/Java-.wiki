#!/bin/bash
PID=$(ps -ef|grep aaip-wms|grep -v grep|awk '{print $2}')
if [ -z $PID ]; then 
   sudo java -jar aaip-wms.jar --spring.profiles.active=test &
else 
   echo "process aaip-wms already started, pid is: $PID"
fi