Here are some (hopefully) helpful commands to get/confirm that your services will startup automatically if a server reboots.

#### Check to see if your service is added/registered with chkconfig:

    # chkconfig --list

This command will list all services that have been added to chkconfig and if they will be 'autostarted' at each run level.  

#### Find/Create service script

In order to make a service compatible with chkconfig. Go to the /etc/init.d/ directory and check to see if a script associated with your service is already present.  If not, then create a new one.  

Here's is an example from cyberciti.biz:

     #!/bin/bash
     #
     # chkconfig: 35 90 12
     # description: Foo server
     #
     # Get function from functions library
     . /etc/init.d/functions
     # Start the service FOO
     start() {
             initlog -c "echo -n Starting FOO server: "
             /path/to/FOO &
             ### Create the lock file ###
             touch /var/lock/subsys/FOO
             success $"FOO server startup"
             echo
     }
     # Restart the service FOO
     stop() {
             initlog -c "echo -n Stopping FOO server: "
             killproc FOO
             ### Now, delete the lock file ###
             rm -f /var/lock/subsys/FOO
             echo
     }
     ### main logic ###
     case "$1" in
       start)
             start
             ;;
       stop)
             stop
             ;;
       status)
             status FOO
             ;;
       restart|reload|condrestart)
             stop
             start
             ;;
       *)
             echo $"Usage: $0 {start|stop|restart|reload|status}"
             exit 1
     esac
     exit 0

Modify the script to fit your needs.

#### Make sure that your script is executable:

    # chmod 755 service-script

#### Next, add the service to chkconfig:

    # chkconfig --add service-script

#### Set to autostart

Finally, set the service to start at the desired run levels (Usually the same run levels that the web server is set for):

   # chkconfig --level 35 service-script on

To verify that it is setup to run at startup, you can run the 'chkconfig --list' command again.
