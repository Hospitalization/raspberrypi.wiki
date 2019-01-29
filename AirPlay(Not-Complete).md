#
sudo apt-get update

sudo apt-get upgrade

sudo rpi-update

sudo apt-get install libao-dev avahi-utils libavahi-compat-libdnssd-dev libva-dev youtube-dl libjpeg8

sudo ln -s /opt/vc/lib/libbrcmEGL.so /opt/vc/lib/libEGL.so

sudo ln -s /opt/vc/lib/libbrcmGLESv2.so /opt/vc/lib/libGLESv2.so

sudo ln -s /opt/vc/lib/libbrcmOpenVG.so /opt/vc/lib/libOpenVG.so

sudo ln -s /opt/vc/lib/libbrcmWFC.so /opt/vc/lib/libWFC.so 


wget -O rplay-1.0.1-armhf.deb http://www.vmlite.com/rplay/rplay-1.0.1-armhf.deb

sudo dpkg -i rplay-1.0.1-armhf.deb

reboot

#

export LD_LIBARAY_PATH=/opt/vc/lib/

#

http://localhost:7100/admin 

LICENSE KEY:S1377T8072I7798N4133R

(If This occur any Copyright infringement, Please let me know, than I will remove it)

http://localhost:7100

# Reference
https://www.instructables.com/id/AirPlay-Mirroring-without-Apple-TV-using-RPi/