# I01 / ARCH-01 — audit statique initial
Référence immuable : c57ad2134237412c3cf68ed9381ae0f51e2be0de. Arbre Git récursif non tronqué. Compilation et exécution non réalisées.
## Faits vérifiés
- JeuDames/JeuDames.csproj : WinExe, .NET Framework 4.5, System.Windows.Forms, référence au projet APIJeuMorpionCsharp.
- JeuDames/Program.cs : Main vide, attribut STAThread. Aucun démarrage de formulaire dans cette méthode.
- APIJeuMorpionCsharp/APIJeuMorpionCsharp/APIJeuMorpionCsharp.csproj : bibliothèque .NET Framework 4.5, WinForms, System.Drawing; aucun PackageReference dans les deux fichiers projet lus.
- Classes/Plateau.cs : constructeur instancie CaseMorpion et récupère ControlCaseMorpion; victoire par alignements dans les méthodes lues; SymbolePlusRepresente lève NotImplementedException.
- Classes/CaseDames.cs : hérite Case; EstOccupee et ContientUneDame retournent toujours false, TODO; constructeur ne renseigne pas _maCoordonnee.
- Enums/ECouleurCaseDames.cs : enum vide.
- Classes/Case.cs : _value IPion, _maRepresentation IRepresentationCaseMorpion; GetId utilise _maCoordonnee; AnnulerElement appelle une représentation graphique.
- Interfaces/ICase.cs : RecevoirElement(IElement), GetElement retourne IElement, contrairement à Case qui utilise IPion. Aucun fichier IElement dans l'arbre. Erreur de compilation probable, non confirmée par build.
- Classes/Pion.cs : valeur string, implémente IPion.
- Classes/PartieMorpion.cs : initialisation du terrain commentée; démarrage de configuration sur thread, puis Join sur thread courant. Risque de blocage à vérifier, pas un résultat d'exécution.
- Analyse contient DGML et .cd; deux fichiers de séquence de 4 octets. Pas de projet de tests ni fichier de licence identifié dans l'arbre.
Les chemins Classes/Interfaces/Enums sont relatifs à APIJeuMorpionCsharp/APIJeuMorpionCsharp.
## Conclusion
Le jeu de dames est un embryon, non une application jouable démontrée. Préserver le code historique, ne pas réutiliser les règles du morpion comme règles de dames. Confirmer la variante et la cible d'exécution avant implémentation métier. Vérifier droits de distribution avant publication.
## ARCH-02 — audit partiel USAL
Source usal-documentation/usal_docs/pipeline.py, blob 3a23e7ce11fcf689d8fc3c009f963e82e731403e : MODULES fixe 14 dépôts; snapshot exige leur présence et des arbres propres; compileall/unittest; vérifications Node et navigateur; extraction limitée aux .py; verrou exclusif; vérification des commits avant publication; aperçu distinct. Le pipeline n'est pas directement compatible C#. Réutiliser les principes, étudier un extracteur C# et un pipeline paramétrable; ne pas copier le code sans vérifier la licence. Aucun test USAL exécuté.
## Prochaine micro-itération
Inventorier signatures restantes, établir procédure de compilation gratuite et reproductible, vérifier les erreurs réelles; puis compléter UML AS-IS. Aucun changement de comportement ni dépense engagé.
