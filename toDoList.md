* reproduire la solution de Jason George ([celle-ci](http://makezine.com/2013/11/27/makerbot-raspberrypi-google-chrome-happymaker/)) chez nous au moins pour sa partie Replicator et Rpi ([ca se passe là](https://github.com/rcppl/twizyrc/wiki/mise-en-oeuvre-d'octopi))

**C'est fait**, mais avec une version 0.11 d'OCtopi qui ne permet pas en l'état de converser via USB avec une Replicator2. Par contre, ca cause bien avec une Ultimaker2.

* refaire une Octopi en v0.12 et finir de la rendre compatible avec les Replicator2.

**C'est fait** mais quand on branche le cable USB sur une Replicator2 entrain d'imprimer, ca fige l'impression et ca ne montre pas grand chose à part la temperature de buse sur Octoprint. quand on branche le cable USB sur une Ultimaker2 entrain d'imprimer, ca fige aussi l'impression (too bad!).

* comprendre ce que fait réellement le bout de code (plugin GPX) permet à Octoprint (qui cause que en S3G) de piloter les Replicator2 qui causent pas nativement S3G.

* tester une version "Intranet" en utilisant la solution [OctoPrint](http://octoprint.org)

[Schéma d'archi](https://github.com/rcppl/twizyrc/raw/master/replica2.1.svg)

[repo git d'octoprint](https://github.com/foosel/OctoPrint)
<p>Gros avantage d'octoprint : ca pilote et monitore aussi les Ultimaker !! mais pour la FormLab et la Z18, on sait pas encore trop....</p>
