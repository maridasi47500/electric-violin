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

guitarix
-

![guitarix graph](./guitarix.png)
![ardour graph](./ardourviolin1.png)

Avec QjackCtl, vous utilisez le serveur audio JACK, qui est la référence sur Linux pour jouer de la guitare avec une latence quasi nulle.
Par défaut, JACK ne peut se connecter qu'à un seul périphérique USB à la fois. C'est pour cela que votre deuxième périphérique USB n'apparaît pas dans QjackCtl et que rien ne sort.
Voici comment connecter votre deuxième périphérique USB dans QjackCtl pour reproduire le système d'agrégat de macOS.

1. Configurer le périphérique principal dans QjackCtl

• Ouvrir les réglages. Cliquez sur le bouton Réglages (Setup) dans QjackCtl.
• Choisir la sortie principale. Dans l'onglet Paramètres, mettez Pilote sur alsa. À côté de Interface, cliquez sur la flèche > et sélectionnez votre sortie audio USB (casque ou carte son de sortie).
• Démarrer le serveur. Cliquez sur OK, puis cliquez sur le bouton Démarrer (Start) de QjackCtl.

2. Ajouter le câble guitare USB en parallèle

Pour que QjackCtl voie votre deuxième appareil USB (la guitare), il faut le charger manuellement via un petit pont logiciel (alsa_in).
• Trouver le numéro de la guitare USB. Ouvrez un terminal (Ctrl + Alt + T) et tapez la commande :
bash
arecord -l
Utilisez le code avec précaution.
Repérez la ligne de votre guitare USB et notez son numéro de carte (ex: carte 2) et de périphérique (ex: périphérique 0).
• Injecter la guitare dans QjackCtl. Dans le terminal, tapez la commande suivante en remplaçant X par le numéro de carte et Y par le numéro de périphérique (souvent hw:2,0 ou hw:1,0) :
bash
alsa_in -j "Guitare_USB" -d hw:X,Y
Utilisez le code avec précaution.
Note : Laissez cette fenêtre de terminal ouverte tant que vous jouez.

3. Relier les câbles dans le graphe de QjackCtl

• Ouvrir le panneau de connexions. Dans QjackCtl, cliquez sur le bouton Graphe (Graph) ou Connexions (Connect).
• Connecter la guitare à la sortie. À gauche (ou dans la boîte Guitare_USB), sélectionnez capture_1 et reliez-le à playback_1 et playback_2 dans la colonne de droite (system, qui correspond maintenant à votre sortie USB).

4. Résoudre les problèmes courants sous QjackCtl

• Erreur "Device or resource busy" lors de alsa_in. Cela signifie que PulseAudio ou PipeWire bloque encore l'accès exclusif à la guitare. Fermez les applications utilisant le son ou lancez la commande précédée de pasuspender --  (ex: 
````
pasuspender -- alsa_in -j "Guitare_USB" -d hw:2,0
````
).
• Grésillements ou coupures. Retournez dans Réglages de QjackCtl et augmentez la valeur Échantillons/Période (Frames/Period, passez de 256 à 512 ou 1024), puis redémarrez JACK.
Si la commande alsa_in affiche une erreur, copiez-collez ici le résultat de arecord -l et le message d'erreur du terminal afin que je puisse vous donner la commande exacte.

Pour connecter Guitarix à QjackCtl, il faut faire passer le signal de votre guitare USB dans les blocs virtuels de Guitarix (gx_head_amp et gx_head_fx) avant de l'envoyer vers vos haut-parleurs (system).
Voici la marche à suivre exacte pour réaliser ce câblage dans le graphe de QjackCtl.

1. Lancer Guitarix dans l'ordre

• Démarrer JACK d'abord. Assurez-vous que QjackCtl est bien démarré (Started) et que votre pont alsa_in pour votre guitare USB est actif.
• Ouvrir Guitarix. Lancez Guitarix depuis votre menu d'applications ou via un terminal en tapant guitarix. Il apparaîtra automatiquement dans le graphe de QjackCtl sous deux boîtes distinctes : gx_head_amp (le préampli) et gx_head_fx (les effets).

2. Effectuer le câblage dans QjackCtl

Ouvrez le bouton Graphe (Graph) ou Connexions (Connect > onglet Audio) dans QjackCtl et reliez les éléments dans cet ordre précis :
• Étape 1 (Guitare vers Préampli). Reliez la sortie capture_1 de votre Guitare_USB (ou system si votre guitare est la carte principale) vers l'entrée in_0 de gx_head_amp.
• Étape 2 (Préampli vers Effets). Reliez la sortie out_0 de gx_head_amp vers l'entrée in_0 de gx_head_fx. (Note : Guitarix fait souvent ce lien tout seul au démarrage).
• Étape 3 (Effets vers Haut-parleurs). Reliez les sorties out_0 et out_1 de gx_head_fx vers playback_1 et playback_2 de system.

3. Vérifications essentielles si rien ne sort

• Couper le son direct (Dry). Si vous aviez relié votre Guitare_USB directement à system précédemment, déconnectez ce câble pour n'entendre que le son traité par Guitarix.
• Activer le moteur dans Guitarix. Dans la fenêtre de Guitarix, vérifiez en haut à droite que l'icône de prise électrique ou le bouton Moteur (Engine) est bien allumé et non en mode Bypass.
• Surveiller les niveaux. Grattez une corde et regardez l'indicateur de niveau d'entrée en haut de Guitarix. S'il ne bouge pas, vérifiez le câblage de l'étape 1.
Si vous souhaitez sauvegarder ce câblage pour ne pas avoir à refaire les liens à chaque ouverture, je peux vous guider pour configurer la Baie de brassage (Patchbay) de QjackCtl. Cela vous intéresse-t-il ?

Si le signal de votre guitare entre bien dans Guitarix (les vu-mètres bougent) mais que vous n'entendez rien, le blocage se situe entre la sortie de Guitarix et votre sortie audio USB ou dans le moteur interne de Guitarix.
Voici les 4 points précis à vérifier pour débloquer le son.

1. Vérifier le pont interne de Guitarix

Guitarix est divisé en deux modules séparés (gx_head_amp et gx_head_fx). Si le câble virtuel entre les deux saute, aucun son ne sort.
• Relier l'ampli aux effets. Dans le graphe de QjackCtl, vérifiez qu'un fil relie bien out_0 de gx_head_amp vers in_0 de gx_head_fx.
• Relier les effets à la sortie. Vérifiez que out_0 et out_1 de gx_head_fx sont bien connectés à playback_1 et playback_2 de system.

2. Vérifier les boutons de blocage dans Guitarix

• Allumer le moteur audio. En haut à droite de la fenêtre de Guitarix, cliquez sur l'icône Moteur (souvent représentée par un bouton Power ou une prise). S'il est éteint ou en mode Bypass, le traitement est coupé.
• Vérifier l'accordeur (Tuner). Assurez-vous que l'accordeur n'est pas activé avec l'option Mute (silencieux) cochée, car cela coupe totalement la sortie audio pendant l'accordage.
• Monter le volume de sortie (Master). Vérifiez que le potentiomètre Out ou Master en haut de Guitarix n'est pas réglé à zéro.

3. Tester la sortie USB (system)

• Comparer avec le son du PC. Puisque vous avez relié PulseAudio JACK Sink à system, lancez une vidéo ou une musique sur votre ordinateur pour confirmer que votre casque ou enceinte USB reçoit bien du son.
• Monter le volume matériel. Si le son du PC fonctionne, vérifiez le bouton de volume physique sur votre casque/interface USB ou dans le mélangeur ALSA (tapez alsamixer dans un terminal et montez les barres de votre carte de sortie).

4. Vérifier le taux d'échantillonnage (Sample Rate)

• Aligner les fréquences. Si le pont alsa_in de votre guitare USB tourne à une fréquence différente de votre sortie USB (par exemple 44100 Hz contre 48000 Hz), le son peut être muet ou haché. Forcez la même fréquence dans les réglages de QjackCtl (Taux d'échantillonnage sur 48000).
Pour identifier immédiatement où le signal s'arrête :
• Est-ce que la barre de niveau (vu-mètre) bouge dans Guitarix quand vous grattez une corde ?
• Est-ce que vous entendez le son de votre navigateur (YouTube) dans votre sortie USB quand JACK est allumé ?
Dites-moi ce qu'il en est et je vous donnerai la manipulation exacte.

Parfait, vous entendez enfin votre guitare, ce qui prouve que votre sortie USB (system) fonctionne et est bien configurée dans QjackCtl.
Si vous n'entendez pas le son de votre navigateur (YouTube, etc.), c'est uniquement parce que Ubuntu envoie toujours le son de votre navigateur vers l'ancienne carte son au lieu de l'envoyer vers JACK (PulseAudio JACK Sink).
Voici comment rediriger le son de votre navigateur et de toutes vos applications vers votre sortie USB.

1. Basculer la sortie audio d'Ubuntu vers JACK

• Ouvrir le contrôleur de volume. Ouvrez un terminal et tapez pavucontrol (ou installez-le avec sudo apt install pavucontrol).
• Choisir la sortie JACK. Allez dans l'onglet Périphériques de sortie et cliquez sur l'icône verte de validation (coche) à côté de Jack sink (PulseAudio JACK Sink) pour le définir comme sortie par défaut.
• Forcer le navigateur. Allez dans l'onglet Lecture, repérez la ligne de votre navigateur (Firefox, Chrome, Brave...) pendant qu'une vidéo tourne, et sélectionnez Jack sink (PulseAudio JACK Sink) dans le menu déroulant à droite.

2. Vérifier le pont dans QjackCtl

• Relier PulseAudio à la sortie. Ouvrez le graphe de QjackCtl et vérifiez que les sorties front-left et front-right de PulseAudio JACK Sink sont bien reliées à playback_1 et playback_2 de system.

3. Si le pont "PulseAudio JACK Sink" n'apparaît pas

Sur les versions récentes d'Ubuntu (22.10, 24.04 et plus) qui utilisent PipeWire, ce pont ne se crée pas toujours tout seul.
• Activer le pont manuellement. Ouvrez un terminal et tapez la commande suivante pour forcer le lien entre le son du PC et JACK :
bash
````
pactl load-module module-jack-sink
````
Utilisez le code avec précaution.
Tout fonctionne-t-il maintenant ensemble (guitare + navigateur), ou souhaitez-vous qu'on ajoute VMPK (le piano) dans le même circuit ?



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

