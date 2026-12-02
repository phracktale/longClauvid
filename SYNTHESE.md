# Synthèse : où en est longClauvid, et ce qu'on peut en conclure

Écrit le 2026-12-02. Ce document résume, en langage simple, ce que le projet a fait et ce qu'on peut en dire aujourd'hui.
Il renvoie aux fichiers du dépôt pour le détail. **Rien ici n'est un avis médical.** « Vérifiée » ne veut pas dire
« vraie » : cela veut dire qu'une question a été posée proprement, ses sources rouvertes, ses erreurs relevées.

## En bref

- Le projet est un **registre ouvert d'hypothèses** sur le COVID long et l'EM/SFC, pas une recherche de laboratoire.
  Il ne produit ni patient, ni dosage, ni traitement : il met en ordre ce que d'autres ont publié, et propose des tests.
- **Aucune piste n'est prouvée. Aucun biomarqueur validé. Aucun traitement démontré.** C'est l'état attendu d'un travail
  de ce genre, et c'est dit sans détour.
- Le résultat le plus net est **négatif** : deux essais contrôlés qui visaient le virus résiduel n'ont pas soulagé
  les malades. Cela ne tue pas l'idée, mais tempère l'espoir mis dans ces approches.
- Plusieurs pistes sont intéressantes mais **fragiles** : une seule équipe, pas de réplication. Là où nous avons pu
  tester sur des données publiques, notre propre règle, écrite d'avance, nous a souvent retenus.
- La valeur du projet tient à sa **méthode** — traçable, inscrite d'avance, contradictoire, honnête sur ses limites —
  plus qu'à une découverte.

## La méthode, en quelques mots

Chaque affirmation renvoie à sa source. Une piste n'est « vérifiée » que si sa source a été lue en entier ; « à vérifier »
si seul le résumé a été lu ; « écartée » si une source va contre elle. Quatre niveaux de preuve, de A à D. Un plan d'analyse,
avec sa règle de décision, est **écrit avant de voir les chiffres** : c'est ce qui empêche de déplacer les buts après coup.
Chaque décision est relue par un contradicteur, chargé d'attaquer. Relecteur, contradicteur et décideur restent, pour
l'instant, des programmes du même type : c'est une limite, pas une garantie.

## L'état en chiffres

7 hypothèses, 17 pistes du cadrage, 5 endotypes, 11 transpositions, 21 confrontations. Une banque de **26 pistes** relues :
22 vérifiées (dont 3 promues au registre), 3 écartées, 1 à vérifier. Cinq plans d'analyse déposés. Dix-huit lettres
envoyées à des auteurs ; six réponses sur le fond. (`README.md`, `analyses/banque/RELECTURE.md`.)

## Les sept hypothèses

Elles sont des cadres, pas des conclusions (`registre/hypotheses/`).

1. **H1** — les IgG pathogènes viennent de plasmocytes à longue durée de vie.
2. **H2** — une boucle interféron relie déficit énergétique, sérotonine basse et réponse aux anti-JAK.
3. **H3** — un défaut de protéostasie musculaire précède la panne mitochondriale.
4. **H4** — c'est l'antigène, non la réplication, qui entretient la thrombo-inflammation. *(Voir les essais ci-dessous.)*
5. **H5** — le terrain hormonal module l'immunité innée et expliquerait le biais féminin.
6. **H6** — la maladie est un état stable alternatif ; l'ordre et la durée des traitements comptent.
7. **H7** — la contradiction TRPM3–naltrexone cache une cible non causale ou un sous-groupe dilué.

## Les trois pistes promues, et leurs tests

- **P15, peptides mitochondriaux (humanine, MOTS-c).** Test **indécidable**. L'écart publié n'existe que dans une des deux
  séries de bibliothèques, et tient à cinq bibliothèques de témoins sains ; il n'est pas retrouvé dans trois autres jeux
  de données publics. (`analyses/P15/`.)
- **P16, région HLA commune aux deux maladies.** Le test principal **échoue** : le variant le plus associé au COVID long
  n'est pas associé à l'EM/SFC dans DecodeME. Deux allèles ont depuis un chiffre (tableau S7 de DecodeME), l'un d'eux dans
  le sens prédit et significatif — mais ils restent **« non lus »** : l'imputation HLA n'y est pas commune aux cas et aux
  témoins, et la règle, écrite d'avance, nous retient. Niveau C. (`analyses/P16/`.)
- **P17, nombre de copies d'ADN mitochondrial.** Promue depuis une prépublication (randomisation mendélienne, rapport de
  cotes d'environ 0,83 par écart type). Le test attend des données de l'auteur. **Une étude non publiée de cet auteur
  existe ; elle est sous embargo, et rien n'en est utilisé** tant qu'elle n'est pas publiée. (`analyses/P17/`.)

## La banque de pistes

Vingt-six pistes, chacune une question testable tirée d'une autre maladie ou d'un signal isolé. Parmi les plus solides
après lecture en entier de leur article :

- **B005** — déficit de la voie centrale de la noradrénaline dans le liquide céphalo-rachidien ; refait sur les données
  publiques de l'étude de 2026, l'écart **tient** après ajustement sur l'âge et le sexe, mais sur les mêmes patients d'une
  seule équipe : ce n'est pas une réplication. (`analyses/banque/B005/`.)
- **B019** — avant une mononucléose, l'IL-13 et l'IL-6 plus basses précèdent la forme sévère ; l'IL-5 seulement en tendance.
  Signal fragile, une seule cohorte.

Le détail de chaque piste, avec ses erreurs relevées, est dans `registre/banque.yaml`.

## Les simulations

- **Niveau 1.** Un essai tout-venant de 200 patients ne détecte qu'une fois sur cinq un traitement très efficace chez 20 %
  des malades ; un biomarqueur, même imparfait, porte cette chance à 77 %. Argument pour stratifier avant d'essayer.
- **Niveau 2 (Kashi 2019).** Modèle reproduit aux arrondis près : on entre dans le piège en semaines, on en sort en mois
  ou en années.
- **Niveau 2 bis (Craddock 2015).** Réseau reproduit, ses cinq états stables retrouvés et eux seuls. L'**ordre** des
  traitements décide : baisser les cytokines Th1 puis le récepteur aux glucocorticoïdes guérit dans 25 % des essais,
  l'ordre inverse jamais. L'auteur a confirmé les règles ; son code est perdu ; il mentionne un essai non publié
  (etanercept puis mifépristone, au moins 50 % d'amélioration) — **non porté au dépôt**, faute d'être public.

## Les essais de traitement déjà publiés

Deux essais contrôlés visant le virus résiduel, lus en résumé, **négatifs** sur leur critère principal :

- **RECOVER-VITAL** (nirmatrelvir-ritonavir, 959 patients) : aucun bénéfice, dans aucun des trois profils.
- **AER002** (anticorps monoclonal, 36 patients, phase 2a) : sûr, mais sans bénéfice à 90 jours ; un signal post-hoc à
  ne pas surinterpréter.

Ni l'un ni l'autre ne sépare l'antigène de la réplication, mais tous deux pèsent contre l'idée qu'agir sur le virus
résiduel, par ces moyens et ces durées, soulage les symptômes. (`registre/hypotheses/H4-antigene-thrombo-inflammation.yaml`.)

## Les échanges avec les auteurs

Dix-huit lettres, parties de la boîte du projet après relecture, signées du porteur du projet. Réponses sur le fond,
désignées par leur rôle : l'auteur d'une étude de 2017 sur l'EM/SFC a envoyé son article ; une équipe d'essai a confirmé
une visite après traitement ; l'auteur correspondant de DecodeME a renvoyé au tableau S7 ; l'auteur d'un modèle logique
a précisé ses règles de simulation ; l'investigateur d'un essai récent a répondu par un message automatique, son essai
étant depuis paru ; l'auteur d'une piste promue a répondu sous embargo. Le détail, et les noms publics des articles cités,
sont dans les `DEMANDES.md` de chaque dossier.

## La cartographie

Premier pas seulement : sur 10 466 références de la bibliothèque #ApresJ20, 1 258 portent un terme d'une piste. Les résumés
de quelques pistes ont été lus, 327 relations extraites, précision de 27 sur 30 sur un échantillon relu par un programme.
Le seuil de 90 % n'est pas établi, et le graphe reste à faire. (`analyses/cartographie/`.)

## Conclusions tempérées

- **On ne guérit personne, et on ne le prétend pas.** Le projet trie des questions ; il ne soigne pas.
- Le fait le plus ferme est **négatif** : viser le virus résiduel, par un antiviral ou un anticorps, n'a pas soulagé les
  malades dans deux essais. L'hypothèse de la persistance n'est pas close, mais ces moyens-là ont déçu.
- Les pistes qui intriguent le plus — noradrénaline, HLA, ADN mitochondrial, cytokines d'avant la maladie — viennent
  presque toutes d'**une seule équipe**, sans réplication. C'est le point faible commun.
- Plusieurs fois, notre propre règle, écrite avant les chiffres, nous a fait **conclure moins** que les données ne le
  laissaient espérer (P15 indécidable, un test de P16 retenu). C'est voulu : c'est ce qui sépare un registre honnête
  d'une collection d'espoirs.

## Ce qui manque

- Une **relecture par une personne du métier** : tout le travail critique est fait par des programmes du même type.
- Une **réplication indépendante** des quelques signaux prometteurs, hors de l'équipe d'origine.
- Un **partenaire clinique habilité** pour les dosages sur échantillons conservés et les tests qui demandent un comité d'éthique.
