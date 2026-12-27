# Feuille de route de modernisation — proposition v0.1
Statut : cadrage initial, non validé par exécution. Le README.md historique est introuvable à la racine et la recherche de classes n'a retourné aucun résultat. Inventaire des sources à réaliser avant toute modification fonctionnelle.
## Lots courts
| ID | Livrable | Critère de sortie | Dépendance |
|---|---|---|---|
| I00 | Cadrage, référentiel documentaire | PR revue, limites explicites | aucune |
| I01 | Inventaire des fichiers, dépendances, licence, build historique | commit de référence, procédure reproductible, résultats consignés | I00 |
| I02 | UML AS-IS, tests de caractérisation | classes et relations reliées aux sources, scénarios historiques exécutés | I01 |
| I03 | Règles et exigences validées | variante historique identifiée, cas limites et matrice de traçabilité | I02 |
| I04 | Isoler le moteur sans changer le comportement | tests avant/après identiques | I03 |
| I05 | Corriger déplacements et prises par petits lots | tests positifs et négatifs par règle | I04 |
| I06 | Promotion, rafles, fin de partie | scénarios de référence par variante | I05 |
| I07 | Interface accessible et responsive si pertinente | parcours clavier et recette sur plateformes cibles | I06 |
| I08 | Historique, sauvegarde et reprise | aller-retour et rejet des données invalides | I06 |
| I09 | IA locale optionnelle | coups légaux, budget de calcul, annulation | I06 |
| I10 | Performance et sécurité | mesures reproductibles, audit des dépendances | I07-I09 |
| I11 | Livraison candidate | build, tests, recette, notes et procédure de retour arrière | I10 |
Chaque lot est découpé en PR d'un objectif vérifiable; pas de fusion automatique ni de publication. Les fonctionnalités optionnelles sont validées avant réalisation.
## Traçabilité initiale
R01 légalité des coups → I03-I05; R02 captures et promotion → I06; R03 fin de partie → I06; R04 accessibilité → I07; R05 persistance → I08; R06 IA → I09; R07 reproductibilité → I01/I11. Toutes les exigences sont proposées, non attestées dans l'existant.
