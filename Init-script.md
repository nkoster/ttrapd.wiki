I have prepared rc.d scripts for Debian flavors, Red Hat flavors and OpenBSD.

Do not forget to change the name "ttrapd" into something obscure. Below are just examples, based on the name "ttrapd"! 

## Debian Flavors

Put the following lines in **`/etc/init.d/ttrap`**


    #! /bin/sh
    #
    # ttrapd init script
    #
 
    ### BEGIN INIT INFO
    # Provides:          ttrapd
    # Required-Start:    $syslog
    # Required-Stop:     $syslog
    # Should-Start:      $local_fs
    # Should-Stop:       $local_fs
    # Default-Start:     2 3 4 5
    # Default-Stop:      0 1 6
    # Short-Description: yass
    # Description:       yet another system service
    ### END INIT INFO
   
    PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
    DAEMON=/bin/ttrapd
    DARGS=""
    NAME=ttrapd
    DESC="system service"

    test -x $DAEMON || exit 0
  
    set -e
  
    case "$1" in
      start)
            echo -n "Starting $DESC: "
            start-stop-daemon --start --background --quiet --oknodo --exec $DAEMON -- $DARGS
            echo "$NAME."
            ;;
      stop)
            echo -n "Stopping $DESC: "
            start-stop-daemon --stop --quiet --retry 2 --oknodo --exec $DAEMON -- $DARGS
            echo "$NAME."
            ;;
      restart|force-reload)
            echo -n "Restarting $DESC: "
            start-stop-daemon --stop --quiet --exec $DAEMON -- $DARGS
            sleep 1
            start-stop-daemon --start --background --quiet --exec $DAEMON -- $DARGS
            echo "$NAME."
            ;;
      *)
            N=/etc/init.d/$NAME
            echo "Usage: $N {start|stop|restart|force-reload}" >&2
            exit 1
            ;;
    esac
  
    exit 0

Now do:

    chmod +x /etc/init.d/ttrapd
    update-rc.d ttrapd defaults

That's it.

## Red Hat Flavors

Put the following lines in **`/etc/init.d/ttrap`**

    #!/bin/bash
    #
    # ttrapd                Server daemon
    #
    # chkconfig: 2345 55 25
    # description:  Server daemon
    #
    # processname: ttrapd
    # pidfile: /var/run/ttrapd.pid
  
    ### BEGIN INIT INFO
    # Provides: ttrapd
    # Required-Start: $local_fs $syslog
    # Required-Stop: $local_fs $syslog
    # Should-Start: $syslog
    # Should-Stop: $syslog
    # Default-Start: 2 3 4 5
    # Default-Stop: 0 1 6
    # Short-Description: Server daemon
    # Description:       Secret server daemon.
    ### END INIT INFO
  
    # source function library
    . /etc/rc.d/init.d/functions
  
    RETVAL=0
    prog="ttrapd"
    lockfile=/var/lock/subsys/$prog
    PID_FILE=/var/run/ttrapd.pid
    DAEMON=/bin/ttrapd
  
    runlevel=$(set -- $(runlevel); eval "echo \$$#" )
  
    start()
    {
            [ -x $DAEMON ] || exit 5
            echo -n $"Starting $prog: "
            $DAEMON $OPTIONS && success || failure
            RETVAL=$?
            [ $RETVAL -eq 0 ] && touch $lockfile
            echo
            return $RETVAL
    }
  
    stop()
    {
            echo -n $"Stopping $prog: "
            killproc $DAEMON
            RETVAL=$?
            [ $RETVAL -ne 0 ] && failure $"Stopping $prog"
            [ $RETVAL -eq 0 ] && rm -f $lockfile
            echo
    }
  
    reload()
    {
            echo -n $"Reloading $prog: "
            killproc $DAEMON
            RETVAL=$?
            [ $RETVAL -ne 0 ] && failure $"Reloading $prog"
            echo
    }
  
    restart() {
            stop
            start
    }
  
    force_reload() {
            restart
    }
  
    case "$1" in
            start)
                    start
                    ;;
            stop)
                    stop
                    ;;
            restart)
                    restart
                    ;;
            reload)
                    reload
                    ;;
            force-reload)
                    force_reload
                    ;;
            *)
                    echo $"Usage: $0 {start|stop|restart|reload|force-reload}"
                    RETVAL=2
    esac
    exit $RETVAL

Now do:

    chmod +x /etc/init.d/ttrapd
    chkconfig ttrapd on

That's it.

## OpenBSD

BELOW OBSOLETE: will be replaced by kqueue() soon! Sorry!!
--------

Put the following lines into a file named /etc/rc.d/ttrapd

    #!/bin/sh
    daemon="/bin/ttrapd"
    . /etc/rc.d/rc.subr
    rc_cmd $1

Give +x permission

    chmod +x /etc/rc.d/ttrapd

Insert the string "ttrapd" into the file **`/etc/rc`**, in the same line where you also find the string "spamd".

Like this:

    start_daemon ttrapd spamd spamlogd kdc kadmind kpasswdd sndiod

That's it.
