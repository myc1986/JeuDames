# Étude comparative initiale — 2026-12-27
Statut : étude documentaire partielle, aucun essai exécuté, aucun choix définitif.
## Sources et capacités annoncées
- OMG UML 2.5.1 : métamodèle et fichiers XMI normatifs https://www.omg.org/spec/UML/2.5.1
- Enterprise Architect : 14 diagrammes UML 2.5, exigences, rétro-ingénierie, rapports, COM, XMI. https://www.sparxsystems.org/products/ea/ ; https://www.sparxsystems.org/enterprise-architect/
- Papyrus Desktop : UML 2.5, extensions, modèle ouvert; Classic non maintenu activement. https://eclipse.dev/papyrus/downloads/index.html ; https://eclipse.dev/papyrus/
- Modelio : UML2, BPMN, Java reverse, XMI, publication HTML, Jython, API Java. https://github.com/ModelioOpenSource/Modelio
- Visual Paradigm : rétro-ingénierie multilangage, Doc Composer, matrices, éditions distinctes. https://www.visual-paradigm.com/desktop ; https://www.visual-paradigm.com/features/code-engineering-tools/
- PlantUML : CLI et Docker, rendu textuel, pas un référentiel sémantique complet. https://plantuml.com/command-line
- Structurizr : modèle C4 textuel, pas un remplacement UML. https://docs.structurizr.com/as-code
- Mermaid : candidat de rendu Markdown, non approfondi.
- USAL Documentation : README décrit extraction Python et pipeline reproductible; implémentation à auditer.
## Pondération proposée
UML 15%, documentation 15%, rétro-ingénierie 10%, exigences 10%, Git/CI 10%, normes 10%, extensibilité 10%, portabilité 5%, coûts 5%, sécurité 5%, pérennité 5%. Pas de notes avant preuves.
## Recette commune
T01 import sources réelles; T02 classes et signatures; T03 relations; T04 14 vues UML; T05 aller-retour XMI; T06 détection changement; T07 impact documentaire; T08 préservation annotations; T09 DAT et spécifications; T10 traçabilité; T11 CI; T12 reproductibilité; T13 confidentialité; T14 migration; T15 coût et maintenance. Tous non exécutés. Consigner versions, commit, configuration, preuves, limites. Les normes exactes et licences des éditions restent à vérifier.
## Lots proposés
ARCH-01 inventaire; 02 audit USAL; 03 Papyrus; 04 Modelio; 05 Enterprise Architect; 06 Visual Paradigm; 07 PlantUML/Structurizr; 08 XMI; 09 comparaison; 10 ADR; 11 intégration; 12 généralisation. Pas de licence achetée ni service externe activé.
## Orientation à éprouver
Comparer solution intégrée, développement maison et hybride. Hypothèse de travail : modèle sémantique UML existant + pipeline documentaire et provenance réutilisable. Ne pas dupliquer le métamodèle ni écraser les exigences humaines. Choix soumis à recette et validation utilisateur. Budget, OS et contraintes de licence à confirmer.
