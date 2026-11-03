**Français** · [[Accueil|Home]] · [[Installation]] · [[Fonctionnement et corrections]] · [[Outils et mise à jour]] · [[Participer]] · [[Historique des versions]] · [English → [[Home-EN]]]

## Passer à une nouvelle version du jeu

```text
PASSER À UNE NOUVELLE VERSION DU JEU (ex. 0.35)
===============================================
1. Récupérer le code source de la nouvelle version (git checkout de l'étiquette 0.35).
2. python3 outils/extraire_source.py  .../crawl-ref/source  extraction_0.35.json
3. python3 outils/comparer_versions.py  extraction_0.34.json  extraction_0.35.json  a_traduire.txt
4. Traduire ce qui est dans a_traduire.txt :
   - une description (NOUVEAU / MODIFIÉ) -> ajouter "texte anglais sans retour à la ligne": "traduction", dans
     un fichier de donnees/ (par exemple donnees/interface/complements.js). Un texte MODIFIÉ garde son ancienne
     traduction tant qu'on n'a pas mis à jour la clé : repérer la ligne et corriger.
   - un message à trous (NOUVEAU MESSAGE) -> ajouter une ligne dans donnees/messages/variables_*.js (voir le mode d'emploi
     en tête de moteur/phrases_a_trous.js).
5. node outils/couverture.js extraction_0.35.json  : vérifier que le pourcentage remonte.
6. Mettre à jour "version" dans manifest.json et noter les changements dans VERSIONS.md.
Astuce : le dossier dat/descript/fr du dépôt contient la traduction communautaire officielle ; elle est souvent en retard
d'une version, mais utile comme point de départ (moteur d'import : voir l'historique, "officiel.js").

```

## Faire une autre langue

```text
FAIRE UNE AUTRE LANGUE (espagnol, allemand...)
==============================================
Ce qui se réutilise tel quel : le moteur de remplacement (moteur/content.js, assemblage.js, diagnostic.js), l'observateur de la page,
le principe "texte anglais -> traduction", les outils de ce dossier.
Ce qu'il faut refaire pour la langue :
  (a) les dictionnaires "texte anglais": "traduction" (donnees/**/*.js) : c'est la grande majorité des textes (descriptions, objets, sorts,
      mutations, statuts, manuel...). Copier le dossier, garder la clé anglaise, remplacer la valeur.
      outils/couverture.js dit ce qui reste à faire pour atteindre 100 %.
  (b) la grammaire des messages : donnees/messages/{vocabulaire,regles,combat,variables*}.js contiennent la grammaire FRANÇAISE (genre,
      articles élidés « l’ », « du/au », accord des participes, « vous »). Pour une autre langue, il faut réécrire ces fichiers : les
      gabarits "{A} hits {A}" sont les mêmes, mais les parties françaises à droite changent.
  (c) OPTIONS.js : noms de sorts en anglais ou traduits (valable pour toute langue).
Ordre conseillé : (a) d'abord (rapide, gros gain visible), puis (b) message par message en commençant par ceux que le joueur voit le plus
(combat, objets, dieux).

```

## La commande d'audit (repérer ce qui reste en anglais)

```text
Copier la liste des textes encore en anglais (un par ligne)
==========================================================
1. Dans le jeu, appuyez sur F12 > onglet « Console ».
2. Collez cette commande, puis Entrée :

copy(JSON.parse(document.documentElement.dataset.dcssTextesNonTraduits || "[]").join("\n"))

3. Collez le résultat (Ctrl+V) dans un fichier .txt : c'est la liste à envoyer pour la prochaine série de corrections.

```

## Le moteur de gabarits (phrases de la base de données)

```text
Phrases « à gabarit » de la base de données du jeu (dat/database/*.txt).

Format d'un fichier : une ligne anglaise, la ligne française juste en dessous, puis une ligne vide.
  - @nom@ : morceau choisi par le jeu (couleur, partie du corps, décor, objet...). Traduit par moteur/gabarits.js (table FONCTION).
  - [a|b] : variantes. La ligne française doit avoir le même nombre de variantes dans le même ordre.
  - @~nom@ : le morceau avec « votre » / « vos » devant (parties du corps).
  - @M_S@ @M_o@ @M_d@ @M_a@ @M_e@ : le monstre de la ligne anglaise (@The_monster@...) : « Le chacal », « le chacal », « du chacal », « au chacal », « e » si féminin.
  - Une ligne anglaise sans « . » ou « ! » final reconnaît aussi la version avec (le jeu l'ajoute).
Ajouter une phrase = ajouter deux lignes. Ajouter un nouveau morceau variable (nouvelle couleur...) = l'ajouter dans moteur/gabarits.js.

Fichiers :
  dieux_xom.js    : Xom (événements aléatoires, rires, cadeaux...) et phrases des dieux (godspeak.txt).
  magie_rates.js  : ratés de magie (miscast.txt).
  cris.js         : cris et bruits des monstres (shout.txt).

```

## Les phrases à trous

```text
PHRASES À TROUS : quel fichier pour quelle phrase ?
===================================================
Une ligne = une phrase :   "phrase anglaise avec {A} {X}": "phrase française avec {S1} {x2}",
Le mode d'emploi des trous ({A} {I} {Y} {X} {K} {Z} {R} {G} {p} {s} {is} {v:verbe}) est en tête de moteur/phrases_a_trous.js.
L'ordre de chargement (dans manifest.json) compte : en cas de phrase en double, la dernière gagne.

 monstres_pieges_mort.js         Monstres (états, aptitudes), pièges, mort, quelques messages de dieux.
 objets_equipement_potions.js    Objets, équipement, potions, Xom, déplacements, objets volés.
 sorts_melee_effets.js           Sorts de monstres (« lance un sort »), armes uniques, mêlée, effets différés.
 monstre_verbe.js                « Le monstre + verbe » (devient paralysé, etc.) et « Le X du monstre ... ».
 dieux_verbe.js                  « <Dieu> + verbe » (Zin accepte votre mise à mort...).
 actions_competences_pouvoirs.js Actions en plusieurs tours (mettre/retirer), compétences, pouvoirs de dieux.
 combat_divers.js                Écrasement, tête coupée, attaques de Wu Jian, esquives, gemmes, moutons de rêve...
 sorts_monstres_arene.js         Souffles, invocations, vortex, racines... de monstres (relevés en arène).
 projectiles.js                  TABLE des noms de projectiles (trou {Z}) : ajouter un projectile = toutes les phrases le gèrent.
 projectiles_et_capacites.js     Phrases avec projectile ({Z}) + capacités de monstres vues en arène.
 dieux_pouvoirs_dons.js          Accueil / désertion des dieux, pouvoirs gagnés ou perdus, dons, règles parchemins de sorts.
 audit_0_35.js                   Relevés de l'audit en jeu (version 0.35) : armes dansantes, états, boutiques, Nécropole, examen des monstres.
  audit_0_12_1.js                 Audit de la 0.12.1 et suivants : mains de zombie, aides de touches, menu des compétences, acquisition, résumés.
 tutoriel.js                     Les 64 textes du tutoriel ({K} = nom de touche).

Où ajouter une phrase nouvelle ? Dans le fichier du SUJET. En cas de doute : audit_0_35.js (relevés récents).

```
