DIRECTIVE FLOTTE : Acte de Piraterie

Combat de type : Flotte - Flotte

c1.capturerFlotte(numc1,numFlotte2);
Si la flotte attaquée est perdante alors elle est capturer (en partie)

c1.ajouterReputation(Const.REPUTATION_PIRATERIE-(f2.getPuissance()/5)-Math.max(0,100));
Le commandant attaquant via la DIRECTIVE Acte de Piraterie perd en réputation
Perte de réputation = Const.REPUTATION_PIRATERIE-(f2.getPuissance()/5)-Math.max(0,100)
Const.REPUTATION_PIRATERIE = -100
f2.getPuissance()/5 = puissance de la Flotte attaquée / 5
Variable Math.max(0,100) = 100
**Au TOTAL = -100 - variable Flotte - 100**