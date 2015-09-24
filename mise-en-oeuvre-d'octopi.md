appliquer ce [tuto](https://github.com/guysoft/OctoPi) à notre propre notre cas,
* prendre une carte µSDHC d'au moins 4G,
* la vider
* télécharger à partir de [là](http://docstech.net/OctoPiMirror/) le zip de la 0.11 qui fait 1.1GO
* unziper ce fichier sous linux pour en extraire le fichier .img
* dd bs=4M if=fichierImg of=/µ-sd-device
* booter sur cette µSD
* faire finish
* login pi , password raspberry (attention, clavier qwerty !)
* sudo dpkg-reconfigure keyboard-configuration
choisir 'generic 105 key (intl)' , puis 'other', 'french', 'french', 'menu key', 'no compose','ctrl alt back =  kill X'
* sudo reboot
* sudo rasp-config : 'expand FS', add locales 'fr_FR.UTF-8 UTF-8', select it as default, 'finish', 'reboot'

