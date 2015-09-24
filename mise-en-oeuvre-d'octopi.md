suivre ce tuto : [suivre ces instructions](https://github.com/guysoft/OctoPi)

pour notre cas,
* prendre une carte SDHC 4G au lab,
* la vider
* télécharger à partir de [là](http://docstech.net/OctoPiMirror/) le zip de la 0.11 qui fait 1.1GO
* unziper ce fichier sous linux pour en extraire le fichier .img
* dd bs=4M if=fichierImg of=/sd-device
