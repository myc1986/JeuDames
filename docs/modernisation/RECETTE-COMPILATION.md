# I01.3 — Recette de compilation historique
Statut : préparée, non exécutée.
Référence : c57ad2134237412c3cf68ed9381ae0f51e2be0de.
Contrôle local : git et java disponibles; dotnet, mono, msbuild, mcs et plantuml absents du PATH. Ne pas assimiler absence du PATH à absence absolue.
JeuDames.sln : format 12.00, Visual Studio 2012, Debug et Release Any CPU; dépendance explicite JeuDames vers APIJeuMorpionCsharp. Les deux projets ciblent .NET Framework 4.5.
## Procédure proposée
Sur une machine Windows existante, disposant déjà d'un MSBuild compatible et des assemblies de référence 4.5, ouvrir un terminal développeur. Vérifier la licence et l'absence de coût supplémentaire. Utiliser un clone isolé, sans secrets, et ne pas exécuter les binaires NuGet historiques.
```powershell
git clone https://github.com/myc1986/JeuDames.git JeuDames-recette
Set-Location JeuDames-recette
git checkout --detach c57ad2134237412c3cf68ed9381ae0f51e2be0de
git status --porcelain
msbuild -version
msbuild JeuDames.sln /t:Build /p:Configuration=Debug "/p:Platform=Any CPU" /p:RestorePackages=false /p:RestoreDuringBuild=false /v:normal /fl "/flp:logfile=build-historique.log;verbosity=normal"
$LASTEXITCODE
```
Commandes proposées, non testées. Inspecter les imports MSBuild et cibles avant exécution; isoler le réseau si possible. Aucun restore explicite. Si assemblies absentes, classer comme blocage environnement, ne pas modifier la cible pour masquer le problème. Mono ou SDK moderne : candidats distincts, compatibilité à démontrer. Pas d'installation ni CI payante sans vérification de coût marginal nul.
## Preuves attendues
Commit, OS, version compilateur, références disponibles, commande, code retour, journal expurgé, classification erreurs environnement/source. Répéter en Release après diagnostic Debug. Aucun succès de compilation ne prouve à lui seul la jouabilité.
## Suite
Corriger les contrats un à un avec tests de caractérisation; mettre à jour UML et audit après chaque changement. Variante et cible future non validées. Aucun achat ni changement fonctionnel.
