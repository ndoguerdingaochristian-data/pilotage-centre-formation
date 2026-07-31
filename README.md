<!--
====================================================================
 README - pilotage-centre-formation  (STAT-LEADER'S)
 Rédigé à partir du projet réel : modèle, mesures et captures.
 À faire avant publication :
  - déposer vos 6 captures dans assets/screenshots/ avec les noms
    indiqués (synthese.png, commercial.png, ... )
  - déposer le fichier .pbix dans src/
====================================================================
-->

<h1 align="center">Tableau de bord Power BI d'un réseau de centres de formation</h1>

<p align="center"><b>Six pages décisionnelles construites à partir de dix sources de données, pour suivre l'activité commerciale, pédagogique, financière et la satisfaction d'un réseau de centres de formation.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-C75B12?style=for-the-badge&logo=powerbi&logoColor=white" alt="Power BI" />
  <img src="https://img.shields.io/badge/Power_Query-C75B12?style=for-the-badge" alt="Power Query" />
  <img src="https://img.shields.io/badge/DAX-0F1E2E?style=for-the-badge" alt="DAX" />
</p>

<p align="center">
  <a href="./src/stat-leaders.pbix"><img src="https://img.shields.io/badge/T%C3%A9l%C3%A9charger_le_rapport_(.pbix)-C75B12?style=for-the-badge&logo=powerbi&logoColor=white" alt="Télécharger le rapport pbix" /></a>
</p>

<p align="center">
  <a href="#en-bref">En bref</a> ·
  <a href="#apercu">Aperçu</a> ·
  <a href="#les-donnees">Données</a> ·
  <a href="#le-modele">Modèle</a> ·
  <a href="#les-mesures">Mesures</a> ·
  <a href="#les-resultats">Résultats</a> ·
  <a href="#reproduire">Reproduire</a>
</p>

---

## En bref

> [!NOTE]
> **Résumé exécutif.**
> - **Objectif** : donner à la direction d'un réseau de centres de formation une vue unique sur son activité, de l'inscription à l'insertion professionnelle.
> - **Ce que j'ai fait** : ingestion de dix sources hétérogènes (Excel, CSV, JSON, TSV, XML), modélisation en étoile (10 dimensions, 14 tables de faits, 2 tables de pont), 48 mesures DAX, et un rapport de six pages.
> - **Volumétrie** : 650 apprenants, 920 inscriptions, 121 M XAF encaissés, 8 programmes.
> - **Outils** : `Power BI` · `Power Query` · `DAX`

> [!IMPORTANT]
> Projet de démonstration réalisé sur un jeu de données **pédagogique et fictif** (STAT-LEADER'S). Aucune donnée personnelle ou d'entreprise réelle n'est exposée. L'objectif est de démontrer la maîtrise complète de la chaîne Business Intelligence.

## Apercu

<div align="center">
  <img src="./assets/screenshots/synthese.png" alt="Page de synthèse nationale" width="85%" />
  <br/><sub>Page 1 : Synthèse nationale, les indicateurs clés en un coup d'oeil</sub>
</div>

<details>
<summary>Voir les cinq autres pages</summary>

<br/>

<div align="center">
  <img src="./assets/screenshots/commercial.png" alt="Performance commerciale" width="85%" />
  <br/><sub>Page 2 : Performance commerciale (inscriptions, encaissements, recouvrement)</sub>
  <br/><br/>
  <img src="./assets/screenshots/pedagogique.png" alt="Performance pédagogique" width="85%" />
  <br/><sub>Page 3 : Performance pédagogique (notes, réussite, certification, assiduité)</sub>
  <br/><br/>
  <img src="./assets/screenshots/finance.png" alt="Finance" width="85%" />
  <br/><sub>Page 4 : Finance (dépenses, budget, marge, exécution budgétaire)</sub>
  <br/><br/>
  <img src="./assets/screenshots/marketing.png" alt="Marketing" width="85%" />
  <br/><sub>Page 5 : Marketing (prospects, conversion, campagnes, canaux)</sub>
  <br/><br/>
  <img src="./assets/screenshots/satisfaction.png" alt="Satisfaction et insertion" width="85%" />
  <br/><sub>Page 6 : Satisfaction et insertion professionnelle (satisfaction, réclamations, placement)</sub>
</div>

</details>

---

## Le probleme

La direction d'un réseau national de centres de formation doit répondre à des questions qui touchent des métiers différents : combien d'apprenants et d'inscriptions, quel recouvrement financier, quelle réussite pédagogique, quelle satisfaction, quel retour sur les campagnes marketing, quelle insertion professionnelle. Ces réponses vivent dans des systèmes et des formats séparés (tableurs, exports, fichiers). Sans consolidation, la direction n'a jamais de vue d'ensemble cohérente et comparable entre centres.

## Le contexte

STAT-LEADER'S est un centre national de formation présent dans plusieurs villes du Cameroun (Yaoundé, Douala, Garoua, Maroua, Bertoua, Bamenda, Ngaoundéré, Bafoussam, Ebolowa). Il propose huit programmes (Python, Stata appliqué, Power BI, KoboCollect, Excel avancé, Analyse macroéconomique, Suivi-évaluation, Analyse d'enquêtes) et suit ses apprenants de la prospection jusqu'à l'insertion professionnelle. Les parties prenantes sont la direction générale, la coordination commerciale, la coordination pédagogique, le service financier et le marketing.

## Les objectifs

- Consolider dix sources hétérogènes en un modèle unique et fiable.
- Suivre les indicateurs clés de six domaines : activité, commercial, pédagogique, financier, marketing, satisfaction et insertion.
- Permettre l'analyse par centre, par région, par programme et par période.
- Fournir une lecture claire orientée décision pour chaque responsable.

## Les donnees

Le projet met volontairement en oeuvre une ingestion **multi-formats**, pour démontrer la maîtrise de Power Query sur des sources variées.

| Source | Format | Contenu | Lignes |
| :--- | :--- | :--- | ---: |
| Dimensions_STAT_LEADERS.xlsx | Excel | 10 tables de dimensions (Date, Région, Centre, Programme, Module, Formateur, Apprenant, Entreprise, Canal, Mode de paiement) | 905 à 5 |
| 12 fichiers Fact | CSV | Inscriptions, paiements, sessions, assiduité, notes, évaluations, satisfaction, certifications, placement, dépenses, budget, réclamations | jusqu'à 2 967 |
| Prospects, Campagnes marketing | JSON | Entonnoir de prospection et campagnes | 1 500 et 180 |
| Ponts programme-module, formateur-module | TSV | Relations plusieurs à plusieurs | 33 et 138 |
| Paramètres objectifs | XML | Cibles et seuils | 270 |

Le détail de chaque champ figure dans [`00_Documentation/01_Dictionnaire_des_donnees.csv`](./00_Documentation/01_Dictionnaire_des_donnees.csv), et la liste complète des tables dans [`00_Documentation/00_Liste_des_tables.csv`](./00_Documentation/00_Liste_des_tables.csv).

## Le modele

Le modèle suit un **schéma en étoile** organisé autour d'une table de faits centrale, `FactInscriptions`, qui relie l'ensemble du parcours de l'apprenant.

- **10 dimensions** partagées (dont `DimDate`, marquée comme table de dates pour la time intelligence).
- **14 tables de faits** reliées aux dimensions et, pour la plupart, à `FactInscriptions` par la clé `InscriptionID`.
- **2 tables de pont** pour gérer les relations plusieurs à plusieurs (programme-module et formateur-module).
- Environ **58 relations** relient l'ensemble, en cardinalité un à plusieurs, du côté dimension vers le côté fait.
- Plusieurs relations secondaires sont **volontairement inactives** et activées à la demande par `USERELATIONSHIP` (par exemple pour la mesure `Nb Sessions par programme`), afin d'éviter les ambiguïtés de filtrage.

La liste des tables figure dans [`00_Documentation/00_Liste_des_tables.csv`](./00_Documentation/00_Liste_des_tables.csv) et le détail des champs dans [`00_Documentation/01_Dictionnaire_des_donnees.csv`](./00_Documentation/01_Dictionnaire_des_donnees.csv).

## Les mesures

**48 mesures DAX** couvrent les six domaines du tableau de bord. Quelques exemples par thème :

- **Activité** : Nb apprenants, Nb inscriptions, Nb inscriptions confirmées, Nb sessions.
- **Commercial et financier** : Montant total payé, Reste à recouvrer, Taux de recouvrement, Frais moyen d'inscription, Marge brute, Taux de marge, Taux d'exécution budgétaire.
- **Pédagogique** : Note moyenne, Taux de réussite, Taux de certification, Taux de présence.
- **Satisfaction et insertion** : Satisfaction moyenne, Taux de recommandation, Taux de réclamations critiques, Taux de placement.
- **Marketing** : Nb prospects, Taux de conversion des prospects, Coût moyen par prospect, Budget marketing total.
- **Time intelligence** : Chiffre d'affaires de l'année précédente, Variation annuelle, Taux d'évolution (via `SAMEPERIODLASTYEAR`).

**Exemples de formules réelles :**

```dax
Taux de recouvrement = DIVIDE([Montant total payé], [Montant total des inscriptions])

Nb Sessions par programme =
CALCULATE(
    COUNTROWS(FactSessionsFormation),
    USERELATIONSHIP(DimProgramme[ProgrammeID], FactSessionsFormation[ProgrammeID])
)

CA de l'année précédente =
CALCULATE([Montant total payé], SAMEPERIODLASTYEAR(DimDate[Date]))
```

Les **48 formules complètes**, regroupées par thème, figurent dans [`00_Documentation/mesures-dax.md`](./00_Documentation/mesures-dax.md).

## Les resultats

Le rapport se compose de six pages, chacune répondant à une question métier.

**Page 1, Synthèse nationale.** Sur ce jeu de données : 650 apprenants distincts, 920 inscriptions dont environ 79 % confirmées, 121 M XAF encaissés, 8 programmes actifs, et un taux de recouvrement de 74,76 %. L'activité se concentre sur les régions du Centre et du Littoral.

**Page 2, Performance commerciale.** 727 inscriptions confirmées, un reste à recouvrer de 40,7 M XAF, et un frais moyen d'inscription de 175,37 K XAF. La lecture met en évidence que les centres de Garoua et Maroua affichent les taux de recouvrement les plus faibles, ce qui en fait une cible de relance prioritaire pour la trésorerie.

**Page 3, Performance pédagogique.** Une note moyenne de 13,77 sur 20, un taux de réussite de 86,34 %, 657 certifiés pour un taux de certification de 90,37 %, et un taux de présence de 77,92 %. La majorité des notes se situe dans la tranche 12-16, et l'assiduité reste la principale marge de progression.

**Page 4, Finance.** Suivi des dépenses, du budget, de la marge brute et du taux d'exécution budgétaire par centre et par programme.

**Page 5, Marketing.** Analyse de l'entonnoir de prospection : nombre de prospects, taux de conversion, coût par prospect, et performance des canaux et des campagnes.

**Page 6, Satisfaction et insertion.** Satisfaction moyenne, taux de recommandation, réclamations critiques, et taux de placement professionnel des diplômés.

## Recommandations

Exemples de décisions que le tableau de bord permet d'appuyer :

- Lancer une relance de recouvrement ciblée sur Garoua et Maroua, qui concentrent le retard de paiement.
- Renforcer le suivi de l'assiduité, la présence à 77,9 % étant en retrait par rapport à la réussite.
- Réallouer le budget marketing vers les canaux au meilleur taux de conversion.

## Ce que le projet demontre

S'agissant d'un jeu de données pédagogique, la valeur du projet n'est pas un impact commercial réel mais la **démonstration d'une chaîne BI complète et professionnelle** :

- Ingestion et nettoyage de sources hétérogènes (Excel, CSV, JSON, TSV, XML) dans Power Query.
- Modélisation dimensionnelle robuste (schéma en étoile, gestion des relations plusieurs à plusieurs par tables de pont).
- Écriture de 48 mesures DAX, dont de la time intelligence.
- Conception d'un rapport multi-pages lisible et orienté décision, avec une note de lecture par page.

## Limites

- Les données sont synthétiques : les constats illustrent le fonctionnement du tableau de bord, ils ne reflètent pas une situation réelle.
- L'actualisation est manuelle dans la version Power BI Desktop.
- Le tableau de bord est descriptif, il ne comporte pas encore de composante prédictive.

## Perspectives

- Publier le rapport sur Power BI Service pour une actualisation planifiée.
- Ajouter une page de prévision (inscriptions et chiffre d'affaires).
- Décliner la même architecture sur un jeu de données réel.

## Lecons apprises

L'essentiel de la valeur en Business Intelligence se joue avant le premier visuel, dans l'ingestion multi-sources et la solidité du modèle. Un rapport de six pages n'est lisible que parce que les 10 dimensions, 14 faits et 2 ponts sont correctement reliés, et que les 48 mesures reposent sur des relations fiables.

## Outils

`Power BI Desktop` · `Power Query` · `DAX` · `Excel` · sources `CSV` `JSON` `TSV` `XML`

## Structure du depot

```
pilotage-centre-formation/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── assets/
│   └── screenshots/            # synthese, commercial, pedagogique, finance, marketing, satisfaction
├── 00_Documentation/           # liste des tables, dictionnaire des données, mesures DAX (formules réelles)
├── 01_Donnees_Excel/           # Dimensions_STAT_LEADERS.xlsx
├── 02_Donnees_CSV/             # 12 tables de faits
├── 03_Donnees_JSON/            # prospects, campagnes marketing
├── 04_Donnees_TSV/             # tables de pont
├── 05_Donnees_XML/             # paramètres et objectifs
└── src/
    └── stat-leaders.pbix       # le rapport Power BI
```

## Reproduire

Détail dans `00_Documentation/README_IMPORTATION.txt`. Étapes :

```text
1. Charger Dimensions_STAT_LEADERS.xlsx (dimensions)
2. Charger les CSV (02_Donnees_CSV), JSON (03), TSV (04), XML (05)
3. Vérifier les types (dates, montants, identifiants, textes)
4. Créer les relations du modèle (schéma en étoile autour de FactInscriptions)
5. Créer les 48 mesures (voir 00_Documentation/mesures-dax.md)
6. Construire les 6 pages du rapport
```

## References

- Jeu de données pédagogique STAT-LEADER'S (données synthétiques).
- Documentation Power BI : modélisation dimensionnelle, DAX, time intelligence.

---

## Contact

Ce projet illustre ma manière de travailler : partir de données hétérogènes, construire un modèle fiable, produire des indicateurs pertinents et transformer l'information en décisions exploitables.

Si vous souhaitez échanger sur le projet ou discuter d'une opportunité en Data Analytics ou Business Intelligence, n'hésitez pas à me contacter.

<p align="center">
  <a href="https://www.linkedin.com/in/ndoguerdingao-christian"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ndoguerdingaochristian@gmail.com"><img src="https://img.shields.io/badge/E--mail-C75B12?style=for-the-badge&logo=maildotru&logoColor=white" alt="E-mail" /></a>
  <a href="https://github.com/ndoguerdingaochristian-data"><img src="https://img.shields.io/badge/Portfolio-0F1E2E?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio" /></a>
</p>

<p align="center"><sub><b>Ndoguerdingao Christian</b></sub></p>
