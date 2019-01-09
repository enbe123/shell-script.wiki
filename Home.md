#!/bin/bash
# Descrip : PushClient Service Management Process Script.

PATH=/sbin:/bin:/usr/sbin:/usr/bin

# PushClient launch environment variable
PushHome="/data/servers/"
PushClient="/data/servers/PushClient.exe"
MonoExec="/usr/bin/mono"
PushName=PushClient.exe
NohupExec="/usr/bin/nohup"


start() {
    echo "Starting PushClient Service."
    $NohupExec $MonoExec $PushClient > /dev/null 2>&1 &
    retval=$?
    if [ $retval -eq 0 ]; then
        echo "Start PushClient Service Success."
    else
        echo "Start PushClient Service Fail."
        pkill -f $PushName
    fi
}

stop() {
    retval=`ps -ef |grep "$PushName" |grep -v "grep" |wc -l`
    if [ $retval -eq 0 ]; then
        echo "PushClient Service Not Running."
    else
        echo "Stopping PushClient Service."
        pkill -f $PushName
        retval=$?
        if [ $retval -eq 0 ]; then
            echo "Stop PushClient Service Success."
        else
            echo "Stop PushClient Service Fail."
        fi
    fi
}

restart() {
    echo "Restarting PushClient Service."
    stop
    start
}

status() {
    retval=`ps -ef |grep "$PushName" |grep -v "grep" |wc -l`
    if [ $retval -eq 0 ]; then
        echo "PushClient Service is Running."
    else
        echo "PushClient Service not Running."
    fi
}

case "$1" in
    start)
        start
        ;;
    stop)
        stop
        ;;
    restart)
        stop
        start
        ;;
    status)
        status
        ;;
    *)
        echo $"Usage: $0 {start|stop|restart|status}"
        ;;
esac
