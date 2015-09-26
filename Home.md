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
* oui, en utilisant le protocol S3G [en savoir +](parler-en-S3G-sur-USB)

### il faut un firmware spécifique pour cela ?
* a priori, il faut un "firmware capable of serial communication through the USB connector"; 
La version de firmware sur nos Ultimaker semble ok car Octopi arrive à causer avec l'imprimante; Pour ce qui est des Replicator, on est en 7.6 et Octopi arrive aussi à causer avec (via le plugin GPX, cf TODO List plus bas); donc on n'a pas à chercher de firmwares autres que ceux qui sont déjà en place !

### comment relever l'état de l'imprimante sans dialoguer avec elle ?
* mettre une webcam devant et publier les images ou le stream video
* détecter la conso éléctrique globale et en déduire l'état
* détecter la température de la buse et en déduire l'état
* détecter le courant de chauffe de la buse et en déduire l'état
* détecter le bruit émis et en déduire l'état

### TODO List et état d'avancement de notre propre chantier
[sur cette page](https://github.com/rcppl/twizyrc/wiki/toDoList)