# Gouvernance factuelle et architecture vivante

Exigences utilisateur : ne rien inventer; partir de faits vérifiables; poser les questions non résolues; suivre le plan technique détaillé; maintenir intelligemment les documents fonctionnels et techniques; avancer par petites itérations.

## Contrôles
- Distinguer vérifié (source et commit), proposé, à confirmer, obsolète. Une proposition n'est pas une exigence approuvée.
- Bloquer les décisions métier ambiguës et soumettre les questions au responsable. Ne pas supposer la variante de dames, les plateformes ou les fonctionnalités historiques.
- Toute modification est liée à une exigence, une tâche, des critères et des preuves; documenter les contrôles non exécutés.
- Référentiels candidats à vérifier : ISO/IEC/IEEE 42010, 12207, 29148, 15289, ISO/IEC 25010, ISO/IEC/IEEE 29119, ISO/IEC 27001, OMG UML 2.5.1; WCAG 2.2 si web; OWASP selon surface. Aucune revendication de conformité ou certification sans évaluation.

## Architecture documentaire vivante (proposition)
Étudier la réutilisation du pipeline usal-documentation avant choix d'outil. Inventorier les sources et leur commit, extraire les éléments vérifiables, comparer le modèle, calculer les impacts sur exigences, UML, DAT, tests et manuels. Préserver les sections humaines et décisions validées. Générer un aperçu déterministe et un diff, signaler les incohérences, exiger une revue pour les changements sémantiques. Ne publier qu'après contrôles. Chaque document indique source, version, statut et historique. Les faits extraits ne prouvent pas à eux seuls le comportement à l'exécution.

## Critères d'acceptation proposés
Une même entrée produit le même résultat; un changement sans impact ne réécrit pas les documents; un changement de signature signale les vues dépendantes; une exigence ambiguë est bloquée; une modification manuelle validée n'est pas écrasée; un contrôle échoué bloque la publication. Tests à réaliser lors de l'implémentation.

Ce document formalise les instructions utilisateur et des propositions techniques à valider. Aucun outil d'architecture n'est implémenté par ce commit.
