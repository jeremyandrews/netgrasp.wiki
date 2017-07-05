# FreeBSD

## /usr/local/etc/rc.d/netgrasp

    #!/bin/sh
    . /etc/rc.subr
    
    name=netgrasp
    rcvar=netgrasp_enable
    
    command="/usr/local/bin/netgrasp"
    pidfile="/var/run/netgrasp.pid"
    
    start_cmd="${command} start"
    stop_cmd="${command} stop"
    restart_cmd="${command} restart"
    status_cmd="${command} status"
    
    load_rc_config $name
    run_rc_command "$1"

## /etc/rc.con

Add the following line:

    netgrasp_enable="YES"