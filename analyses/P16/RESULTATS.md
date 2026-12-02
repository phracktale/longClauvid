# Piste P16 : résultats des tests 1 à 3

Analyse du 2026-11-22 pour le test 1, complétée le 2026-12-02 pour les tests 2 et 3, après le dépôt du [plan](PLAN.md).
Le seuil et la règle sont ceux du plan ; rien n'a été ajusté.

**Le test 1 échoue. Les tests 2 et 3 ont maintenant un chiffre de DecodeME, mais ils restent « non lus » :
le plan ne les lit que sur une analyse où le HLA est imputé pour les cas et les témoins ensemble, ce qui n'est pas
le cas ici. Les chiffres sont rapportés comme des constats « à confirmer ». Le test 4 attend toujours une réponse.**

> Ce résultat ne produit aucun avis médical. Un variant associé à une maladie ne trie pas des patients.

## 1. Le test 1 (échoue)

| | |
| --- | --- |
| Variant | rs9273363 : chromosome 6, position 32 658 495 du génome GRCh38, allèles C et A |
| Fichier | `gwas_1.regenie.gz`, l'analyse principale de DecodeME ; le variant est dans la liste contrôlée par les auteurs |
| Effet publié pour le COVID long, à retrouver | Rapport de cotes de 1,06 (de 1,04 à 1,08) pour l'allèle C |
| Effet lu pour l'EM/SFC | Rapport de cotes de 0,996 (de 0,970 à 1,023) pour l'allèle C ; p = 0,79 |
| Effectifs | 15 579 cas et 259 909 témoins ; fréquence de l'allèle A : 30 % |
| Puissance pour l'effet publié, au seuil p < 0,0125 | 98 % |
| Lecture | **Le test échoue** |

Le fichier donne l'effet de l'allèle A ; il est ramené ici à l'allèle C, comme le plan le prévoit.
L'intervalle de DecodeME exclut l'effet publié : sa borne haute, 1,023, est sous la borne basse de 23andMe, 1,04.

## 2. Les tests 2 et 3 : un chiffre, mais « non lus »

Chris Ponting, auteur correspondant de DecodeME, a répondu le 2026-11-23 et renvoyé au tableau supplémentaire S7
(analyse GWAS‑1) de la prépublication. Le porteur du projet a téléchargé les annexes, que medRxiv refuse aux programmes,
et les a déposées : le tableau S7 donne les associations d'allèles HLA. Les chiffres lus, pour une copie de l'allèle :

| Test | Allèle | Sens attendu | Effet lu dans DecodeME | p | Fréquence (témoins) | Effectifs |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | DRB1*11:04 | rapport de cotes > 1 | **1,038** (bêta 0,0372 ; erreur type 0,0532) | 0,484 | 1,25 % | 13 939 cas, 243 108 témoins |
| 3 | DQA1*03:01 | rapport de cotes < 1 | **0,953** (bêta −0,0478 ; erreur type 0,0153) | 0,0017 | 20,1 % | 14 751 cas, 256 725 témoins |

Les deux effets vont dans le sens attendu. Celui du test 3 est même significatif au seuil du plan (0,0017 < 0,0125).

**Pourquoi les deux restent « non lus ».** Le plan ne lit les tests 2 et 3 que sur une analyse où le typage HLA est
imputé pour les cas et les témoins ensemble. Les méthodes de la prépublication (section « HLA imputation ») décrivent
autre chose : les cas de DecodeME sont imputés par leur propre chaîne (logiciel Axiom, algorithme HLA\*IMP:02, pour coller
à la méthode de la UK Biobank), puis **fusionnés avec les imputations HLA déjà fournies par la UK Biobank** pour les témoins.
Les deux groupes passent donc par des chaînes séparées, non par une imputation commune. Les auteurs le savent et ont fait
des analyses de sensibilité (tableau S11) qui ne changent guère leurs associations principales, mais cela ne rend pas
l'imputation commune. Le plan prévoit ce cas : « un chiffre tiré de l'analyse actuelle est rapporté comme un constat
à confirmer ; le test reste non lu. »

**Ce que cela veut dire concrètement.** Si cette analyse comptait comme commune, le test 3 passerait et le test 2
non (sa puissance recalculée est trop basse). C'est donc notre propre règle, écrite avant de voir les chiffres, qui
retient le test 3 : un allèle de l'haplotype 8.1 (DQA1\*03:01) est bien un peu moins fréquent chez les malades,
dans le sens prédit, mais nous ne le comptons pas tant que l'imputation n'est pas commune.

Puissance recalculée, pour l'effet publié et aux fréquences et effectifs lus (programme `puissance.py`, effet de
l'étude d'origine, jamais l'effet observé) : test 2, 69 % ; test 3, 83 %.

## 3. Le test 4

| Test | État |
| --- | --- |
| 4, DQA1*05:01 dans 23andMe | Non lu : lettre envoyée le 2026-11-22, pas encore de réponse. Les statistiques de 23andMe ne sont ouvertes qu'à des chercheurs agréés |

Repère, non prévu au plan : le tableau S7 donne pour DQA1\*05:01 **dans DecodeME** un rapport de cotes de 0,910
(p = 1,4 × 10⁻¹⁰), l'allèle que la prépublication désigne comme le plus associé. Le test 4 porte sur 23andMe, pas sur
DecodeME : ce chiffre ne le remplace pas.

## 4. Lecture pour la piste

Un seul test est lu : le test 1, qui échoue. Les tests 2, 3 et 4 restent non lus. La lecture du plan est inchangée :
**aucun allèle commun détecté parmi ceux qui ont été lus, pour des effets de la taille publiée.**

Conséquence pour le registre : le niveau reste C. Le statut ne change pas. La nuance est consignée :
le test 3 aurait passé sur une imputation commune.

## 5. Écarts au plan

Aucun. La règle du plan sur l'imputation commune est appliquée telle quelle, alors même qu'elle retient un test
qui serait passé. C'est l'intérêt d'avoir écrit la règle avant les chiffres.

## 6. Limites

- Ce variant du test 1 n'est pas un allèle HLA : il est situé entre HLA-DQA1 et HLA-DQB1. Les tests 2 à 4 portent sur des allèles.
- Les cas sont déclarés par les participants dans les deux études, et les témoins ne sont pas de même nature.
- L'étude de 23andMe réunit trois ascendances, DecodeME une seule.
- Un échec dit qu'un effet de la taille publiée est exclu pour ce variant. Il ne dit rien d'un autre variant de la région.
- Les chiffres des tests 2 et 3 viennent du tableau S7 de la prépublication, fourni par le porteur du projet ;
  ils ne sont pas recopiés dans le dépôt, seuls les quelques nombres utiles figurent ici.
