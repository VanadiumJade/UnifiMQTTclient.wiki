Welcome to the UnifiMQTTclient wiki!

File locations:
/etc/UnifiCamera.json
/usr/sbin/UnifiVideo.py
/usr/sbin/UnifiVideo.sh

cronjob:
cronjob -e
add: "@reboot /usr/sbin/UnifiVideo.sh"

json configuration file is structured so more configuration can be put in that and removed from python code.
json file structured so one mqtt message can update multiple cameras.
I use this to add temperature to my unifi camera feeds, so if you had multiple outside cameras but only one temp sensor this code can update all outside cameras.

I tried to see if I could get a list of all cameras and make it a bit more dynamic - but unifi api dont support that.
Maybe security by obscurity?

