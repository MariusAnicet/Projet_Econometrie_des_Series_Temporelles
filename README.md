# Effets de la migration sur la croissance économique au Gabon (2000-2022)

Projet d'économétrie (Problématique 2) : étude, à l'aide d'un modèle ARDL, de la relation entre
la migration nette et le PIB par habitant au Gabon sur la période 2000-2022.

**Auteurs** : Marius YABOYA

## Données
Séries annuelles issues de la Banque mondiale (package R `WDI`) : PIB par habitant, taux de chômage,
taux de migration nette (pour 1000 habitants), taux de croissance démographique, population active.
Base consolidée : [`data/Donnees.Gabon.xlsx`](data/Donnees.Gabon.xlsx).

## Méthodologie
Stationnarité (ADF / PP / KPSS, `urca`, `tseries`), ruptures structurelles (`strucchange`),
choix de l'ordre optimal, estimation ARDL et test de cointégration aux bornes (Pesaran),
relations de court et long terme, tests de diagnostic (`FinTS`, `nortest`) et prévisions.

## Structure
```
.
├── analysis/   Script R Markdown de l'analyse (Problematique_2.Rmd)
├── data/       Données (xlsx / txt)
├── figures/    Graphiques et sorties numérotés
├── report/     Rapport final (pdf / docx)
└── docs/       Bibliographie
```

## Reproduire l'analyse
```r
install.packages(c("WDI","openxlsx","readxl","tseries","strucchange","urca","ARDL","FinTS","nortest","dLagM"))
```
Ouvrir `analysis/Problematique_2.Rmd` dans RStudio et l'exécuter (les chemins sont relatifs au dossier `analysis/`).
