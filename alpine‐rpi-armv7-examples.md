## Building on alpine-rpi:

* You could build using a more powerful cpu such as rpi4/rpi5 or any armv7 for that matter, but you will need to manually install it from an raspios or other that has an existing armv7(armv7l on the raspios) kernel/modules designed to run on rpi4/rpi5 in pure 32bit.
* You could always just rebuild armv7l pi4/pi5 kernel on alpine armv7 custom yourself and rebuild a new initrd as well.
I wont cover those options here.

* You could build a very lean version with minimal options than below but I build with the most available for more compatibility/usage. So the deps here below reflect that.
* You can also build against qt6, but my examples are from building/using against qt5.



### Build deps example:
Add/enable 'community' repo in /etc/apk/repositories
Then:

```
apk update && apk add qt5-qtbase-dev libdrm-dev taglib-dev libbluray-dev exiv2-dev
alsa-lib-dev libhdhomerun-dev soundtouch-dev libsamplerate-dev avahi-dev
```


### Minimal Runtime deps example:
Add/enable 'community' repo in /etc/apk/repositories
Then:

```
apk update && apk add qt5-qtbase qt5-qtbase-mysql qt5-qtbase-x11 libdrm taglib libbluray exiv
alsa-lib alsa-utils libzip libhdhomerun soundtouch libsamplerate libudev-zero ttf-liberation
avahi-compat-libdns_sd raspberrypi-utils

```


### add/enable or append setup for the vc4 in /boot/config.txt
```
# Enable DRM VC4 V3D driver
dtoverlay=vc4-kms-v3d
max_framebuffers=2
```
### I also recommend using a overclock for the rpi2 as well in /boot/config.txt
```
[pi2]
arm_freq=1000
core_freq=500
sdram_freq=500
over_voltage=2
```

### I also recommend using a performance gov for the rpi2 by appending this to your:
/boot/cmdline.txt

```
cpufreq.default_governor=performance
```






### For using analog audio out you will also need to add the following to /boot/config.txt
```
# Enable audio (loads snd_bcm2835)
dtparam=audio=on

```
and 
```
* add 'snd-bcm2835' to /etc/modules
* add/append 'snd_bcm2835.enable_headphones=1' to /boot/cmdline.txt
```


### Once you have the basic runtime deps installed you can use mythfrontend via console(noX) via:

```
MARIADB_TLS_DISABLE_PEER_VERIFICATION=1 mythfrontend -platform eglfs --logpath=/tmp
```

*If you setup tls on your mythserver you can omit the MARIADB_TLS portion* 