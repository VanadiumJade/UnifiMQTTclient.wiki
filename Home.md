Welcome to the UnifiMQTTclient wiki!

This is my first published project, this took me a few hours to get working.
I dont normally use python as a language so it probably looks like it was written by a toddler.
There is quite a bit of room for improvement. But its functional.

File locations:
- /etc/UnifiCamera.json
- /usr/sbin/UnifiVideo.py
- /usr/sbin/UnifiVideo.sh

cronjob:
run "cronjob -e"

configure:
edit py file (search for xxx - all must be replaced with your details)
edit json file (get cameraID from unifi - I got mine from RTSP stream url)
run py file manually first and make sure it works - it will keep repeating "starting" if there is any failure
after its working as expected then add: "@reboot /usr/sbin/UnifiVideo.sh" to "sudo cronjob -e"

json file:
json configuration file is structured so more configuration can be stored and removed from python code.
json file structured so one single mqtt message can update multiple cameras.
I use this to add temperature to my unifi camera feeds, so if you had multiple outside cameras but only one temp sensor this code can update all outside cameras.

anyways - have a burn if its tickles your fancy - let me know if you have any issues.

future changes:
- multiple MQTT messages on to one feed. ( will need to configure message template, will need to store previous message )
- MQTT messages to change camera configuration - turn on motion, continuous record, stream only.
- move all configuration from py into json file
