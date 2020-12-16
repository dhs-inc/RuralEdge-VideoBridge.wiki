Welcome to the RuralEdge-VideoBridge wiki!





Update Server
sudo apt-get update && sudo apt-get upgrade

See version of RuralEdge-Conf :
dpkg -l | grep jitsi

Restart Services
To restart everything without rebooting:
service nginx restart && service jitsi-videobridge2 restart && service prosody restart && service jicofo restart

Monitor Video Bridge logs:
tail -F /var/log/jitsi/jvb.log

Monitor Jicofo logs:
tail -F /var/log/jitsi/jicofo.log

Monitor Prosody logs:
tail -F /var/log/prosody/prosody.log

Monitor nginx logs:
tail -F /var/log/nginx/error.log