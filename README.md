# electric-violin
ardour

- qjackctl
- executer un script apres le demarrage
- pactl load-module module-jack-sink channels=2; pactl load-module module-jack-source channels=2; pacmd set-default-sink jack_out
<image 111>
- alsamixer
- pavucontrol
- apres executer un script : pactl load-module module-jack-sink channels=2; pactl load-module module-jack-source channels=2; pacmd set-default-sink jack_out
puis il faut remplir : xrun of at least ([0-9|\.]+) msecs

si ca marche pas
-

- fais rm -r ~/.config/pulse

teste avec
-

- speaker-test -c 2 -t wav

pour une carte speciale
-

1. démonter et remonter la carte dans un autre emplacement PCI (pourtant celui utilisé fonctionne avec d'autres.)
2. lancer
````
modprobe snd-cmipci
````

3. régler la configuration des enceintes dans pulseaudio


pour un usb PnP sound device:
-

- select alsa in ardour to play violin alone
- or 
- enter in terminal without ardour: pactl load-module module-loopback
- and run : pavucontrol, in "sortie", augmente latency vers 300 au moins


- ![alt text](static/111.png "Title")
- ![alt text](static/dfghdth.jpg "Title")
- ![alt text](static/loopback1.png "Title")
- ![alt text](electricfiddle1.png "Title")
- ![alt text](electricfiddle2.png "Title")
- ![alt text](electricfiddle3.png "Title")
- ![alt text](electricfiddle4.png "Title")

