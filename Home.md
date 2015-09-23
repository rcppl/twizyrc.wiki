Welcome to the communicating Makerbot Replicator2 project !

Nos imprimantes sont (pour l'instant) isolées du monde et sont totalement muettes.
Nous, utilisateurs, avons besoin d'être informés de leur état sur nos smartphones/PC, sans avoir à nous déplacer.

# Cas d'usage n°1:
En tant qu'utilisateur, je veux pouvoir savoir ce que fait une imprimante à partir de mon smartphone

## Parcours utilisateur :
- j'ouvre l'appli (ou une page web)
- je vois toutes les imprimantes avec leur nom et leur indicateur d'état respectif
(états distinguables : éteinte, en cour d'impression, juste allumée, allumée mais filament épuisé)

## Questions/réponses :
### y en a qui ont résolu le problème ?
* oui, au moins en partie : http://makezine.com/2013/11/27/makerbot-raspberrypi-google-chrome-happymaker/

###on peut dialoguer via USB avec l'imprimante pour obtenir de son état ?
* oui, protocol S3G, dixit https://github.com/aowola/makerbot-status
[en savoir +](https://github.com/rcppl/twizyrc/wiki/Solution-n%C2%B01-:-causer-en-S3G-via-USB)

### il faut un firmware spécifique pour cela ?
* a priori, il faut un "firmware capable of serial communication through the USB connector"

### comment relever l'état de l'imprimante sans dialoguer avec elle ?
* mettre une webcam devant et publier les images ou le stream video
* détecter la conso éléctrique globale et en déduire l'état
* détecter la température de la buse et en déduire l'état
* détecter le courant de chauffe de la buse et en déduire l'état
* détecter le bruit émis et en déduire l'état