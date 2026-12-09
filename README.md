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
Using pactl load-module module-loopback adds noticeable delay by default because PulseAudio/PipeWire's loopback module uses a 200 ms default latency to prevent audio dropouts, making it too sluggish for live electric guitar unless you override its buffer parameter.

1. Lower the Loopback Latency Flag

When loading the module, pass latency_msec=1 (or 5 to 10 if you hear crackles) to force a minimal internal ring buffer:
• Run with low-latency flag. Execute pactl load-module module-loopback latency_msec=1 in your terminal to test the lowest possible loopback buffer.
• Unload when finished. Run pactl unload-module module-loopback to stop monitoring and free the audio routing.
• Specify exact devices (optional). Use pactl load-module module-loopback source=<your_guitar_input> sink=<your_headphones_output> latency_msec=5 so it doesn't accidentally route your laptop microphone and cause feedback.

2. Why module-loopback Still Feels Delayed on Guitar

Even with latency_msec=1, PulseAudio-style loopback sits on top of the desktop sound server's general buffer and resampling layer:
• If you are on PipeWire (modern Ubuntu). module-loopback is emulated via pipewire-pulse, which adds a PulseAudio translation layer on top of PipeWire's clock. If PipeWire's global quantum is still at 1024 (~21 ms), latency_msec=1 cannot go lower than that underlying engine quantum.
• Clean guitar only. module-loopback only passes your raw, unprocessed dry signal—you won't hear any distortion, amp modeling, or effects.

3. Better Low-Latency Alternatives on Ubuntu

• Use PipeWire native linking (pw-link or qpwgraph). Instead of module-loopback, connect your USB interface's capture port straight to your playback port inside qpwgraph (or QjackCtl's Graph window) while running pw-metadata -n settings 0 clock.force-quantum 128. This eliminates the PulseAudio bridge completely.
• Use your interface's Direct Monitor button. If your USB audio interface has a hardware Direct Monitor switch or Mix knob, turn it on to hear your clean guitar with 0 ms software latency.
• Route through an amp sim. Run Guitarix or Carla via JACK/PipeWire, which acts as its own low-latency loopback while giving you real guitar amp tones.
Are you trying to hear your clean guitar signal quickly, or are you trying to route audio into an amp sim or recording app? Knowing your goal can help me give you the exact command or routing setup.

- and run : pavucontrol, in "sortie", augmente latency vers 300 au moins


- ![alt text](static/111.png "Title")
- ![alt text](static/dfghdth.jpg "Title")
- ![alt text](static/loopback1.png "Title")
- ![alt text](electricfiddle1.png "Title")
- ![alt text](electricfiddle2.png "Title")
- ![alt text](electricfiddle3.png "Title")
- ![alt text](electricfiddle4.png "Title")

