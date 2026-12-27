# I01.2 — contrats historiques
Référence : c57ad2134237412c3cf68ed9381ae0f51e2be0de. Analyse statique uniquement.
Sources relatives à APIJeuMorpionCsharp/APIJeuMorpionCsharp :
- Interfaces/IPion.cs : interface sans visibilité publique explicite, hérite ICloneable, méthodes abstract Valeur et Clone. Compatibilité compilateur historique à vérifier.
- Interfaces/ITerrainJeu.cs : PoserElement(Coordonnee, IPion), alors que Classes/Plateau.cs déclare PoserElement(Coordonnee, Pion). Incompatibilité probable, à confirmer au build.
- Classes/CaseMorpion.cs : hérite Case; deux constructeurs, représentation graphique; EstOccupee dépend de la valeur et d'une image globale; GetPion et RecevoirElement utilisent IPion.
- Classes/Coordonnee.cs : X et Y modifiables, deux constructeurs, conversion via MethodesGlobales, clonage superficiel.
- Classes/ConfigurationPartie.cs : NbrPions et NbrCases retournent taille au carré, NbrElementGagnant retourne TailleGrille. Ne pas transposer ces règles du morpion aux dames.
- Classes/Joueur.cs : implémente IJoueur, Jouer appelle MethodesGlobales.SelectionnerCoordonnee; constructeur avec signe ne l'affecte pas.
## Recette proposée, non exécutée
1. Identifier un compilateur gratuit déjà disponible et vérifier sa compatibilité .NET Framework 4.5.
2. Construire le commit historique dans un environnement isolé sans exécuter les anciens binaires NuGet versionnés.
3. Conserver commande, versions, sortie et code retour; distinguer erreurs d'environnement et erreurs de source.
4. Corriger un seul contrat à la fois après test de caractérisation, sans changement de règles métier.
5. Mettre à jour UML AS-IS et registre des anomalies.
Variante, plateforme cible et droits de distribution non confirmés. Aucun changement fonctionnel.
