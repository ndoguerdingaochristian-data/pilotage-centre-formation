# Mesures DAX du projet

Les **48 mesures** réellement créées dans le rapport, extraites du fichier `.pbix`. Elles sont regroupées dans une table dédiée `_Mesures` et organisées par thème. Chaque bloc reprend l'ensemble des mesures d'un thème, sous la forme `Nom = formule`.


## Volume

```dax
Nb Apprenants = DISTINCTCOUNT(DimApprenant[ApprenantID])

Nb Inscriptions = COUNTROWS(FactInscriptions)

Nb Inscriptions Confirmées = CALCULATE(DISTINCTCOUNT(FactInscriptions[InscriptionID]),FactInscriptions[StatutInscription]="Confirmée")

Nb Programmes = COUNTROWS(DimProgramme)

Nb Sessions = DISTINCTCOUNT(FactAssiduite[SessionID])

Nb formateurs = DISTINCTCOUNT(DimFormateur[FormateurID])

Nb Sessions par programme = CALCULATE(COUNTROWS(FactSessionsFormation), USERELATIONSHIP(DimProgramme[ProgrammeID], FactSessionsFormation[ProgrammeID]))
```

## Finances (recouvrement)

```dax
Montant total des inscriptions = SUMX(FactInscriptions,RELATED(DimProgramme[FraisProgramme]))

Montant total payé = SUM(FactPaiements[MontantPaiement])

Reste à recouvrer = [Montant total des inscriptions]-[Montant total payé]

Taux de recouvrement = DIVIDE([Montant total payé],[Montant total des inscriptions])

Frais moyen d'inscription = DIVIDE([Montant total des inscriptions],[Nb Inscriptions])

Chiffre d'affaires théorique = [Montant total des inscriptions]

Montant moyen payé par apprenant = DIVIDE([Montant total payé],[Nb Apprenants])
```

## Finances (Résultats)

```dax
Dépenses totale = SUM(FactDepenses[MontantDepense])

Solde financier = [Montant total payé]-[Dépenses totale]

Taux de Marge = DIVIDE([Solde financier],[Montant total payé])

Dépenses moyenne par session = DIVIDE([Dépenses totale],[Nb Sessions])
```

## Budget

```dax
Budget Total = SUM(FactBudget[BudgetPrevu])

Écart budgétaire = [Budget Total]-(SUM(FactBudget[BudgetExecute]))

Taux d'exécution bugetaire = DIVIDE(SUM(FactBudget[BudgetExecute]),[Budget Total])

Budget Exécuté = SUM(FactBudget[BudgetExecute])
```

## Pédagogie

```dax
Note Moyenne = AVERAGE(FactNotes[NoteSur20])

Score Final Moyen = AVERAGE(FactEvaluations[ScoreFinal])

Nb de réussites = CALCULATE(COUNTROWS(FactEvaluations),FactEvaluations[StatutFinal]="Réussi")

Nb de Certifiés = CALCULATE(COUNTROWS(FactCertifications),FactCertifications[CertificationObtenue]="Oui")

Taux de réussite = DIVIDE([Nb de réussites],COUNTROWS(FactEvaluations))

Taux de Certifications = DIVIDE([Nb de Certifiés],[Nb Inscriptions Confirmées])
```

## Satisfaction

```dax
Satisfaction Moyenne = AVERAGE(FactSatisfaction[ScoreSatisfaction])

Nb de recommandations = CALCULATE(COUNTROWS(FactSatisfaction),FactSatisfaction[Recommanderait]="Oui")

Taux de recommandations = DIVIDE([Nb de recommandations],COUNTROWS(FactSatisfaction))
```

## Assiduité

```dax
Nb de Presence = CALCULATE(COUNTROWS(FactAssiduite),FactAssiduite[StatutPresence]="Présent")

Nb de Retards = CALCULATE(COUNTROWS(FactAssiduite),FactAssiduite[StatutPresence]="Retard")

Taux de Présence = DIVIDE([Nb de Presence],COUNTROWS(FactAssiduite))
```

## Placement

```dax
Nb d'apprenants placés = CALCULATE(DISTINCTCOUNT(FactPlacement[ApprenantID]),FactPlacement[StatutPlacement]IN {"Placé", "Stage", "Promotion interne"})

Taux de Placement = DIVIDE([Nb d'apprenants placés], DISTINCTCOUNT(FactPlacement[ApprenantID]))

Salaire mensuel moyen estimé = AVERAGE(FactPlacement[SalaireMensuelEstime])
```

## Marketing

```dax
Nb de Prospects Inscrits = CALCULATE(COUNTROWS(FactProspects), FactProspects[StatutProspect]="Inscrit")

Nb de Prospects = COUNTROWS(FactProspects)

Taux de conversion des prospect = DIVIDE([Nb de Prospects Inscrits], [Nb de Prospects])

Coût total des campagnes = SUM(FactCampagnesMarketing[BudgetCampagne])

Coût moyen par prospect = DIVIDE([Coût total des campagnes], [Nb de Prospects])
```

## Réclamation

```dax
Nb de Réclamation = COUNTROWS(FactReclamations)

Nb de réclamations critiques = CALCULATE(COUNTROWS(FactReclamations), FactReclamations[Priorite]="Haute")

Taux de réclamations critiques = DIVIDE([Nb de réclamations critiques], [Nb de Réclamation])
```

## Time Intelligence du CA

```dax
CA de l'année précédente = CALCULATE([Montant total payé], SAMEPERIODLASTYEAR(DimDate[Date]))

Variation annuelle du CA = [Montant total payé] - [CA de l'année précédente]

Taux d'évolution du chiffre d'affaires = DIVIDE([Variation annuelle du CA], [CA de l'année précédente])
```