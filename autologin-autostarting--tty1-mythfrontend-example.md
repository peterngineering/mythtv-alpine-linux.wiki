This is only way to do a  dedicated autologin mythfrontend setup. Another way would be to create a init.d/mythfrontend script, but I won't cover that here yet.



To get started, Check that:

* You have installed agetty:
```
sudo apk add agetty
```

* Your mythfrontend works manually already!

* Your mythfrontend user is a Member of 'audio/video/input' groups



Then, change your /etc/inittab for tty1 and disable all other ttys by commenting them out.
This will be a dedicated mythfrontend setup.

/etc/inittab
```
tty1::respawn:/sbin/agetty --autologin mythfrontend_user tty1 linux
# tty1::respawn:/sbin/getty 38400 tty1
# tty2::respawn:/sbin/getty 38400 tty2
# tty3::respawn:/sbin/getty 38400 tty3
# tty4::respawn:/sbin/getty 38400 tty4
# tty5::respawn:/sbin/getty 38400 tty5
# tty6::respawn:/sbin/getty 38400 tty6
```

### Create a .profile for your user in its homedir with the following contents.
This script will:
 * Make sure it doesn't start mythfrontend except from the only linux tty1 enabled(don't worry no ssh session will start mythfrontend)
 * Make sure you have a network via (eth0 or wlan0) connection checks.
    * Adjust eth0/wlan0 script to your devices or append 'net.ifnames=0' to /boot/cmdline.txt
 * Start mythfrontend in a loop after bypassing mariadb TLS checks.

  * Optionally it can enable debugging or other less often used exports.

/home/mythfrontend_user/.profile

```
#!/bin/sh
if [ $TERM  = linux ];then
	sleep 3

	if [ -e "/sys/class/net/eth0/operstate" ] && [[ "$(cat /sys/class/net/eth0/operstate)" == "up" ]]; then
		echo "INFO: ETH0 is up"
		sleep 5
	elif [ -e "/sys/class/net/wlan0/operstate" ] && [[ "$(cat /sys/class/net/wlan0/operstate)" == "up" ]]; then
    		echo "INFO: WLAN0 is up"
	else 
		echo " "
		echo " "
		echo " "
    		echo "####### NO NETWORK for mythfrontend autostart! #######"
		echo " "
		echo " "
		echo " "
		echo "### PLUGIN IN ETHERNET/or enable wifi ###"
		echo " "
		echo " "
		echo " "
		echo "### USE 'ctrl-c' to exit .profile script processing. ###"
		sleep 3
    		exit 1
	fi

## options not commonly used anymore
#export QT_QPA_EVDEV_KEYBOARD_PARAMETERS=grab=1
#export QT_QPA_EVDEV_MOUSE_PARAMETERS=grab=1
#export QT_QPA_EGLFS_NO_LIBINPUT=1
#export QT_QPA_ENABLE_TERMINAL_KEYBOARD=1


## enable QT EGFLS DEBUG/logging
# export QT_QPA_EGLFS_DEBUG=1
# export QT_LOGGING_RULES=qt.qpa.*=true

echo "starting mythfrontend loop"
while true ; do MARIADB_TLS_DISABLE_PEER_VERIFICATION=1 mythfrontend -platform eglfs --logpath=/tmp;done

fi




