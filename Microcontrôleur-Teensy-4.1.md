# Préambule
Dans la première version du DadOne, on utilisait une RCM 6700 Rabbit, processeur rapide son époque mais qui commence à dater et ne permet la compilation que sur un PC Windows. J'avais donc dû installer une machine virtuelle et un Windows Seven pour pouvoir faire fonctionner cette affaire. Le manque de fiabilité de cette machine virtuelle et la vétusté relative du microcontrôleur m'ont amené à faire évoluer l'ensemble.
# Nouvelle solution matérielle
On utilise désormais un microcontrôleur Teensy 4.1, le plus puissant à ce jour de la gamme.

![Teensy 4.1](https://www.pjrc.com/store/teensy41_card11a_rev3.png)

Il s'agit d'un microprocesseur ARM Cortex M7 32 bits muni de noubreux type d'entrées sorties numérique, analogique et bus en tous genres. Il est utilisable avec un EDI Arduino et cadencé de 600MHz (tel que) à 1GHz (avec radiateur de refroidissement sur le processeur).


