# ArbreGame

Obre `../treegame.html` al navegador. És una aplicació estàtica: no necessita instal·lació ni servidor i es pot allotjar al mateix GitHub Pages que Plantgame.

Inclou 46 espècies i 233 fotografies, extretes del PDF «Nomenclatura. Reconeixement de plantes: arbres i palmeres», de Parcs i Jardins de Barcelona. `catalog.json` associa cada fotografia amb l'espècie i les pàgines del PDF corresponents. Les fotografies s'han extret dels objectes d'imatge, sense el fons ni els títols de les diapositives.

Quatre llistes de 10 arbres i una de 6 palmeres i cica. La cica no és una palmera; es conserva perquè forma part del material d'estudi.

Manté les funcions de Plantgame: resposta escrita aproximada o selecció, fases de nom científic i popular, diverses imatges per espècie, ordre aleatori, comptadors, cronòmetre, millors temps per llista, eliminació progressiva de distractors, avanç de pista amb penalització de 5 segons, zoom amb roda o pinça, teclat (Enter i +), reinici i pas a la llista següent.

Preferències i rècords independents: `treegame.selectedDeck` i `treegame.bestTimes` al localStorage del navegador. No modifica els de Plantgame.

Font de les fotografies: Parcs i Jardins de Barcelona, Institut Municipal. El PDF declara la llicència CC BY-NC-ND 4.0. Es conserva l'atribució a l'aplicació. La preparació local del joc no implica que s'hagi publicat ni que s'hagin obtingut permisos addicionals per distribuir una adaptació.
