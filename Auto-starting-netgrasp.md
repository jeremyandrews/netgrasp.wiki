# FreeBSD

## /usr/local/etc/rc.d/netgrasp

    . /etc/rc.subr
    
    name="netgrasp"
    rcvar="netgrasp_enable"
        
    : ${netgrasp_enable="NO"}
        
    command=/usr/sbin/daemon
    procname="netgrasp"
    command_args=" start"
    
    load_rc_config ${name}

    run_rc_command

## /etc/rc.con

Add the following line:

    netgrasp_enable="YES"