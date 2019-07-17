#!/bin/bash
##echo "kill process AAIP-WMS"
PID=$(sudo lsof -i:8089 | grep -v grep | awk '{print $2}' | sed -n '2p')
if [ -z $PID ]; then
    echo "process aaip-wms not exist"
    exit
else
    echo "process id: $PID"
    sudo kill -9 ${PID}
    echo "process aaip-wms killed"
fi
