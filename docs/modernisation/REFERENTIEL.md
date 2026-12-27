# Référentiel de développement
## Pratiques observées (README des dépôts sources)
- LearnGame : guide de référence, exigences, jalons, critères et PR brouillons.
- CombatForge : domaine indépendant, adaptateurs, schémas versionnés, ADR et accessibilité.
- catalogue-skill-et-agent : registre opérationnel, preuves de régression, distinction prototype/production.
- socle-securite-universel : aucun secret ni donnée client dans Git; preuves locales distinctes des audits indépendants.
- usal-documentation : documentation reliée au commit, génération reproductible et séparation aperçu/publication.
Audit transversal partiel : cinq sources documentaires, pas une analyse exhaustive de tous les dépôts. Aucun code privé ni détail métier importé.
## Cycle de travail
1. Identifier exigence, état initial et critères d'acceptation.
2. Écrire un test de caractérisation ou un test échouant pour le comportement attendu.
3. Appliquer le changement minimal; exécuter tests ciblés puis suite complète.
4. Mettre à jour UML, documentation, matrice et journal si concernés.
5. Ouvrir une PR courte avec preuves, risques et retour arrière. Revue avant fusion.
Ne pas prétendre avoir exécuté un contrôle non exécuté. Ne pas changer de technologie sans ADR et comparaison.
## Documents à produire
Cahier des charges, spécifications fonctionnelles et techniques, DAT AS-IS/TO-BE, UML, ADR, matrice exigences/tests, stratégie de tests, guide de build, sécurité, accessibilité, manuel utilisateur, exploitation, CHANGELOG, guide de contribution et registre des risques. Chaque document indique statut, version, sources et critères de revue.
