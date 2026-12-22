# Analyse et suivi des demandes de prêts – Power BI

Projet du module **Visualisation de données**, Bachelor Big Data, EST Fkih Ben Salah (2026–2027).

**Auteurs :** Aimen Younous et Mohamed Chaoui  
**Sous l’encadrement de :** Pr. Mme Ichrak Khoulki

> ⚠️ Données **fictives**, utilisées uniquement pour l’apprentissage.

## Objectif
Suivre les demandes de crédit, comparer les agences et aider à prendre de meilleures décisions : combien de demandes, lesquelles sont accordées, où et quand.

## Modèle de données
| Table | Rôle | Pourquoi |
|---|---|---|
| `Demandes` | Faits : une ligne par demande | Source de tous les indicateurs |
| `agence` | Dimension, avec la colonne `Ville_Maroc` | Filtrer par agence, appliquer le RLS et placer les villes sur la carte |
| `Calendrier` | Dates du 01/01/2024 au 31/12/2025 | Filtrer et analyser par année et par mois |
| `Objectif prets` | Paramètre de 0 à 500, pas de 10 | Tester différents objectifs (table non reliée) |

Relations plusieurs-à-un à filtre unique : `Demandes[agence]` → `agence[agence]` et `Demandes[Date_demande]` → `Calendrier[Date]`.

## Page 1 : Accueil
Présente l’objectif et le public, avec des boutons pour que l’utilisateur navigue sans chercher les onglets.

![Accueil](images/accueil.png)

## Page 2 : Demandes de prêts
Répond à la question : **quelle est la situation des demandes ?**

![Demandes de prêts](images/demandes_prets.png)

| Visuel | Ce qu’il montre | Pourquoi ce choix |
|---|---|---|
| Carte « Nombre de demandes » | Volume total | Un chiffre clé se lit immédiatement |
| Carte « Montant moyen » | Montant moyen demandé (toutes décisions) | Donne l’ordre de grandeur d’un dossier |
| Carte « Taux d’acceptation » | Part des demandes accordées | Permet de comparer malgré des volumes différents |
| Barres par décision | Accordés contre refusés | Deux longueurs côte à côte se comparent facilement |
| Barres par agence | Volume par agence, trié | Le tri donne le classement |
| Courbe mensuelle | Demandes par mois | Une courbe montre la tendance, les pics et les creux. Avec « Tout », les mois de 2024 et 2025 sont cumulés |
| Barre de progression + carte % | Prêts accordés et reste à atteindre | Montre la distance à l’objectif |
| Curseur « Objectif de prêts » | Objectif choisi (30 par défaut) | Permet de simuler des scénarios |
| Segments période et agence | Filtres | L’utilisateur explore selon son besoin |

## Page 3 : Performance agence
Répond à la question : **quelles agences se démarquent ?**

![Performance agence](images/performance_agence.png)

| Visuel | Ce qu’il montre | Pourquoi ce choix |
|---|---|---|
| Colonnes empilées | Accordés et refusés par agence | Montre le total et sa composition |
| Tableau | Demandes, montant moyen, taux | Donne les valeurs exactes ; la couleur signale les écarts |
| Barres par catégorie socioprofessionnelle | Profil des demandeurs, trié | Les barres horizontales restent lisibles avec des libellés longs |
| Carte géographique | Décisions par ville, taille selon le nombre de demandes | Situe les agences et leur répartition |
| Segments et boutons | Filtres et navigation | Analyse ciblée |

## Titres dynamiques
Les titres sont des mesures DAX : ils changent avec les filtres et affichent le message principal. L’utilisateur comprend le graphique avant de lire les axes.

<details>
<summary>Titre : décision</summary>

```DAX
Titre Insight Decision =
VAR NbAccorde =
    CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "ACCORDÉ" )
VAR NbRefuse =
    CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "REFUSÉ" )
VAR InsightTexte =
    SWITCH (
        TRUE (),
        ISBLANK ( NbAccorde ) && ISBLANK ( NbRefuse ), "Aucune demande sur cette sélection",
        NbAccorde > NbRefuse, "Les prêts accordés (" & NbAccorde & ") dépassent les refusés (" & NbRefuse & ")",
        NbRefuse > NbAccorde, "Les prêts refusés (" & NbRefuse & ") dépassent les accordés (" & NbAccorde & ")",
        "Égalité entre prêts accordés et refusés (" & NbAccorde & ")"
    )
VAR ContexteAgence = SELECTEDVALUE ( 'agence'[agence] )
VAR ContexteMois = SELECTEDVALUE ( 'Calendrier'[Mois] )
VAR Suffixe =
    IF (
        NOT ISBLANK ( ContexteAgence ) || NOT ISBLANK ( ContexteMois ),
        " — " & COALESCE ( ContexteAgence, "Toutes agences" ) & COALESCE ( " / " & ContexteMois, "" ),
        ""
    )
RETURN
InsightTexte & Suffixe
```
</details>
<details>
<summary>Titre : volume par agence</summary>

```DAX
Titre Nombre de Demandes par Agence =
VAR AgenceFiltree = SELECTEDVALUE ( 'agence'[agence] )
VAR DecisionFiltree = SELECTEDVALUE ( 'Demandes'[Décision] )
VAR MoisFiltre = SELECTEDVALUE ( 'Calendrier'[Mois] )
VAR BaseTitre = "Nombre de demandes par agence"
VAR Details =
    CONCATENATEX (
        FILTER (
            {
                ( "Agence", AgenceFiltree ),
                ( "Décision", DecisionFiltree ),
                ( "Mois", MoisFiltre )
            },
            NOT ISBLANK ( [Value2] )
        ),
        [Value2],
        " | "
    )
RETURN
IF (
    Details <> "",
    BaseTitre & " - " & Details,
    BaseTitre & " - Toutes les agences"
)
```
</details>
<details>
<summary>Titre : évolution mensuelle</summary>

```DAX
Titre Insight Evolution Mensuelle =
VAR MoisTable =
    ADDCOLUMNS (
        VALUES ( 'Calendrier'[Mois] ),
        "@NbDemandes", CALCULATE ( COUNTROWS ( 'Demandes' ) )
    )
VAR MoisActifs = FILTER ( MoisTable, NOT ISBLANK ( [@NbDemandes] ) && [@NbDemandes] > 0 )
VAR MaxVal = MAXX ( MoisActifs, [@NbDemandes] )
VAR MinVal = MINX ( MoisActifs, [@NbDemandes] )
VAR MoisPic =
    CONCATENATEX ( FILTER ( MoisActifs, [@NbDemandes] = MaxVal ), 'Calendrier'[Mois], ", " )
VAR MoisBas =
    CONCATENATEX ( FILTER ( MoisActifs, [@NbDemandes] = MinVal ), 'Calendrier'[Mois], ", " )
RETURN
IF (
    COUNTROWS ( MoisActifs ) = 0,
    "Évolution mensuelle : aucune demande sur cette sélection",
    "Évolution mensuelle : pic en le mois " & MoisPic & " (" & MaxVal & ") — plus bas en le mois " & MoisBas & " (" & MinVal & ")"
)
```
</details>
<details>
<summary>Titre : décisions par agence</summary>

```DAX
Titre Insight Agences Decision =
VAR NbAccorde =
    COALESCE ( CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "ACCORDÉ" ), 0 )
VAR NbRefuse =
    COALESCE ( CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "REFUSÉ" ), 0 )
VAR TopAgenceTable =
    ADDCOLUMNS (
        VALUES ( 'agence'[agence] ),
        "@Accordes", CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "ACCORDÉ" )
    )
VAR MaxAccordesAgence = MAXX ( TopAgenceTable, [@Accordes] )
VAR MeilleureAgence =
    CONCATENATEX (
        FILTER ( TopAgenceTable, [@Accordes] = MaxAccordesAgence && [@Accordes] > 0 ),
        'agence'[agence],
        ", "
    )
VAR ResumeGlobal =
    SWITCH (
        TRUE (),
        NbAccorde = 0 && NbRefuse = 0, "Aucune demande sur cette sélection",
        NbAccorde > NbRefuse, "Accordés (" & NbAccorde & ") > Refusés (" & NbRefuse & ")",
        NbRefuse > NbAccorde, "Refusés (" & NbRefuse & ") > Accordés (" & NbAccorde & ")",
        "Égalité Accordés / Refusés (" & NbAccorde & ")"
    )
RETURN
IF (
    NbAccorde = 0 && NbRefuse = 0,
    ResumeGlobal,
    ResumeGlobal & " — leader accords : " & MeilleureAgence & " (" & MaxAccordesAgence & ")"
)
```
</details>
<details>
<summary>Titre : tableau</summary>

```DAX
Titre Insight Tableau Agences =
VAR AgencesTable =
    ADDCOLUMNS (
        VALUES ( 'agence'[agence] ),
        "@NbDemandes", CALCULATE ( COUNTROWS ( 'Demandes' ) ),
        "@TauxAcc",
            DIVIDE (
                CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "ACCORDÉ" ),
                CALCULATE ( COUNTROWS ( 'Demandes' ) )
            )
    )
VAR AgencesActives = FILTER ( AgencesTable, [@NbDemandes] > 0 )
VAR MaxTaux = MAXX ( AgencesActives, [@TauxAcc] )
VAR MinTaux = MINX ( AgencesActives, [@TauxAcc] )
VAR MeilleureAgence =
    CONCATENATEX ( FILTER ( AgencesActives, [@TauxAcc] = MaxTaux ), 'agence'[agence], ", " )
VAR MoinsBonneAgence =
    CONCATENATEX ( FILTER ( AgencesActives, [@TauxAcc] = MinTaux ), 'agence'[agence], ", " )
VAR AgenceUnique = SELECTEDVALUE ( 'agence'[agence] )
RETURN
SWITCH (
    TRUE (),
    COUNTROWS ( AgencesActives ) = 0, "Performance par agence : aucune donnée",
    NOT ISBLANK ( AgenceUnique ),
        "Performance de " & AgenceUnique & " : taux d'acceptation de " & FORMAT ( MaxTaux, "0%" ),
    "Taux d'acceptation : meilleur à " & MeilleureAgence & " (" & FORMAT ( MaxTaux, "0%" ) & ") — plus bas à " & MoinsBonneAgence & " (" & FORMAT ( MinTaux, "0%" ) & ")"
)
```
</details>
<details>
<summary>Titre : catégories</summary>

```DAX
Titre Insight Categorie Socio =
VAR CategoriesTable =
    ADDCOLUMNS (
        VALUES ( 'Demandes'[Catégorie_socioprofessionnelle] ),
        "@NbDemandes", CALCULATE ( COUNTROWS ( 'Demandes' ) )
    )
VAR CategoriesActives =
    FILTER (
        CategoriesTable,
        NOT ISBLANK ( 'Demandes'[Catégorie_socioprofessionnelle] ) && [@NbDemandes] > 0
    )
VAR MaxVal = MAXX ( CategoriesActives, [@NbDemandes] )
VAR MinVal = MINX ( CategoriesActives, [@NbDemandes] )
VAR TopCat =
    CONCATENATEX (
        FILTER ( CategoriesActives, [@NbDemandes] = MaxVal ),
        'Demandes'[Catégorie_socioprofessionnelle],
        ", "
    )
VAR LowCat =
    CONCATENATEX (
        FILTER ( CategoriesActives, [@NbDemandes] = MinVal ),
        'Demandes'[Catégorie_socioprofessionnelle],
        ", "
    )
RETURN
IF (
    COUNTROWS ( CategoriesActives ) = 0,
    "Aucune demande par catégorie sur cette sélection",
    "Plus de demandes en " & TopCat & " (" & MaxVal & ") — moins en " & LowCat & " (" & MinVal & ")"
)
```
</details>
<details>
<summary>Titre : carte</summary>

```DAX
Titre Insight Carte Agences =
VAR AgencesMap =
    ADDCOLUMNS (
        VALUES ( 'agence'[agence] ),
        "@Accordes", COALESCE ( CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "ACCORDÉ" ), 0 ),
        "@Refuses", COALESCE ( CALCULATE ( COUNTROWS ( 'Demandes' ), 'Demandes'[Décision] = "REFUSÉ" ), 0 )
    )
VAR AgencesActives = FILTER ( AgencesMap, [@Accordes] + [@Refuses] > 0 )
VAR MaxAcc = MAXX ( AgencesActives, [@Accordes] )
VAR TopAccAgence =
    CONCATENATEX ( FILTER ( AgencesActives, [@Accordes] = MaxAcc ), 'agence'[agence], ", " )
VAR AgencesMajoriteRefus =
    CONCATENATEX ( FILTER ( AgencesActives, [@Refuses] > [@Accordes] ), 'agence'[agence], ", " )
VAR AgenceUnique = SELECTEDVALUE ( 'agence'[agence] )
VAR TotalAcc = SUMX ( AgencesActives, [@Accordes] )
VAR TotalRef = SUMX ( AgencesActives, [@Refuses] )
RETURN
SWITCH (
    TRUE (),
    COUNTROWS ( AgencesActives ) = 0, "Répartition géographique : aucune demande",
    NOT ISBLANK ( AgenceUnique ),
        AgenceUnique & " : " & TotalAcc & " accordés vs " & TotalRef & " refusés",
    AgencesMajoriteRefus <> "",
        "Répartition géographique : majorité d'accords (pic à " & TopAccAgence & "), sauf " & AgencesMajoriteRefus,
    "Répartition géographique : majorité d'accords dans toutes les agences (pic à " & TopAccAgence & ")"
)
```
</details>

## Mesures DAX principales
`DIVIDE` évite les erreurs de division par zéro et `DISTINCTCOUNT` compte chaque demande une seule fois.

```DAX
Nombre de demandes =
DISTINCTCOUNT('Demandes'[id_demande])

Taux d'acceptation =
DIVIDE(CALCULATE([Nombre de demandes], Demandes[Décision] = "ACCORDÉ"), [Nombre de demandes])

Montant moyen des prêts (DH) =
AVERAGE('Demandes'[Montant_pret_demandé(DH)])

Prêts accordés =
CALCULATE(
    COUNTROWS('Demandes'),
    'Demandes'[Décision] = "ACCORDÉ"
)

Objectif sélectionné =
SELECTEDVALUE('Objectif prets'[Objectif prets], 30)

Taux de progression =
DIVIDE(
    [Prêts accordés],
    [Objectif sélectionné],
    0
)

Progress réalisé =
MIN(
    [Prêts accordés],
    [Objectif sélectionné]
)

Progress restant =
MAX(
    0,
    [Objectif sélectionné] - [Prêts accordés]
)
```

Mesures préparées mais non affichées : `Taux de refus`, `Apport moyen`, `Part des cadres`, `Part professions intermédiaires`. La colonne calculée `Tranche de revenu` classe les revenus : moins de 6 000 DH, de 6 000 à 12 000 DH, plus de 12 000 DH.

## Sécurité (RLS)
Le rôle **Directeur Fès** applique `[agence] = "FÈS"` sur la table `agence` ; le filtre se propage aux demandes. Un directeur ne voit ainsi que son agence.

Test dans Power BI Desktop : **Modélisation → Voir comme → Directeur Fès**.

![Rôle Directeur Fès](images/test_role_fes.png)

## Couleurs
Bleu foncé pour la structure, dégradés de bleu pour les classements, vert et rouge pour attirer l’attention sur les décisions et les écarts.

## Utilisation
Cloner le dépôt puis ouvrir `powerbi-analyse-demandes-prets.pbix` avec Power BI Desktop.

