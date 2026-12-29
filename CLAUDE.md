# Phoebe : mémoire du projet

Ce fichier garde l'état du projet d'une session de travail à l'autre : décisions prises, chiffres de référence, points ouverts. À mettre à jour à chaque évolution notable. Dernière mise à jour : 29 décembre 2026.

## Le projet

Phoebe est un véhicule amphibie personnel imaginé par Guillaume Godet (Nantes) : un trike couché à assistance électrique qui roule, flotte et vole sur foils, pensé pour passer de la route à la rivière (l'Erdre).

Le nom vient de la titanide Phoebé : « je vais en Phoebe » = amphibie.

Intentions de départ : carrosserie low-tech, très légère mais solide ; passage facile de la route à l'eau ; un véhicule attachant.

**État : étude de concept. Rien n'est construit, calculé ni essayé.**

## Décisions prises par Guillaume

- Roues arrière motrices et roue avant directrice placée devant l'étrave, plutôt qu'une roue avant motrice, qui aurait traversé la coque.
- Roues arrière derrière l'arbre transversal (17 novembre 2026), pour charger la roue avant : voir « Devis de masses ».
- Batterie de 2 kWh, à l'avant du cockpit (18 novembre 2026), en deux caissons de part et d'autre de l'étrave.
- Foils du commerce pour le prototype (30 novembre 2026), pour voler à plus basse vitesse : deux foils Tribord WNG500 à aile de 1 200 cm² à l'avant, un foil Tribord WNG500 de 1 900 cm² à l'arrière. Voir « Foils du commerce pour le prototype ». La CAO n'est pas encore reprise.
- Prototype simplifié d'abord (30 novembre 2026) : foils avant vissés par leur platine sur une console fixe, sans charnière, pivot, sabot ni relevage ; roues relevables gardées. Voir « Prototype simplifié ».
- Moteur immergé (30 novembre 2026) : un Flipsky 65161 rapporté sur le mât du foil arrière par une bride, variateur au sec dans la coque. Pas de mât vendu déjà motorisé : voir « Foils du commerce pour le prototype ».
- Le projet ne se présente pas comme dérivé d'un autre véhicule : aucune référence à un projet d'origine, ni dans le dépôt ni sur le site.
- Une seule machine électrique sur l'arbre transversal, au sec (17 novembre 2026) : moteur d'assistance sur route, génératrice sur l'eau. Elle remplace le moteur de pédalier, abandonné. Pas de moteurs-roues.
- Objectif : le vol sur foils. Donc un second moteur, immergé, au pied du foil arrière, commandé depuis les leviers.
- Direction sur l'eau par le mât arrière orientable (poussée orientée).
- Équipements voulus : un seul phare à l'avant, de style vintage (deux phares n'ont pas de sens ; 17 novembre 2026), batterie, capote faisant panneau solaire et rangeable pour voler, siège inclinable (mode sieste), housses de foils pour la route, squelette porteur.
- Variantes demandées : une version de série au design haut de gamme, une version avec siège enfant à l'arrière.
- Conception en CAO paramétrique (CadQuery), versionnée dans ce dépôt.
- Position du pédalier confirmée le 17 novembre 2026 : sur sa potence, à x = 470, z = 570 (voir « Pédalier reculé »).
- **Le projet n'est pas open source** (17 novembre 2026). Ce véhicule n'existe pas dans le commerce, des brevets sont envisagés et une commercialisation doit rester possible. Tous droits réservés : voir `LICENCE.md`. Ne plus écrire « projet ouvert », « plans ouverts » ; les liens de discussion vers GitHub restent (voir « Propriété intellectuelle ») ; ne pas proposer de téléchargement du modèle ou des plans ; ne pas ajouter de détail technique nouveau sur le site sans l'accord de Guillaume.
- Une seule tension à bord : 48 V, pour la machine d'arbre comme pour le moteur immergé, donc une seule batterie.
- Changement de vitesses avec des pièces standard du commerce (voir « Pistes retenues »).
- Sur l'eau, la poussée du moteur immergé doit suivre le pédalage plutôt qu'une manette : conduite plus amusante (voir « Pistes retenues »).
- Foils avant repliés basculés vers l'avant pour porter la capote : **abandonné**. Guillaume ne le voulait que si la charnière et la position n'en étaient pas compliquées, or il faut tourner l'axe de charnière de 90° (joues à refaire, hors du plan du couple porteur) et retourner les ailes vers l'intérieur, sans quoi elles dépassent à 1,74 m de large sur route. Le visuel d'accueil du site est revenu aux foils repliés à la verticale.

## Architecture retenue

- **Coque** : 2,58 m × 0,74 m, lattes d'épicéa de 18 × 18 mm et toile tendue vernie (skin-on-frame).
- **Squelette en contreplaqué** : poutre de quille en caisson 120 × 60 mm, 13 couples dont 2 cloisons étanches et 2 couples porteurs doublés, étrave prolongée, tableau arrière et gousset.
- **Pédalier** : sur une potence en contreplaqué de 18 mm encastrée dans la poutre, entre les couples +320 et +540 (x = 470, z = 570). Il est fixe : c'est le siège qui coulisse pour s'adapter au pilote. Il n'est plus sur l'étrave (voir « Pédalier reculé » plus bas).
- **Foils avant** : deux foils en L d'une seule pièce, à coude arrondi (rayon 120 mm, corde constante de 150 mm), articulés sur le couple porteur avant (x = +100), repliés vers le haut sur route. Déployés, ils sont verrouillés en bas par un sabot (voir « Sabot de verrouillage »).
- **Foil arrière** : en T, sur une tête de safran relevable et orientable fixée au tableau.
- **Roues** : 20 pouces. Bras arrière tournés vers l'arrière (roues 270 mm derrière l'arbre, empattement de 2,40 m), relevables de 90° autour de l'arbre transversal (69° jusqu'au 18 novembre 2026) ; console de direction avant relevable sur l'étrave.
- **Transmission** : plateau de 42 dents, chaîne dans le caisson de quille (plan y = −35) jusqu'au pignon de 16 dents d'un moyeu à huit vitesses monté en renvoi sous le dossier (voir « Moyeu à vitesses en renvoi »). Un pignon de 16 dents vissé sur la fixation de disque du moyeu entraîne, par une chaîne courte à bâbord (plan y = +61), le pignon de 24 dents de l'arbre transversal de 25 mm (x ≈ −572), puis une chaîne et une roue libre par roue arrière. Brin tendu rectiligne entre deux galets vissés sur la semelle haute ; brin mou dans un fourreau au fond du caisson.
- **Direction** : deux leviers (x = −230, y = ±262) sur un longeron d'épicéa. Câbles sous gaine en va-et-vient : vers le palonnier de fourche du même côté, vers le palonnier de la tête de safran en croisant. Palonniers de ±75 mm, 30° de braquage. Les gaines passent sous le plat-bord puis sur les ponts, sans traverser la coque. Les deux directions restent reliées en permanence.
- **Freins** : tambours dans les moyeux arrière (un levier à double tirage, à bâbord), disque de 160 mm à l'avant (levier tribord). Un frein sur l'arbre ne servirait à rien : les roues libres sont dans les moyeux.
- **Sorties d'arbre** : platine en contreplaqué contre le couple porteur, tube traversant, toile pincée entre deux brides, joint à lèvre 25 × 35 × 7.

## Chiffres de référence

Calculés par le script (voir `cad/out/bilan.json`) :

| Grandeur | Valeur |
|---|---|
| Volume de coque sous le plat-bord | 416 L |
| Masse de calcul (véhicule, batterie de 2 kWh, pilote de 80 kg) | 170 kg (`mass_ref`, d'après le devis de masses) |
| Tirant d'eau à 170 kg | 178 mm |
| Tirant d'eau à 200 kg (avec un enfant) | 198 mm |
| Contreplaqué du squelette | ≈ 2,4 m², ≈ 12,4 kg en okoumé |
| Développement | huit vitesses, de 1,45 à 4,44 m par tour de pédalier : 7,0 à 21,3 km/h à 80 tr/min |
| Chaîne primaire | 2,99 m, 236 maillons |
| Chaîne secondaire | 36 maillons, entraxe de 100 mm |
| Moyeu à vitesses | axe à x = −491, z = 300 ; 17 mm sous le dossier (siège reculé), 23 mm au-dessus de la poutre |
| Hanche → axe de pédale, jambe tendue, siège reculé | 0,95 m |
| Réglage du siège | 180 mm de course : pilotes de 1,55 m (butée avant) à 1,89 m (butée arrière) ; Guillaume, 1,85 m, à 2 cm de la butée arrière |
| Pédalier au-dessus de l'assise | 0,30 m |
| Direction | 37,5 mm de course de câble, 23° de débattement des leviers |
| Lisses | 18,3 m, ≈ 2,7 kg |
| Largeur hors tout sur route | ≈ 1,00 m |
| Envergure des foils avant déployés | ≈ 1,74 m |

Estimés à la main, à confirmer :

- Masse à vide : environ 76 kg sans batterie d'après le devis de masses, après allègement du métal (voir « Devis de masses »). Les 50 à 55 kg visés au départ ne sont pas atteignables avec cette architecture.
- Vol à 170 kg (`vol_a_l_estime` dans le bilan) : les foils portent le poids vers 23 km/h avec un coefficient de portance de 0,6. Puissance électrique de 1,35 à 2,4 kW en croisière (finesse de 8 à 12, rendement de 0,55 à 0,65), soit 50 à 89 minutes avec la batterie de 2 kWh. La pointe du décollage n'est pas chiffrée.
- Budget du prototype : 6 000 à 12 000 € de matériel, médiane vers 8 000 €.
- Version de série : 18 000 à 25 000 € en petite série.

## Pédalier reculé (16 novembre 2026)

Le modèle précédent plaçait le pédalier sur l'étrave, à x = 950, z = 480. Trois choses ne tenaient pas :

- la cloison avant est à x = 1014 : ni le plateau ni les manivelles de 170 mm ne pouvaient tourner ;
- la hanche du pilote est vers x = −280 : il fallait des jambes de 1,18 m (la maquette web trichait ainsi) ;
- les talons passaient sous le niveau des varangues.

Le pédalier a donc été reculé de 48 cm et monté de 9 cm, sur une potence. Il est réglé pour Guillaume, qui mesure 1,85 m : siège presque en butée arrière, à sa position d'origine. Demande de Guillaume : le siège doit coulisser d'avant en arrière pour s'adapter au pilote. Il avance donc de 180 mm au plus sur ses rails pour les pilotes plus petits (environ 5 cm par 10 cm de taille). Les tailles sont estimées avec un rapport jambe / taille de 0,503 (`leg_ratio`), à vérifier sur un gabarit. Les leviers et le centrage des masses ne changent pas pour Guillaume ; un pilote petit se retrouve plus en avant des leviers, qui restent fixes. L'alternative, avancer le siège de 35 cm en gardant le pédalier près de l'étrave, a été écartée : Guillaume a confirmé le pédalier sur potence le 17 novembre 2026. Tout suit `bb_x` et `bb_z` dans `Params`.

Conséquences : l'avant du cockpit (x = 600 à 1014) est libre, et le prolongement de l'étrave vers l'arrière (x = 840 à 1014) ne sert plus au pédalier.

## Moyeu à vitesses en renvoi (modélisé le 17 novembre 2026)

Un moyeu de vélo à huit vitesses à frein à disque (type Shimano Nexus ou Alfine 8, plage de 307 %) est tenu par son axe entre deux platines d'aluminium de 6 mm vissées sur les flancs de la poutre, sous le dossier. La chaîne primaire entraîne son pignon ; un pignon vissé sur sa fixation de disque entraîne l'arbre transversal par une chaîne courte, à bâbord. Commande par une poignée tournante sur le levier de direction tribord. Tout suit `hub_x`, `hub_z` et les `z_hub_*` dans `Params`.

- **Dentures** : 42 → 16, puis 16 → 24 (au lieu de 42 → 18 et 18 → 24 prévus : même rapport global, mais des pignons plus petits, sans quoi rien ne passait). Rapport d'entrée de 2,62, au-dessus du minimum habituel de ces moyeux.
- **Place** : elle est comptée. Le moyeu est coincé entre le dossier (17 mm de jeu, siège en butée arrière), la poutre (23 mm), le couple −440 et l'arbre. Il ne peut ni avancer ni monter. Un dossier qui fléchit sous le pilote peut le toucher : à raidir, ou à protéger par un carter.
- **Galets arrière déplacés** : galet tendu à x = −479,5, ramené à 11 dents ; galet mou à x = −530. La lumière arrière de la semelle passe de 147 à 120 mm.
- **Tension** : les platines ont une lumière de 16 mm dans l'axe moyeu → arbre, pour tendre la chaîne secondaire. La chaîne primaire n'a toujours pas de tendeur.
- **Platine bâbord** : sur une cale de 14,5 mm, parce que le moyeu est décalé de 7 mm vers bâbord pour aligner son pignon sur le plan de chaîne.
- **À vérifier sur les fiches** : largeur de 135 mm, ligne de chaîne de 42 mm, diamètre du corps (104 mm retenus), position de la fixation de disque. Les moyeux Shimano de ce type sont en Center Lock : il faut un adaptateur six trous ou un pignon Center Lock, à trouver dans le commerce. Rondelles anti-rotation à choisir selon l'angle des lumières.
- Le moyeu gauche des roues garde sa roue libre inversée. Variante pour la série : un bloc moteur et boîte de vitesses intégrés dans le pédalier, en 48 V.

## Machine d'arbre (modélisée le 17 novembre 2026)

Un moteur sans balais (encombrement retenu : 63 mm de diamètre, 74 mm de long, noté de mémoire) est en prise permanente sur l'arbre transversal par une chaîne : couronne de 36 dents sur l'arbre, pignon de 11 dents, rapport 3,27, 44 maillons, plan y = −80 (tribord). Il est vissé sur une platine d'aluminium de 6 mm fixée au flanc tribord de la poutre, derrière le couple porteur, au-dessus de la poutre (axe à x = −669, z = 291, 25 mm au-dessus de la poutre). Tout suit `gen_*` et `z_gen*` dans `Params`.

- **Couronne limitée à 36 dents** par le dossier : 14 mm de jeu, siège en butée arrière. 48 dents ne passent pas.
- La machine ne pouvait pas se visser contre le couple porteur : il est ouvert à cette hauteur. D'où la platine sur la poutre.
- La gaine du frein arrière tribord, qui traversait au-dessus de l'arbre, passe maintenant au-dessus de la couronne, sous le dossier.
- Le moteur de pédalier a disparu du modèle ; la ligne de chaîne du pédalier passe de 50 à 45 mm.

## Relevage des foils (modélisé le 17 novembre 2026)

Principe : un secteur à gorge, solidaire du foil et centré sur son axe, garde un bras de levier constant sur les 180° de rotation. Le relevage ne porte que le poids du foil ; en vol, l'effort est repris par les charnières et les sabots de verrouillage. Masses supposées, à remplacer par celles des foils réels : 2,3 kg par foil avant (centre de gravité à 0,55 m de l'axe), 6 kg pour le foil arrière avec son moteur (à 0,60 m). Tout suit `lift_*`, `foil_*` et `rud_*` dans `Params`.

- **Foils avant** : secteur de 70 mm de rayon (limité par le plat-bord), vissé sur la platine de mât, devant la ferrure porteuse (appelée « joue » dans la suite). Couple maximal de 12 N·m, soit 18 kg de traction sans aide, pour 22 cm de bout. Un sandow de rappel compense le poids : attaché au secteur, renvoyé sur un réa de la joue, ancré en bas de la joue, côté cockpit. Il lui faut environ 225 N à mi-course. Le bout passe par deux filoirs sur la joue et file au taquet coinceur sur le plat-bord (x = −120).
- **Foil arrière** : secteur de 90 mm (limité par le palonnier), claveté sur l'axe de relevage, à bâbord de la tête de safran. L'axe doit donc être solidaire du mât et transmettre 35 N·m. Le bout descend à une poulie sur le tableau, à 15 mm de l'axe de direction pour ne pas gêner le braquage, passe sur le pont arrière et rejoint un palan à six brins le long du plat-bord bâbord. Environ 65 N au garant sans les frottements, pour 1,7 m de cordage à reprendre. Taquet à x = −200. Pas de rappel : un vérin à gaz est à étudier.
- **Non traité** : départ de la descente (foil replié à la verticale, il faut le décoller de sa butée : ressort ou second bout), tenue du sandow, trajectoires pendant la rotation et pendant le braquage du mât arrière (seules les positions extrêmes sont contrôlées), contact des bouts avec la toile du pont.

## Ferrure porteuse des foils avant (modélisée le 17 novembre 2026)

Le recalcul des charnières a montré deux choses. D'abord le sabot soulage la goupille de charnière, mais pas les vis : 3,3 kN par vis à trois fois la charge, contre 3,6 kN sans lui, soit 17 MPa de pression dans l'okoumé. Ensuite, et surtout, le moment des deux foils doit traverser le fond du couple porteur, entaillé pour la poutre de quille : il n'y restait que 25 mm de contreplaqué, soit environ 130 MPa à une seule fois la charge. Le contreplaqué seul ne pouvait pas porter le vol.

Guillaume a ouvert la porte à l'aluminium là où le bois ne convient pas. Les quatre joues de charnière sont donc remplacées par une **ferrure porteuse** : deux tôles d'aluminium de 6 mm, d'un seul tenant d'une charnière à l'autre, plaquées sur les deux faces du couple porteur. Le bois garde la forme et tient les lisses ; l'aluminium porte l'effort concentré. Tout suit `ferrure_poly`, `FERRURE_BOLTS` et `floor_over_foil`.

- **Forme** : le contour du couple, en retrait de 26 mm de la toile pour passer derrière les lisses (aucune encoche), avec les oreilles de charnière au-dessus du plat-bord. 14 vis M8 de couture. Les axes de charnière et de verrou portent directement dans l'aluminium (26 MPa à trois fois la charge).
- **Varangue haute** : au-dessus de la poutre, tôles et contreplaqué montent à 62 mm au lieu de 25. C'est le maximum : l'assise du siège avancé passe 5 mm au-dessus. Les rails du siège s'arrêtent contre la ferrure, sur une équerre.
- **Contraintes de flexion, tôles seules** (80 % de 170 kg sur les foils avant) : 60 MPa au milieu à une fois la charge, 180 MPa à trois fois ; 32 MPa dans le bras. La marge sur la limite élastique tombe à 1,3 à trois fois la charge : passer à 8 mm si l'essai statique le demande. À comparer à la limite élastique de l'alliage choisi (de l'ordre de 240 MPa pour du 6061-T6, de mémoire, à vérifier).
- **Masse** : 2,6 kg pour les deux tôles, soit environ 1,3 kg de plus que les quatre joues.
- **Non traité** : flambement du bord comprimé des tôles, corrosion et isolation entre aluminium et vis inox, découpe (laser ou jet d'eau, la pièce fait 0,96 m de large). Le couple porteur arrière avait le même défaut : voir « Ferrure porteuse arrière ».

## Goupilles commandées depuis le siège (modélisées le 18 novembre 2026)

Les goupilles des positions chargées (foils avant déployés, bras arrière, console de direction avant, mât arrière) sont poussées par un ressort dans un piston : pointe chanfreinée, elles s'enclenchent seules quand la pièce arrive en place, et se libèrent par un câble sous gaine depuis une tirette sur le longeron des leviers (x = −420, −385, −350). Un témoin orange sur le piston montre qu'elles sont en place. Sous charge, la goupille travaille en cisaillement : on ne peut pas la libérer par erreur. Les positions non chargées (foils relevés, mât arrière relevé ou à mi-course) sont tenues par les bouts : la tête de safran n'a plus qu'un trou, en bas. La console avant se relève par un bout jusqu'à un taquet sur le plat-bord tribord (x = 30). Pistons estimés à 0,12 kg pièce, à trouver dans le commerce. Tout suit `tir_x` et `taquet_console_x`. Publié sur le site (animations) le 30 novembre 2026.

- **Non traité** : étanchéité des gaines du sabot, piston réel, effort de la tirette.

## Devis de masses (17 novembre 2026)

`python3 cad/devis_masses.py` pèse les pièces dessinées par leur volume, donne une masse estimée aux pièces du commerce et ajoute ce qui n'est pas modélisé (toile, visserie, capote, variateurs, batterie de 12 kg). Résultat dans `cad/out/devis-masses.json`. Tout est à l'estime, aucune pièce n'a été pesée ; le pilote est pris à 80 kg, découpé en quatre segments.

- **Masse à vide : environ 76 kg sans batterie, 88 kg avec la batterie de 2 kWh (12 kg)**, loin des 50 à 55 kg visés. Foils, ferrures et relevage 19 kg ; roues, direction et freins 17,5 kg ; bois 15,5 kg ; transmission 7,5 kg ; non modélisé 14,5 kg. Avec le pilote : 168 kg, arrondis à 170 kg pour tous les calculs (`mass_ref`). Batterie passée de 1 à 2 kWh le 17 novembre 2026, à cause des pointes de courant du moteur immergé.
- **Allègement du 17 novembre 2026** (5,7 kg gagnés sur 82) : arbre creux de 25 × 3 (1,7 kg au lieu de 3,9), flasques de bras ajourés, sabots en deux flasques de 16 mm au lieu d'un bloc, rails du siège en tube carré, secteur de relevage arrière à rayons. Ce qui reste lourd est surtout du commerce ou de l'estimé : capote 4 kg, moteur immergé 3 kg, toile 3 kg, colle et visserie 2,5 kg, roues 5 kg. Pour descendre nettement, il faudrait renoncer à un équipement, pas ajourer davantage.
- **Centrage sur route, avant correction** : avec les roues devant l'arbre (x = −302), le centre de gravité en charge (x = −291) était au droit des roues arrière : 99 % du poids sur elles, moins de 1 kg sur la roue avant. Déplacer la batterie ne donnait que 6 kg.
- **Roues reculées (décision de Guillaume, 17 novembre 2026)** : `arm_dx = −270`, les roues sont derrière l'arbre, à x = −841. Empattement de 2,40 m ; avec la batterie à l'avant, 74 % du poids sur l'arrière et 44 kg sur la roue avant. Aucune collision nouvelle. La roue relevée bascule vers l'arrière et le haut. Relevage porté de 69 à 90° le 18 novembre 2026 (décision de Guillaume) : son bas passe de 5 à 62 mm au-dessus de la flottaison à 170 kg coque à plat, 42 mm avec un enfant, environ 5 cm avec l'assiette réelle. Le trou « relevé » du flasque est à 130 mm derrière l'arbre, à sa hauteur. Aucune collision nouvelle. Au-delà de 100°, la roue ne monte presque plus et avance vers le cockpit. Non revu : le cheminement des gaines de frein arrière, les chaînes des bras, le rayon de braquage avec cet empattement, l'effet du siège enfant.
- **Batterie à l'avant du cockpit (décision de Guillaume, 18 novembre 2026)** : deux caissons de 220 × 95 × 140 mm (2,9 L chacun, encombrement supposé), posés sur la poutre de part et d'autre de l'étrave, entre le couple +760 et la cloison avant (x = 780 à 1000), sous le plat-bord et hors de portée des pieds. Tout suit `batt_*`. Non dessiné : sangles, étanchéité, câble de puissance jusqu'au moteur immergé (environ 2,3 m, à dimensionner pour plus de 100 A), variateurs. L'encombrement correspond à du lithium-ion classique. Une batterie LFP de 2 kWh regardée le 18 novembre 2026 (EcoFlow, 17,1 kg, 348 × 198 × 285 mm, 1 602 €) ne rentre pas à l'avant : en LFP il faudrait deux modules de 1 kWh et agrandir la place, par exemple en raccourcissant le prolongement de l'étrave. Choix entre masse et sécurité à faire par Guillaume.
- **Sur l'eau, à 168 kg** : la coque flotte l'arrière enfoncé de 1,6°, le tableau cale 9 cm et garde 16 cm de franc-bord (3,7° et 12 cm avec la batterie derrière le siège). L'étrave sort encore de l'eau. Les roues arrière relevées à 90° restent hors de l'eau, à environ 5 cm (elles trempaient avec l'ancien relevage de 69°).
- **Centrage avec la batterie à l'avant** : centre de gravité en charge à x = −210, 74 % du poids sur les roues arrière, 44 kg sur la roue avant (48 kg pour un pilote de 1,60 m). En vol, 79 à 83 % du poids sur les foils avant : le foil arrière ne porte presque plus que 20 %.
- **Parts de calcul** : 80 % du poids sur les foils avant en vol (`foil_share`), 75 % sur les roues arrière sur route (`rear_share`).

## Ferrure porteuse arrière (modélisée le 17 novembre 2026)

Même défaut qu'à l'avant : sur route, les roues poussent vers le haut à ±430 mm et le poids descend au milieu, or le couple porteur arrière n'a que 25 mm de contreplaqué au-dessus de la poutre. L'arbre d'acier ne passe pas ce moment : ses paliers à rotule sont des appuis simples, il ne porte que son propre porte-à-faux. Calcul : 75 % de 170 kg sur les deux roues arrière (`rear_share`), poids repris au milieu. Tout suit `t_ferr_ar`, `ferr_ar_top` et `FERR_AR_BOLTS`.

- **Contreplaqué seul** : 69 MPa au milieu dès une fois la charge. Il ne tenait pas.
- **Ferrure** : les deux équerres de verrou des bras deviennent une seule tôle d'aluminium, d'un palier à l'autre, sur la face arrière du couple. Son âme monte à z = 330 au-dessus de la poutre, avec un bord tombé de 22 mm pour la raidir. Une encoche à tribord laisse passer la chaîne et la couronne de la machine d'arbre. Épaisseur de 4 mm seulement : la machine d'arbre est 1 mm derrière. 27 MPa au milieu à une fois la charge, 80 MPa à trois fois ; 34 MPa sous l'encoche. Masse : 0,9 kg.
- **Arbre** : creux, 25 × 3 mm (`shaft_bore`). 165 mm de porte-à-faux entre la roue et le palier, 101 MPa à une fois la charge, 303 MPa à trois fois. Il faut un tube d'acier allié à plus de 450 MPa de limite élastique (type 25CrMo4, à vérifier) : ni inox courant, ni tube de construction.
- **Goupille de bras** : la roue est à 270 mm de l'arbre et la goupille à 130 mm au-dessus. Elle reçoit 1,3 kN à une fois la charge, 3,9 kN à trois fois, d'avant en arrière, donc hors du plan du couple. Une éclisse d'aluminium de 160 mm, vissée sur le plat-bord, renvoie cet effort dans la lisse.
- **Centrage** : confirmé par le devis de masses, voir « Devis de masses ».
- **Non traité** : vissage de l'éclisse dans l'épicéa (environ 0,8 kN par vis à trois fois la charge avec cinq vis), flambement, part réelle du poids qui arrive par les lisses plutôt que par le milieu.

## Sabot de verrouillage et foil à coude arrondi (modélisés le 17 novembre 2026)

En vol, la portance s'applique en dehors de la charnière : elle cherche à replier le foil vers l'extérieur, et le mât tire donc sur la coque. Le sabot le retient 152 mm sous la charnière (goupille à z = 335), au lieu des 35 mm de la goupille de charnière. Tout suit `shoe_*` et `foil_elbow_r` dans `Params`.

- **Sabot** : une console en aluminium sur le flanc (deux flasques de 16 mm), terminée par une chape. Un tenon fixé à la face intérieure du mât y entre quand le foil se déploie ; une goupille de 10 mm les traverse. Le sabot est serré autour du couple porteur par deux tirants M8 qui passent de part et d'autre de la ferrure porteuse, jusqu'à une contre-plaque appuyée sur le chant intérieur du couple. Une cale de contreplaqué remplit les 6 mm entre la toile et le couple. Rien n'est vissé dans le chant du contreplaqué.
- **Efforts** (hypothèse : 80 % de 170 kg sur les deux foils avant, portance au milieu de l'aile) : 667 N par foil, 162 N·m autour de la charnière, 1,1 kN au sabot, 3,2 kN à trois fois la charge, soit 1,6 kN par tirant. Sans sabot, la goupille de charnière prendrait 14 kN à trois fois la charge.
- **Encombrement** : il dépasse le flanc de 110 mm et reste dans la largeur sur route. Son dessous est à 2 mm de la flottaison à 170 kg : il traîne dans l'eau, et trempe avec un enfant à bord. À remonter si la hauteur de la charnière le permet.
- **Foil** : le coude arrondi remplace l'assemblage d'un mât et d'une aile. La corde est constante (150 mm au lieu de 120 pour le mât et 180 pour l'aile) : la surface portante projetée passe de 0,067 à 0,056 m² par foil, à envergure égale (1,74 m). Ce n'est plus un mât de foil du commerce : pièce à faire faire, en carbone ou en profilé d'aluminium cintré (masse à revoir, l'hypothèse de 2,3 kg date du carbone).
- **Non traité** : étanchéité des deux tirants à travers la toile, fixation du tenon sur le mât, mise en place de la goupille depuis le siège (le sabot est hors de la coque, à bout de bras), efforts latéraux en virage, vitesse de décollage avec la surface réduite.

## Foils coulissant dans un puits : écarté (17 novembre 2026)

Idée venue des dériveurs à foils BirdyFish et Ioda (Saint-Herblain). Une variante à foils en arc de cercle coulissant dans un puits courbe a été dessinée puis retirée du modèle, à la demande de Guillaume. La version à charnières reste la seule.

- **Pourquoi** : la coque est trop peu haute. Le puits ne guidait le foil que sur 276 mm, d'où 6,3 kN sur l'appui bas à trois fois la charge, contre 3 kN par vis pour les charnières. Le foil ne se manœuvrait plus depuis le siège et il fallait le retirer pour rouler.
- **L'Ioda réel** (vidéo de montage) : des L en aluminium d'une seule pièce, à coude arrondi. Le mât droit coulisse dans un puits droit, l'aile reste sous la coque. Enfilés par en dessous, ils restent à bord. Sur route, une telle aile resterait déployée sous la coque : la charnière reste préférable.
- **À reprendre peut-être** : le coude arrondi d'une seule pièce, le verrouillage par un axe retenu par un sandow, une position mi-hauteur pour quitter la cale, un sandow sur crochet pour tenir le foil relevé.
- **Question ouverte** : comment l'Ioda règle son altitude avec une aile horizontale. À demander au constructeur.
- **Brevet** : une demande française FR3134792A1 (« hydroptère à foil rétractable ») est apparue dans la recherche. Ni lue ni attribuée.

## Canoë amphibie à cadres de BMX : idées à reprendre (vidéo vue le 29 décembre 2026)

Vidéo envoyée par Guillaume (Facebook, auteur non identifié) : un canoë en toile sur membrures ployées, transformé en tricycle couché amphibie avec deux cadres arrière de BMX, des pièces de kart et des pales actionnées par le pédalier. Analysée sur les images et les sous-titres incrustés, sans le son. L'auteur parle d'une traversée de l'Écosse en pédalant ; série à suivre. Rien de ce qui suit n'est décidé ni modélisé.

- **Mécanique fixée en haut des plats-bords** : platines d'aluminium vissées sur les plats-bords, tube transversal serré par des étriers en U. Rien ne traverse la toile et tout se démonte. Piste pour la console fixe des foils avant du prototype simplifié, encore à dessiner ; à comparer aux sorties d'arbre actuelles (toile pincée entre deux brides).
- **Supports d'axe réglables** : platines à plusieurs rangées de trous, pour régler la garde au sol sur route et l'immersion des pales sur l'eau. Pour le prototype, des trous oblongs ou une série de trous sur les supports des bras arrière et sur la console des foils permettraient de régler avant de figer les cotes.
- **Paliers à semelle du commerce** boulonnés sur une plaque : même logique que les paliers UCP205 de Phoebe, simple et remplaçable.
- **Relier les deux bras arrière** : ses deux cadres de BMX pivotaient chacun de son côté ; il a dû les solidariser par un tube d'acier et les potences des BMX. À vérifier pour Phoebe : un tube de torsion commun entre les deux bras, ou des goupilles qui suffisent à les tenir ensemble.
- **Une seule commande pour la route et l'eau** : guidon pivotant sur un rail coulissant, qui libère le dessous du siège pour le rangement. Phoebe a déjà ce principe (leviers reliés à la fourche et à la tête de safran).
- **Leçons de son essai sur l'eau** : il lui manquait un safran, les roues ne dirigeant rien sur l'eau, et ses pales étaient trop étroites. Confirme le choix du mât arrière orientable pour diriger, et du moteur immergé plutôt que des pales.
- **À ne pas reprendre** : sa coque à membrures fines ployées, plus légère que des couples en contreplaqué mais incapable de reprendre les efforts des foils ; ses adaptateurs de récupération entre l'axe et les roues (BMX, kart), devenus le point faible pendant la traversée.

## Pistes retenues, pas encore modélisées (17 novembre 2026)

**Une seule tension, 48 V.** La machine d'arbre et le moteur immergé ont chacun leur variateur (type VESC, à vérifier), sur le même bus 48 V, reliés par bus CAN. Le moteur immergé demande 30 à 50 A sous 48 V en croisière (voir « Chiffres de référence »). Moteur proposé par Guillaume le 17 novembre 2026 et retenu le 30 : le Flipsky 65161 des efoils, annoncé 6 kW en pointe, 6 à 20S, 100 ou 120 KV, arbre de 12 mm, IP68, environ 365 € (fiche AliExpress ; masse non relevée). À 48 V, 6 kW font 125 A : le variateur, les câbles et la batterie se dimensionnent sur cette pointe, pas sur le courant de croisière. D'où la batterie de 2 kWh (environ 42 Ah, 12 kg), et une limite de courant à régler au variateur, vers 60 à 80 A (estimation). Pour rester un vélo à assistance sur route : 250 W nominaux, assistance seulement quand on pédale, coupée à 25 km/h. Avec un moteur bridé par logiciel plutôt qu'un kit marqué 250 W, ce statut est plus discutable : à vérifier.

**Pédalier électrique sur l'eau (« pedal-by-wire »).** Aucune chaîne ne peut atteindre le moteur immergé, et roues relevées la transmission tourne à vide. La machine d'arbre sert donc de génératrice : elle oppose une résistance au pédalage, mesure la puissance fournie (tension × courant) et la renvoie sur le bus 48 V. Règle de poussée retenue : poussée = gâchette + k × puissance pédalée, plafonnée ; la gâchette donne la base, les jambes modulent (voler avec k seul demanderait 125 à 200 W en continu). Mesure lissée sur au moins un tour de pédalier ; descente progressive de la poussée sur 1 à 2 s quand on cesse de pédaler, pour ne pas faire retomber la coque. Si le bus CAN ou la génératrice tombe : retour à la gâchette seule. Le coupe-circuit à cordon coupe les deux variateurs. Les huit vitesses du moyeu servent aussi sur l'eau : elles règlent la cadence. Ni roue libre ni crabot au départ : les roues relevées tournent dans le vide. **Risque principal : la sensation sous les pieds.** Sans inertie, la génératrice freine aussi aux points morts ; le freinage doit croître avec la vitesse (comme un home-trainer), pas être constant. À valider d'abord sur un établi (pédalier, machine, variateur), avant toute autre dépense. L'énergie pédalée est consommée aussitôt par le moteur immergé : environ 8 à 10 % de courant en moins, pas une recharge.

## Foils du commerce pour le prototype (décision du 30 novembre 2026)

Objectif de Guillaume : voler à plus basse vitesse, avec du matériel du commerce pour le prototype. Il a retenu trois foils de wingfoil en aluminium Tribord WNG500 (Decathlon) : deux ailes de 1 200 cm² sur les côtés, une aile de 1 900 cm² à l'arrière. **La CAO garde encore les foils en L** : seule la maquette montre cette configuration, par le bouton « Ailes du commerce ». Les sections « Sabot de verrouillage », « Ferrure porteuse » et « Relevage des foils » décrivent toujours les L.

- **Cotes relevées sur les fiches Decathlon** (30 novembre 2026) : mât de 80 cm, 1,8 kg, vis M8 ; fuselage de 62 cm ; aile 1200 : 870 mm d'envergure, corde de 171 mm, 1,1 kg ; aile 1900 : 1 070 mm, corde de 209 mm, 1,5 kg ; stabilisateur de 300 cm² : 468 mm, 290 g ; foil complet : 4,9 kg en version 1500. Prix : foil complet 575 à 625 €, mât seul 100 €, aile seule 200 à 250 €, soit environ 1 800 € pour trois foils neufs.
- **Avant** : mât, fuselage scié derrière le mât, aile 1200, sans stabilisateur ; environ 4 kg par foil. Déployées, les ailes laissent 13 cm entre leurs bouts sous la coque ; envergure totale de 1,87 m.
- **Pivot sous le sabot** : pour rester sous 1 m sur route, le mât avant pivote de 90° avant d'être relevé, et l'aile se range dans l'axe de la coque. La charnière porte un tronçon fixe de 17 cm, qui garde le tenon, le sabot et le secteur de relevage ; dessous, un plateau tournant (axe central, doigt d'indexage à deux positions) reçoit la platine du mât. Avec le mât de 80 cm, l'aile est à 0,98 m sous la charnière, 13 cm plus bas que les L, et à 1,47 m du sol une fois rangée. **Pièce à concevoir**, avec sa commande depuis le siège.
- **Arrière** : foil complet avec son stabilisateur ; le moteur est serré sur le mât, environ 15 cm au-dessus du fuselage, pour que la tuyère ne le touche pas. **Relevée, l'aile fait 1,07 m de large**, 7 cm de plus que la largeur sur route : accepté par Guillaume. Une aile de 1 500 cm² (970 mm) passerait, mais ne laisse qu'environ 2 cm de marge de stabilité.
- **Vol, à l'estime** (170 kg, aile supposée 22 cm devant le mât, donc 65 % du poids devant) : décollage vers 13 km/h avec un coefficient de portance de 0,7, contre 23 km/h avec les L. Finesse de 11 à 12 : 0,9 à 1,3 kW entre 15 et 18 km/h (rendement de 0,6), soit 1 h 30 à 2 h avec 2 kWh. Pointe du décollage non chiffrée.
- **Stabilité en tangage** : c'est la grande aile arrière qui la donne. Foyer environ 8 cm derrière le centre de gravité, avec des pentes de portance et une déflexion estimées. Avec 2 × 1 500 cm² devant et une petite aile derrière (première version de l'option), le foyer passait devant le centre de gravité.
- **Structure** : la portance passe presque dans l'axe du mât, soit environ 30 N·m autour de la charnière au lieu de 162, et elle s'applique à 0,50 m de l'axe au lieu de 0,68 m. La ferrure avant descendrait vers 110 MPa à trois fois la charge au lieu de 180 : à recalculer dans le script. En contrepartie, l'aile en avant du mât donne environ 120 N·m de moment à piquer sur le pivot et la charnière.
- **Masse** : 5 à 6 kg de plus que les foils supposés jusqu'ici. Devis de masses et `mass_ref` non repris.
- **Non trouvé sur les fiches, à mesurer** : la distance entre l'aile et le mât sur le fuselage (toute la marge de stabilité en dépend), l'entraxe de la platine (163 × 90 mm chez Gong), la corde et l'épaisseur du mât.
- **Moteur sur le mât arrière (décision de Guillaume, 30 novembre 2026)** : Flipsky 65161 serré sur le mât par une bride en deux coquilles, comme sur les efoils faits maison ; câbles dans le mât, qui est un profilé creux ; variateur de type VESC au sec dans la coque. Les mâts vendus déjà motorisés sont écartés : les propulsions d'efoil de marque ont une électronique et une batterie propriétaires et imposent leurs ailes, les assistances de type Foil Drive ne sont pas faites pour 1 kW en continu, et aucun des deux ne se pilote par le variateur en 48 V (plus de poussée qui suit le pédalage, plus de batterie unique). Jugement fait de mémoire, sans recherche de fiches.
- **Bride à trouver** : il en existe pour le Flipsky 65161 sur les mâts Gong V2, Axis 19 mm et Slingshot ; aucune trouvée pour le mât Tribord. Mesurer la section du mât Tribord : si elle est proche d'un de ces mâts, bride existante avec une cale ; sinon bride imprimée ou usinée sur mesure. Changer de mât à l'arrière obligerait à changer aussi de fuselage et d'aile, les emboîtements n'étant pas compatibles entre marques.
- **Non traité pour le moteur** : étanchéité de la sortie des câbles en haut du mât, boucle de câble qui suit le braquage et le relevage à 180°.
- **Ordre des essais proposé** : faire voler d'abord sans pivot, en démontant les deux ailes avant pour la route, pour valider la stabilité et la puissance avant de dessiner le pivot.
- **Autres ailes regardées** : Levitaz Shaka M (1 500 cm², 73 cm), Slingshot One-Lock 1250 (817 mm, 1,36 kg), Duotone Spirit Surf 1250 (743 mm), Gong X-Over V3 1100 (840 mm), Sroka Classique 2000 (1,09 m). Mât Gong alu V3 de 70 cm à 69 €, si la profondeur de 0,98 m gêne.
- **Écarté** : des foils en V perçant la surface à l'avant (45°, corde de 200 mm) se règlent seuls et décollent vers 13 à 15 km/h, mais ne sont pas du commerce, élargissent à 2,3 m et mettent environ 1 kN·m sur la charnière.

## Prototype simplifié (demande de Guillaume, 30 novembre 2026)

Une première version à construire, sans les mécanismes qui faciliteront plus tard le passage de la route à l'eau. Idée de Guillaume : ne pas faire pivoter les foils, les visser par leur platine. Elle s'affiche dans la maquette par le bouton « Prototype simplifié » (qui active aussi les ailes du commerce). **Rien n'est dessiné dans la CAO**, et rien n'est calculé.

- **Foils avant** : la platine de chaque mât Tribord se visse par ses quatre vis M8 sur une console fixe en aluminium, à la place de la charnière, sur le couple porteur avant. L'aile reste en travers. Mât de 80 cm sans tronçon intermédiaire : l'aile est à 0,82 m sous la console.
- **Retiré, reporté à plus tard** : charnières, pivot des mâts (point dur 19), sabots et leurs tirants, secteurs, bouts, sandows et palan de relevage, goupilles à ressort des foils et leurs tirettes, housses. Pas de capote non plus, puisque les foils repliés ne font plus arceau.
- **Gardé** : les roues relevables (bras arrière à 90°, console avant) avec leurs goupilles, pour flotter et décoller sans traîner dans l'eau ; la tête de safran orientable pour la direction, relevable à la main sans palan (choix de Claude, à confirmer : avec le moteur, le foil arrière pèse environ 8 kg) ; la transmission, la machine d'arbre, la batterie.
- **Sur route** : foils avant démontés, à transporter à part ; largeur de 1,00 m. Le foil arrière relevé garde son aile de 1,07 m, sauf à la dévisser.
- **Mise à l'eau** : les ailes descendent à environ 0,65 m sous la flottaison, il faut donc monter les foils avant à flot, depuis un ponton ou avec de l'eau à la taille. Prévoir une console ouverte vers l'extérieur, où la platine se glisse et repose avant le serrage. C'est le prix de la simplification.
- **Structure, à calculer** : la portance passe dans l'axe du mât, à 13 cm du flanc, soit de l'ordre de 90 N·m sur la console à une fois la charge. Sans sabot, les efforts latéraux du mât (0,8 m de bras de levier) passent par la console : une jambe de force vers le flanc est dessinée dans la maquette. La ferrure porteuse avant reste nécessaire pour passer le moment d'un flanc à l'autre.
- **Ce que ce prototype permet de valider** : la flottaison, le décollage, la stabilité, la puissance, la régulation de hauteur, le pédalier électrique. Pas le passage de la route à l'eau.

## Propriété intellectuelle

- Le dépôt GitHub et le site sont **publics** depuis novembre 2026. En droit européen des brevets, ce qui a été rendu public ne peut plus être breveté (pas de délai de grâce) : ne rien publier de nouveau qui pourrait l'être avant d'avoir vu un conseil en propriété industrielle.
- Pistes à voir avec un conseil ou l'INPI : enveloppe e-Soleau pour dater les créations, dépôt de la marque Phoebe (disponibilité à vérifier), dessins et modèles pour l'apparence (délai de grâce de 12 mois après divulgation), brevet pour ce qui n'est pas encore divulgué.
- Décision de Guillaume (17 novembre 2026) : le dépôt reste **public** à ce stade du projet, et le site garde ses liens « En discuter » vers les tickets GitHub. La licence « tous droits réservés » reste en place. À reposer si un brevet devient concret.

## Points durs connus

1. **Couple porteur des foils avant** : le contreplaqué seul ne passait pas le moment des foils au-dessus de la poutre. Une ferrure porteuse en aluminium le reprend (180 MPa à trois fois la charge, marge de 1,3 : à épaissir à 8 mm, voir « Ferrure porteuse »). À valider par essai statique, flambement compris. La goupille du sabot se libère depuis le siège par une tirette (voir « Goupilles commandées depuis le siège »).
2. **Couple porteur arrière et verrou des bras** : le contreplaqué seul ne passait pas le poids d'une roue à l'autre ; une ferrure en aluminium le reprend. La goupille de bras reçoit 3,9 kN à trois fois la charge, renvoyés au plat-bord par une éclisse. L'arbre demande un acier à haute limite élastique. Voir « Ferrure porteuse arrière ».
3. **Régulation d'altitude des foils** : non conçue (palpeurs, foils en V ou volets). Avec les ailes du commerce, immergées et sans volet, ni la hauteur ni le roulis ne se règlent seuls : pour les premiers essais, incidence du foil arrière réglable au levier et vol bas ; ensuite un palpeur par aile avant si besoin.
4. **Largeur de 1,00 m**, imposée par les moyeux arrière standard. La réduire demande des roues en porte-à-faux.
5. **Roue arrière relevée** : réglé le 18 novembre 2026 en portant le relevage à 90° (62 mm au-dessus de la flottaison coque à plat, environ 5 cm avec l'assiette réelle, 42 mm avec un enfant). Reste à vérifier : la boucle des gaines de frein arrière, plus longue, et la gêne pour monter à bord, la roue relevée étant plus près du siège.
6. **Moyeu gauche** : roue libre inversée nécessaire.
7. **Mât arrière** : le verrouillage par goupille suppose de percer le carbone ; un collier serait préférable.
8. **Machine d'arbre** : elle se dimensionne au couple, pas à la puissance. À 80 tr/min de pédalage elle tourne de 241 à 740 tr/min et doit fournir 1,9 à 5,9 N·m pour 150 W pédalés ; sur route, 868 tr/min à 25 km/h. Il faut un moteur lent (de l'ordre de 80 tr/min par volt, type moteur de skate de 63 mm ; à choisir sur fiche). Sur route elle agit après le moyeu, sans profiter des vitesses : peu de couple à basse vitesse pour sortir d'une cale. Batterie placée à l'avant du cockpit.
9. **Étanchéité** des sorties d'arbre et du passage des joues à l'étrave.
10. **Réglementation** : vitesse limitée sur l'Erdre, statut de vélo à assistance sur route, marquage CE des bateaux à vérifier.
11. **Pédalier haut** : 30 cm au-dessus de l'assise pour que les talons passent au-dessus des varangues (pédale au plus bas à z = 400). À valider sur un gabarit grandeur ; des manivelles plus courtes le feraient descendre.
12. **Lumières dans la semelle haute de la poutre** : deux de 20 mm de large pour la chaîne (environ 180 et 120 mm de long) et une pour la potence. Elles affaiblissent la poutre là où elle travaille en compression : à renforcer ou à calculer.
13. **Ancrage de la potence de pédalier** : l'effort de chaîne (jusqu'à 1,8 kN) tire à 35 cm au-dessus de la poutre. Collage dans le caisson à valider par essai.
14. **Place du moyeu à vitesses** : 17 mm sous le dossier et 23 mm au-dessus de la poutre, avec des cotes de moyeu notées de mémoire. À valider sur un gabarit avec le moyeu réel ; pas de tendeur sur la chaîne primaire.
15. **Direction reliée en permanence** : sur route le mât arrière relevé pivote avec la roue avant. À découpler si cela gêne (capote, housses).
16. **Ligne de chaîne** : le caisson impose y = −35, un pédalier courant donne environ 45 mm. Le boîtier est décalé de 10 mm vers bâbord, donc les pédales aussi.
17. **Eau dans le caisson** : les lumières l'ouvrent sur le cockpit. Prévoir un nable de vidange, et vérifier que le caisson ne relie pas les deux compartiments étanches.
18. **Mode sieste et couronne** : la couronne de la machine d'arbre limite l'inclinaison du dossier. La maquette prend 28° avec le siège avancé de 180 mm (toute la course des rails) : 16 mm au-dessus de la couronne d'après les cotes de la CAO. À 24°, il la touchait. Non modélisé dans la CAO.
19. **Pivot des mâts avant** (foils du commerce) : il doit tourner de 90° puis se bloquer sans jeu en vol, sous l'eau, et se commander depuis le siège. Non conçu. L'aile arrière relevée dépasse de 7 cm la largeur de 1 m.

## Ce qui reste à faire

- **Prototype simplifié** : dessiner dans la CAO la console fixe des foils avant et sa jambe de force, les calculer, et en tirer un devis de masses sans les pièces de relevage.
- **Foils du commerce** : mesurer les cotes manquantes sur un foil réel, puis reprendre la CAO (mâts, ailes, pivot sous le sabot, tête de safran), le devis de masses, la ferrure avant et le relevage.
- **Batterie de 2 kWh** : dessiner ses caissons étanches, leurs sangles et le câble de puissance ; choisir le pack réel et vérifier son encombrement.
- **Ferrure porteuse avant** : passer à 8 mm (marge de 1,3 seulement à trois fois la charge avec 80 % du poids sur les foils avant).
- **Moteur immergé** (Flipsky 65161 sur le mât arrière) : mesurer la section du mât Tribord et trouver ou faire faire la bride, dessiner le passage des câbles ; choisir le variateur et la limite de courant, chiffrer la pointe du décollage.
- Crans et verrou du siège sur ses rails (la course est chiffrée, le mécanisme n'est pas dessiné). Voir si les leviers doivent suivre le siège.
- Moyeu à vitesses : vérifier ses cotes sur la fiche, trouver le pignon de sortie (Center Lock ou adaptateur six trous), dessiner un tendeur de chaîne primaire. Puis les carters de chaîne et les chaînes des bras arrière.
- Mode sieste : dessiner la béquille à crans du dossier dans la CAO, avec sa butée à 28° (voir point dur 18).
- Pédalier électrique : essai sur établi de la sensation de pédalage, puis choix de la machine d'arbre, des deux variateurs et de la loi de commande. Placer variateurs et batterie, à l'abri des projections.
- Dernier tronçon des gaines de frein arrière : la boucle qui suit le relevage du bras, jusqu'au levier du tambour.
- Capteur de pédalage au pédalier pour l'assistance sur route (cadence, ou boîtier à capteur de couple du commerce). Tension de la chaîne de la machine d'arbre (trous oblongs dans sa platine, non dessinés).
- Version siège enfant dans le modèle CAO : les roues sont déjà reculées, chiffrer la charge de la roue avant avec l'enfant.
- Sabots de foil : choisir le piston de goupille, étanchéité des tirants et de la gaine, tenon sur le mât.
- Relevage des foils : peser ou estimer les foils réels, dimensionner sandows et palan, dessiner le départ de la descente et un rappel pour le foil arrière.
- Capote solaire, housses, éclairage : présents dans la maquette, absents de la CAO.
- Propriété intellectuelle : consulter un conseil (voir « Propriété intellectuelle »).
- Essai statique, puis calcul de structure, avant toute construction.

## Travailler dans ce dépôt

- `cad/phoebe_cad.py` : modèle paramétrique. Tous les réglages sont dans la classe `Params`. Lancer `python3 cad/phoebe_cad.py cad/out` régénère le STEP, le DXF, l'aperçu et le bilan.
- Unités en millimètres. Repère : X vers l'avant, Y vers bâbord, Z vers le haut, Z = 0 au sol en mode route, X = 0 au milieu de la coque.
- Les pièces plates sont construites en 2D avec shapely, puis extrudées. Leurs contours alimentent aussi le DXF.
- Dans l'assemblage, bâbord est en configuration eau (foil déployé, roue relevée) et tribord en configuration route.
- `cad/devis_masses.py` : devis de masses, centre de gravité, charge sur les roues (deux à trois minutes). Ses tables `COMMERCE` et `NON_MODELISE` sont des estimations à corriger au fil des pesées.
- Après toute modification : lancer `python3 cad/verifier.py`. Il régénère les sorties, relit le STEP, vérifie que tous les solides sont valides et liste les collisions entre pièces. Compter une dizaine de minutes ; `--seulement motif1,motif2` limite le contrôle aux pièces nommées. Les collisions listées entre un axe ou une goupille et la pièce qu'il traverse sont attendues : les perçages ne sont pas tous modélisés.
- Sur le poste Windows de Guillaume, Python n'est pas dans le PATH : l'environnement est dans `.venv` (créé avec `uv venv --python 3.12`), à lancer par `.venv/Scripts/python.exe`. Préfixer par `PYTHONIOENCODING=utf-8` pour l'affichage des accents.
- Les tubes souples (gaines, fourreau de chaîne) sont des balayages le long d'une liste de points de passage. Ils montrent un cheminement, pas une longueur de câble.
- Les cotes des pièces du commerce (paliers UCP205, platine de mât 165 × 90, moyeu de 110 mm) sont notées de mémoire : les vérifier sur les fiches des fournisseurs avant de découper.
- `maquette/index.html` : maquette 3D de communication (three.js, un seul fichier). Elle sert à montrer le concept, pas à coter. Réalignée sur la CAO le 16 novembre 2026 (largeur, foils, fourche, pédalier, chaîne, leviers, câbles, pilote de 1,85 m), puis le 17 pour le moyeu à vitesses, la machine d'arbre, les sabots et les foils à coude arrondi, et le 30 pour les foils du commerce (bouton « Ailes du commerce », les L restant affichés par défaut tant que la CAO n'est pas reprise ; crochets de test `__setT`, `__setS`, `__cam`), avec un bouton « Prototype simplifié » qui masque charnières, sabots, relevage et capote : ses cotes sont recopiées à la main, à reprendre après chaque évolution du modèle. Pour la contrôler sans navigateur piloté : capture avec Chrome en mode headless, l'ancre `#capture` masque l'interface.
- Langue du projet : français. Messages de commit en français.

## Identité graphique et site

- Site public (GitHub Pages, branche `main`, racine du dépôt) : https://guillaumegodet.github.io/phoebe/. Page d'accueil `index.html`, styles communs `assets/phoebe.css`, charte `identite/index.html`. Pas de build : fichiers statiques, `.nojekyll`.
- Logo : un croissant orange (la coque, et la lune de Phoebé) porté par un foil au-dessus d'une vague. Fichiers SVG dans `identite/`, mot « phoebe » vectorisé en Bricolage Grotesque gras.
- Couleurs : encre `#16252b`, Erdre `#0f6f86`, housse (orange) `#d9622b`, toile `#f6f3ea`, ciel `#dfe9ec`, écume `#7cc4d6`, okoumé `#cfa873`. Polices : Bricolage Grotesque (titres), Barlow (texte).
- Ton : phrase signature « Je vais en Phoebe. », Phoebe au féminin, toujours rappeler que c'est une étude de concept, distinguer chiffres calculés et estimés. Projet personnel, tous droits réservés : pas de fichiers à télécharger. La section « Participer » (ancre `#participer`, bouton dans l'en-tête) est revenue à la demande de Guillaume : chaque carte a un lien « En discuter » qui ouvre un ticket GitHub au sujet prérempli, suivie du bloc d'appel aux contributions et du bouton « Proposer une idée ». On invite à discuter, sans écrire « projet ouvert ».
- Le site reprend les chiffres de référence et les points durs de ce fichier : les mettre à jour ensemble. `assets/cao-apercu.png` et `assets/cao-gabarits.png` sont des recadrages de `cad/out/phoebe-apercu.png` : cadres (130, 150, 1700, 575) et (630, 748, 1090, 1503), refaits le 18 novembre 2026.
