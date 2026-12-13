# Analyse de cohérence de reqs/01_besoin.sdoc

État analysé : commit `fdb3d2e` sur `main` (18 novembre 2026). Aucune modification n'a été faite dans le .sdoc.

Contrôles automatiques : `strictdoc export` (0.30.4) passe sans erreur. Aucun UID dupliqué ou manquant, aucun lien parent cassé (tous les parents existent, toutes les exigences ont un UID).

Les rattachements de BES-F-03 et BES-F-04 aux cas d'usage ne sont pas remis en cause.

## A. Erreurs de saisie (StrictDoc ne les voit pas)

| # | UID | Constat | Correction proposée |
| --- | --- | --- | --- |
| A1 | CU-05 | Le bloc STATEMENT n'est pas fermé avant `RATIONALE: >>>`. StrictDoc l'accepte, mais la justification « Permettre la création de formes aérodynamiques complexes » est avalée dans l'énoncé et RATIONALE reste vide. Si l'on ajoute simplement le `<<<`, StrictDoc refuse le fichier : la grammaire déclare COMMENT avant RATIONALE (testé). | Fermer l'énoncé par `<<<`, puis soit placer RATIONALE après COMMENT dans CU-05, soit déclarer RATIONALE avant COMMENT dans la grammaire (ordre habituel de StrictDoc, BES-F-11 reste valide dans les deux cas). |
| A2 | CU-01 | La ligne `TBdeleted: Esquisse un profil coté…` est restée dans l'énoncé, alors que l'exigence est au statut Validé. | Supprimer la ligne, ou la déplacer en COMMENT si le scénario détaillé doit rester. |

## B. Contradictions

| # | UID | Constat | Correction proposée |
| --- | --- | --- | --- |
| B1 | BES-F-09 / BES-F-16 | BES-F-09 (Indispensable, Socle v1) exige une nomenclature dans les mises en plan, mais la nomenclature fait partie de BES-F-16, passé en Socle v2. | Soit retirer « nomenclature » de BES-F-09 (ou la limiter à une nomenclature simple, liste des pièces), soit remettre la partie nomenclature de BES-F-16 en v1. |
| B2 | BES-F-16 | Priorité « Important » (définie comme « version 1 si possible ») avec une cible Socle v2. | Passer la priorité à Souhaitable, ou la cible à Socle v1. |
| B3 | BES-T-10 / BES-T-05 | BES-T-10 est le seul besoin encore en Brouillon, alors que BES-T-05 (Validé) s'y réfère explicitement. | Valider BES-T-10, ou le laisser en Brouillon et le signaler comme point ouvert. |
| B4 | BES-T-07 / décision open source | BES-T-07 dit « code original » ; l'expression du besoin dit « écrit entièrement à partir de zéro ». Cela entre en tension avec la décision de s'appuyer d'abord sur des bibliothèques open source (solveur d'esquisse existant, Open CASCADE, Qt). | Reformuler : « Code, icônes et ressources propres au projet originaux ; dépendances open source autorisées si leur licence est compatible avec l'usage prévu (projet privé) ; aucune réutilisation d'un logiciel propriétaire. » |
| B5 | CU-02 / BES-F-05 | CU-02 dit « en évitant les interférences », BES-F-05 dit « détecter les interférences ». Éviter suppose un blocage automatique, détecter seulement un signalement. | Aligner CU-02 sur « en détectant les interférences ». |

## C. Doublons et recouvrements

| # | UID | Constat | Correction proposée |
| --- | --- | --- | --- |
| C1 | BES-F-19 / BES-F-04 / BES-F-17 / BES-F-01 | Les points de départ d'une esquisse sont répartis sur trois besoins : face, plan ou axe (F-19), plan de coupe (F-04), repère local (F-17). La contrainte de l'esquisse est dans F-01, pas dans F-19 alors que son titre est « Esquisses paramétriques ». | Regrouper dans BES-F-19 : « Créer une esquisse 2D contrainte sur une face plane, un plan (principal, de repère local ou de coupe)… avec contraintes géométriques et cotes ». Retirer la mention d'esquisse de F-04 et F-17, et faire dire à F-01 « à partir d'une esquisse (BES-F-19) ». |
| C2 | BES-F-02 | Le COMMENT ajoute un autre besoin que l'énoncé : montrer les liens entre opérations 3D et esquisses (arbre de construction). L'énoncé, lui, porte sur la modification et le recalcul. | Intégrer ce besoin à l'énoncé (« …et visualiser les dépendances entre opérations et esquisses ») ou en faire un besoin séparé. |

## D. Termes et cibles divergents

| # | UID | Constat | Correction proposée |
| --- | --- | --- | --- |
| D1 | BES-F-13/14/15/16, BES-F-18 | Les cibles « Socle v2 » et « Socle v3 » ne sont définies nulle part ; l'expression du besoin parle encore de « Version intermédiaire » et de modules métier. Les macros (F-13), le calcul de structure, l'usinage et la gestion de données produit sont désormais tous en v2, la reconstruction en v3. | Définir les versions (v1, v2, v3) dans le périmètre de l'expression du besoin, ou une liste fermée (SingleChoice) pour CIBLE dans la grammaire. |
| D2 | CU-06 / BES-F-08 | « sans réinstaller le socle » (CU-06) contre « sans recompiler le socle » (BES-F-08) ; « modules » contre « modules métier ». | Retenir les deux conditions dans BES-F-08 (« sans recompiler ni réinstaller le socle ») et employer « module métier » partout. |
| D3 | CU-03 / BES-F-09 | Export « PDF ou DXF » contre « PDF et DXF ». | Garder « et » dans le besoin (les deux formats sont disponibles), « ou » dans le cas d'usage est acceptable. À confirmer. |
| D4 | CU-05, BES-F-19 | « à valider avec le bureau d'étude » : l'expression du besoin dit que Fab travaille seul. | Préciser qui est le bureau d'étude, ou écrire « à valider par Fab ». |

## E. Exigences ambiguës ou non vérifiables

| # | UID | Constat | Correction proposée |
| --- | --- | --- | --- |
| E1 | CU-05 | « et autres outils jugés utiles dans ce but par le développeur » : le périmètre est laissé ouvert. | Acceptable pour un cas d'usage si BES-F-10 fixe la liste minimale ; sinon retirer la fin de phrase. |
| E2 | BES-F-01 | La liste des opérations est passée en COMMENT avec « liste non exhaustive » : l'énoncé ne dit plus quelles opérations sont exigées en v1. | Remettre dans l'énoncé la liste minimale exigée (« au minimum : extrusion, poche, révolution… »). |
| E3 | BES-F-19 | « à partir d'un axe » : un axe seul ne définit pas un plan d'esquisse. « figure, etc. » est ouvert. | Préciser (plan normal à l'axe passant par un point ?) et donner la liste minimale d'outils. |
| E4 | BES-F-11 | « matériaux » est ambigu (affecter un matériau ? analyser ?). La justification « pour calcul d'erreur » n'est pas claire. | « Affecter un matériau (masse volumique) à chaque pièce » ; préciser de quelle erreur il s'agit. |
| E5 | BES-T-05 | Statut Validé mais les valeurs restent une « Proposition ». | Figer les seuils, ou indiquer que la valeur sera fixée par le prototype viewer 3D. |
| E6 | BES-T-03, BES-T-04, BES-T-09 | « toutes les versions suivantes », « ne jamais perdre », « code commenté » ne sont pas mesurables tels quels. | Normal au niveau besoin ; à décliner en exigences mesurables (période de sauvegarde, règles de commentaire) dans la spécification. |
| E7 | Toutes | Le champ VERIFICATION n'est renseigné sur aucune exigence. | Le renseigner (Test, Analyse, Inspection, Démonstration) au moins pour les BES-F et BES-T. |

## F. Exigences non rattachées à un cas d'usage

BES-T-01, 02, 03, 04, 05, 07, 08, 09 et 10 n'ont aucun parent (seul BES-T-06 est rattaché à CU-06). C'est cohérent pour des besoins techniques transverses, mais la matrice les signalera comme orphelins. Proposition : l'assumer et l'écrire dans la section « Gestion des exigences » (les BES-T sont des racines), plutôt que d'ajouter des liens artificiels.

## G. Écart avec l'expression du besoin (docs/01_besoin/expression_du_besoin.md)

Le .sdoc fait foi, mais le document Markdown n'est plus à jour : anciens énoncés des CU, BES-F-19 absent, « Dix-huit besoins dont neuf indispensables » (il y en a 19, dont 13 indispensables), priorités et cibles anciennes, jalon 3 avec BES-F-16, jalon 6 « Version intermédiaire », BES-F-19 absent du jalon 2, statut « brouillon v0.3 ». La VERSION du .sdoc est aussi restée à 0.3 alors que tout est passé en Validé.

Proposition : mettre à jour le Markdown et passer les deux à la version 1.0 une fois les points ci-dessus tranchés.

## H. Coquilles

CU-03 : « génerer » → « générer », « vues suivants » → « vues suivant ».
