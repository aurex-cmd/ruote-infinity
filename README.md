# Route Infinita

Gioco di guida infinito al tramonto, in 3D (Three.js r128).
Nessun traffico, nessun limite: si guida quanto si vuole, anche fuori strada.

Sei scenari, da scegliere all'avvio:
- **Deserto**: strada americana con cactus, pali della luce, mesas e canyon.
- **Neve**: strada tra campi innevati e foreste di abeti, un lago ghiacciato, montagne bianche,
  baite con le finestre accese e neve che cade; col buio compaiono le stelle e l'aurora boreale.
- **Città**: strada tra i grattacieli, le insegne e i riflessi della sera.
- **Vulcano**: una strada tra mare e lingue di sabbia, a tratti sommersa dall'acqua, dune con lagune da esplorare, poi
  rocce nere e colate di lava da attraversare, e dopo dune scure che schiariscono fino a una lunga spiaggia; in fondo il vulcano in eruzione, con il fumo che cresce fino a coprire il sole.
- **Faro**: una scogliera in tempesta al tramonto, con un faro in fondo: tratti di foschia che riflettono il sole, onde e
  faraglioni, cascate, gallerie nella roccia, poi una spiaggia chiara con un relitto e la casa di un pescatore. Qui non fa mai notte.
- **Isola**: un'isola con il vulcano al centro, tra boschi, prati e il mare; foschia, pioggia, tratti di strada sterrata
  e un tramonto che arriva presto e accende la nebbia.
- **Colli** (in prova, non ancora selezionabile): un bosco autunnale con i rami che si chiudono sopra la strada, tra colli e campi, in una nebbia fitta e calda;
  fasci di luce tra le chiome, foglie che volano dietro l'auto e catarifrangenti che disegnano le curve.

Le auto si scelgono all'avvio: Corvette rossa con strisce bianche, Jeep Renegade nera,
Alfa Romeo Stelvio Quadrifoglio nera, Alfa Romeo Giulia Quadrifoglio rossa, Mario Kart (150 mph), General Lee, Fiat 500, Ferrari F10 (210 mph), Volkswagen T1 rosso e crema, Lamborghini Aventador nera o gialla, Fiat Panda 4x4 bordeaux.
Velocità massime: 200 mph (Corvette, Stelvio, Panda), 170 mph (Jeep), 250 mph (Lamborghini, 120 mph sulla sabbia);
sulla sabbia le altre arrivano a 80 mph.

## Come giocare
Apri `index.html` in un browser (meglio servito da un server web, per la radio:
ad esempio `python3 -m http.server` nella cartella). Su telefono si usano i tasti a schermo,
su computer le frecce.

## Crediti
- Musica alla radio nei Colli: "Autumn Day" di Kevin MacLeod (incompetech.com), licenza Creative Commons Attribution 4.0.
- Musica alla radio nel Faro: "Helios" di Scott Buckley (scottbuckley.com.au), licenza Creative Commons Attribution 4.0 — accorciato, inizio un po' più forte.
- Mondo Vulcano: "Mount Fuji" di arizonaguide (Sketchfab), licenza CC BY 4.0; sabbia, rocce e lava (anche nel Faro) di Poly Haven e ambientCG (CC0).
- Musica alla radio: "Bama Country" (deserto), "Island Meet and Greet" (isola) e "Neon Laser Horizon" (città) di Kevin MacLeod (incompetech.com),
  licenza Creative Commons Attribution 4.0 — https://creativecommons.org/licenses/by/4.0/
  (il file è stato equalizzato per suonare come una radio).
- Musica alla radio sulla neve: "Valhalla" di Alexander Nakarada (CreatorChords), licenza Creative Commons Attribution 4.0 —
  https://alexandernakarada.bandcamp.com
- Auto: "Chevrolet Corvette Stingray" di JUST GAME (https://sketchfab.com/JUSTGAME), da Sketchfab,
  licenza Creative Commons Attribution 4.0 — riverniciata in rosso e convertita in glTF (`models/corvette.json`).
  Originale: https://sketchfab.com/3d-models/chevrolet-corvette-stingray-9dbce926ee86443f9ec8d7c4a1d231cd
- Auto alternativa: "2015 Jeep Renegade" di ActsOfDoge (https://sketchfab.com/ActsOfDoge), da Sketchfab,
  licenza Sketchfab Standard — riverniciata in nera e convertita in glTF (`models/jeep.json`).
  Originale: https://sketchfab.com/3d-models/2015-jeep-renegade-3021f548074648e3b723396ac8833710
- "2017 Alfa Romeo Stelvio Quadrifoglio" di tonielpro520 (https://sketchfab.com/tonielpro520), da Sketchfab,
  licenza Creative Commons Attribution 4.0 — alleggerita, riverniciata in nero e convertita in glTF (`models/stelvio.json`).
  Originale: https://sketchfab.com/3d-models/2017-alfa-romeo-stelvio-quadrifoglio-b6e382aee4a44fb3b1222d7191470640
- "Lamborghini Aventador" di Arion Digital (https://sketchfab.com/andrewswihart), da Sketchfab,
  licenza Creative Commons Attribution 4.0 — riverniciata in nero (`models/aventador.json`) e nel giallo originale
  (`models/aventador-gialla.json`), convertita in glTF.
  Originale: https://sketchfab.com/3d-models/lamborghini-aventador-888e37a3641d4f7b94bc1a39396e2441
- "FIAT Panda 4x4" di Duhyeen (https://sketchfab.com/veedduh), da Sketchfab, licenza Sketchfab Standard —
  alleggerita, riverniciata in bordeaux e convertita in glTF (`models/panda.json`).
  Originale: https://sketchfab.com/3d-models/fiat-panda-4x4-5f4f1ce29e884dd19c4eea5fb13606ae
- "1985 DeLorean DMC-12 Time Machine BTTF" di Ddiaz Design, da Sketchfab,
  licenza Creative Commons Attribution-NonCommercial-ShareAlike 4.0 — semplificata, prese d'aria posteriori scurite,
  convertita in glTF (`models/delorean.json`).
  Originale: https://sketchfab.com/3d-models/1985-delorean-dmc-12-time-machine-bttf-c6d865257d344523be373f543323ae18
- "Abrams M1A1 [Free]" di DerpDude, da Sketchfab, licenza Creative Commons Attribution 4.0 —
  alleggerito e convertito in glTF (`models/tank.json`).
  Originale: https://sketchfab.com/3d-models/abrams-m1a1-free-1b4a0b196df14e67bce38ed6fef7d944
- "Sopwith Camel" di bradacvojtech, da Sketchfab, licenza Creative Commons Attribution 4.0 —
  semplificato, tolto il piano a terra, elica separata per farla girare, convertito in glTF (`models/camel.json`).
  Originale: https://sketchfab.com/3d-models/sopwith-camel-70ad9a87976e4d4eaeedaa4cd78dc94b
- "Santa Claus" di MATB, da Sketchfab, licenza Creative Commons Attribution 4.0 — Babbo Natale sulla slitta,
  semplificato e convertito in glTF (`models/santa.json`).
  Originale: https://sketchfab.com/3d-models/santa-claus-fff7fc4dd7b84e0992ffbb10aeb4a3b1
- "Santa Reindeer" di Brian Trepanier, da Sketchfab, licenza Creative Commons Attribution 4.0 —
  semplificata (da 611 mila a 22 mila triangoli) e convertita in glTF (`models/reindeer.json`).
  Originale: https://sketchfab.com/3d-models/santa-reindeer-9390ef7065484d0099cc957bb07aabff
- "The Red Baron" di DFS studio, da Sketchfab, licenza Creative Commons Attribution 4.0 — il triplano Fokker Dr.I,
  tenuto come modello fisso (il file scaricato era incompleto), elica separata, convertito in glTF (`models/baron.json`).
  Originale: https://sketchfab.com/3d-models/the-red-baron-de29b67d3f58437eb01c965f642cf873
- "Chapman '73 Cop cruiser - Low poly model" di Daniel Zhabotinsky, da Sketchfab, licenza Creative Commons Attribution 4.0 —
  l'auto della polizia, portiere posteriori ridipinte di bianco, lampeggianti separati, convertita in glTF (`models/police.json`).
  Originale: https://sketchfab.com/3d-models/chapman-73-cop-cruiser-low-poly-model-b71558486d024ecc8dc4abbb1263f022
- "The Batman Begin Tumbler" di XGLOL235, da Sketchfab, licenza Creative Commons Attribution 4.0 — la Tumbler,
  centrata e ingrandita (circa 6,2 m), ruote posteriori separate, convertita in glTF (`models/tumbler.json`).
  Originale: https://sketchfab.com/3d-models/the-batman-begin-tumbler-83b64fe11adc43dba84a3f27aa0e7ec1
- "2017 Alfa Romeo Giulia Quadrifoglio" di adrianaflak09 (https://sketchfab.com/adrianaflak09), da Sketchfab,
  licenza Creative Commons Attribution 4.0 — texture ridotte, compressa e convertita in glTF (`models/giulia.json`).
  Originale: https://sketchfab.com/3d-models/2017-alfa-romeo-giulia-quadrifoglio-6ab89536590d478598d64396ad4ac4ca
- "Mario Kart" di TheShibeLord (https://sketchfab.com/TheShibeLord), da Sketchfab, licenza Creative Commons
  Attribution 4.0 — ingrandito del 30%, ruote separate, convertito in glTF (`models/kart.json`).
  Originale: https://sketchfab.com/3d-models/mario-kart-66cc131575344ab69238ec5872f24927
- "Dodge Charger Dukes Of Hazzard general lee" di zairiq-zairiq-123-pixar-cars-bfdi (https://sketchfab.com/zairiqzairiqpixarcarsbfdi),
  da Sketchfab, licenza Creative Commons Attribution 4.0 — convertito in glTF (`models/lee.json`).
  Originale: https://sketchfab.com/3d-models/dodge-charger-dukes-of-hazzard-general-lee-eb6dacb304c4403b97345cffb514cf30
- "Fiat Nuova 500F" di freeReef (https://sketchfab.com/freeReef), da Sketchfab, licenza Creative Commons Attribution 4.0 —
  portata a grandezza reale, ruote separate, convertita in glTF (`models/f500.json`).
  Originale: https://sketchfab.com/3d-models/fiat-nuova-500f-0d1548037b7641f2b8fb32da8556018e
- "2010 Ferrari F10" di Dave Love (https://sketchfab.com/Tyler_Dave), da Sketchfab, licenza Creative Commons Attribution 4.0 —
  ruote separate, texture ridotte, convertita in glTF (`models/f10.json`).
  Originale: https://sketchfab.com/3d-models/2010-ferrari-f10-7ae43257b15c4c8fb59b49f8fc6eb5b4
- "VW T1 style Bus Free" di Libau Media (https://sketchfab.com/robinmikart), da Sketchfab, licenza Creative Commons
  Attribution 4.0 — convertito in glTF (`models/t1.json`).
  Originale: https://sketchfab.com/3d-models/vw-t1-style-bus-free-c6dc0d2275524bb1a43ddc398d2be3bc
- Isola: alberi, arbusti e terreni di Poly Haven (https://polyhaven.com), licenza CC0.
- Three.js (licenza MIT), caricato da cdnjs.
