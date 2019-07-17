#!/bin/bash
PID=$(sudo lsof -i:8089 | grep -v grep | awk '{print $2}' | sed -n '2p')
if [ -z $PID ]; then 
   java -jar aaip-app.jar -Dspring.config.location=application-prod.properties &
else 
   echo "process aaip-wms already started, pid is: $PID"
fi
