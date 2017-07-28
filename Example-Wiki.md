## A practical example

**Private Keys**

Like mentioned, it is also possible to keep an eye on real private keys that are in use by running programs with TLS/SSL. Web server software like NGINX or Cherokee, that support secure connections, only access their private keys at the moment (Not Apache, careful) they start. So it's easy to wrap around the start-up with a **`ttrapd`**, helping to detect integrity violation or root privileged intrusion.

Here an example with Cherokee. This is a web server restart script that could live in a executable file named **`/usr/local/bin/wwwr`**

    #!/bin/bash
    /etc/init.d/ttrapd stop
    pkill php-fpm
    pkill cherokee
    sleep 2
    /usr/local/sbin/php-fpm
    /usr/local/sbin/cherokee -d
    sleep 2
    /etc/init.d/ttrapd start

Get the point?

Remark for Linux: in this sequence, you don't have to **`touch`** (https://github.com/nkoster/tiny-trap-daemon/wiki#notice) the target file before starting **`ttrapd`**, since the web server already touched it during start-up, before **`ttrapd`** is executed.

**Be carefull with log rotations**

For example, Apache will reload the initial private key when a scheduled log rotation is performed. To prevent for _false positive_ alerts, take a look at the next Apache example log rotation file:

 **`/etc/logrotate.d/httpd`**

    /var/log/httpd/*log {
        missingok
        notifempty
        sharedscripts
        delaycompress
        postrotate
            /sbin/service ttrapd stop   > /dev/null 2>/dev/null || true
            /sbin/service httpd  reload > /dev/null 2>/dev/null || true
            /sbin/service ttrapd start  > /dev/null 2>/dev/null || true
        endscript
    }
