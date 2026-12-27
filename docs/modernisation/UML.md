# Plan UML 2.5.1
Statut : modèle cible conceptuel proposé, non extrait du code. L'AS-IS reste à établir en I02. Sources PlantUML à versionner; le rendu et la conformité sémantique doivent être vérifiés.
| Diagramme | Périmètre | Validation |
|---|---|---|
| Classes | Partie, Plateau, Pièce, Coup, Règles | attributs, opérations, multiplicités, invariants |
| Objets | position initiale et position de capture | instances conformes aux classes |
| Composants | interface, application, domaine, stockage, IA | interfaces et dépendances |
| Structure composite | moteur et ports | connecteurs et rôles |
| Paquetages | séparation des responsabilités | absence de cycles non justifiés |
| Déploiement | hôte et artefacts | plateformes réelles confirmées |
| Profils | stéréotypes et contraintes éventuels | extensions du métamodèle justifiées |
| Cas d'utilisation | jouer, consulter, reprendre | acteurs, préconditions, alternatives |
| Activités | choix et validation du coup | branches, gardes, captures |
| Machines à états | cycle de partie | transitions et événements |
| Séquences | jouer, sauvegarder, IA | messages, alternatives et erreurs |
| Communication | collaboration pendant un tour | messages numérotés |
| Vue globale d'interaction | partie complète | références aux interactions |
| Temps | tour temporisé et IA | unités, contraintes, événements |
## Modèle initial
Le moteur reçoit une intention de coup et vérifie sa légalité avant mutation. Une partie possède un plateau, un joueur actif et un jeu de règles. La variante historique doit être identifiée avant de fixer les dimensions ou la priorité des captures. Les rafles sont représentées par un coup complet. L'interface et l'IA ne contournent pas les règles. La persistance est optionnelle et séparée.
## Critères de complétude
Les 14 vues sont produites ou justifiées si non pertinentes, reliées aux exigences et aux sources pour l'AS-IS, cohérentes entre elles, rendues et relues. Ce document est un plan, pas la modélisation intégrale.
