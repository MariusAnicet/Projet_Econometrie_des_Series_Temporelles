# Effets de la migration nette sur la croissance économique du Gabon (2000-2022)

*Gabon's growth 2000-2022: does net migration improve it? A time-series insight*

**Auteurs** : Yaboya Anicet Marius
**Cadre** : cours d'Économétrie des séries temporelles, ISSEA (CEMAC), mai 2025

---

## Résumé

Le Gabon est un pôle d'attraction migratoire en Afrique centrale : les étrangers y représentent entre 15 et 20 % de la population (OIT, 2020). Ce projet cherche à savoir si cette migration a amélioré la richesse du pays. Il estime pour cela un modèle ARDL sur des données annuelles de la Banque mondiale (2000-2022).

Les résultats indiquent une relation de long terme entre les variables. À court terme, la migration nette augmente le PIB par habitant, la croissance démographique le dilue, et la baisse du chômage le soutient. À long terme, la migration nette soutient durablement le PIB par habitant, tandis que le chômage n'a pas d'effet significatif.

## 1. Contexte et problématique

La migration est un phénomène socio-économique majeur pour le développement des pays. Selon la Banque mondiale (2022), les migrations interafricaines concernent près de 14 millions de personnes. Le Gabon est un pays à revenu intermédiaire, riche en pétrole et en bois. Il attire des travailleurs étrangers, surtout des pays voisins, pour le BTP, les services et les industries extractives.

L'effet réel de cette migration sur la croissance nationale reste mal documenté. Le débat public oscille entre deux positions :

- une migration bénéfique, par l'apport de capital humain et de consommation ;
- des craintes d'effets négatifs sur l'emploi local et sur les infrastructures.

**Question centrale** : dans quelle mesure le phénomène migratoire a-t-il influencé la richesse gabonaise entre 2000 et 2022 ?

## 2. Objectifs

**Objectif général** : évaluer l'impact de la migration nette sur la croissance économique gabonaise entre 2000 et 2022.

**Objectifs spécifiques :**

1. Décrire les tendances du PIB par habitant, du taux de croissance démographique, du taux de chômage et du taux de migration nette.
2. Étudier la stabilité des propriétés statistiques de ces variables sur la période.
3. Formuler et valider un modèle économétrique qui rende compte des effets migratoires.
4. Produire des prévisions à partir du modèle validé.

## 3. Cadre théorique et empirique

**Théorie.**
- Solow (1956) : la croissance du facteur travail, migration comprise, influence le revenu par tête.
- Lewis (1954) et Harris-Todaro (1970) : la migration réalloue la main-d'œuvre et soutient la productivité.
- Rapoport et Docquier (2005) : les envois de fonds des migrants sont un levier de développement.

**Empirique.**
- Kerr et Kerr (1995), panel OCDE : gain de 0,3 à 0,5 % de PIB par habitant par point migratoire.
- Ortega et Peri (2009), panel VAR sur 16 pays de l'OCDE : gain de 0,4 à 0,6 % à moyen terme.
- Ahouré, Kouassi et N'Diaye (2023), Afrique subsaharienne dont le Gabon : effet de +0,25 à +0,30 %, tempéré par la qualité institutionnelle.
- Kwara et Abdullahi (2024), Nigeria, ARDL : conclusion comparable.

## 4. Données

Séries annuelles 2000-2022 (23 observations) issues de la Banque mondiale (package R `WDI`), dans [`data/Donnees.Gabon.xlsx`](../data/Donnees.Gabon.xlsx).

| Variable | Définition | Unité |
|---|---|---|
| `log(Pib.hab)` | Logarithme du PIB par habitant (variable dépendante) | $ courants |
| `Tx.Chom` | Taux de chômage | % |
| `Tx.CD` | Taux de croissance démographique | % annuel |
| `Tx.Migran` | Taux de migration nette (migration nette / population × 1000) | pour 1000 habitants |

Le passage au logarithme comprime les grandes valeurs du PIB par habitant et atténue sa variabilité.

## 5. Méthodologie

L'analyse est réalisée sous R, dans [`analysis/Problematique_2.Rmd`](../analysis/Problematique_2.Rmd).

1. **Description** des chroniques et lissage par moyennes mobiles d'ordre 5.
2. **Stabilité structurelle** par le test OLS-CUSUM (`strucchange`). Les 4 séries restent dans les bornes, avec des p-values de 0,24 (log PIB/hab.), 0,33 (chômage), 0,199 (croissance démographique) et 0,18 (migration). Aucune rupture n'est détectée à 5 %.
3. **Ordre d'intégration** par les tests ADF, Phillips-Perron et KPSS (`urca`, `tseries`).
   - `Tx.CD` et `Tx.Migran` sont I(0).
   - `log(Pib.hab)` et `Tx.Chom` sont I(1).
   - Les séries sont donc intégrées à des ordres différents, mais aucune n'est I(2). Cela justifie un modèle ARDL.
4. **Sélection de l'ordre ARDL** par le critère d'Akaike, avec 3 retards maximum par souci de parcimonie. Le modèle retenu est **ARDL(2,3,3,2)**.
5. **Validation des résidus** : nullité de l'espérance (Student, Wilcoxon), absence d'hétéroscédasticité (ARCH), indépendance (Box-Pierce, Ljung-Box), normalité (Lilliefors, Jarque-Bera, Shapiro-Wilk) et stabilité (CUSUM). Toutes les hypothèses sont vérifiées.
6. **Cointégration** par le test aux bornes de Pesaran, Shin et Smith (2001).
7. **Estimation** de la dynamique de court terme (modèle à correction d'erreur) et de long terme (multiplicateurs).
8. **Prévision** à partir du modèle validé.

## 6. Principaux résultats

**Cointégration.** La statistique de Pesaran est de 5,18, supérieure à la borne I(1) de 3,63. Cela indique une relation de long terme, que les auteurs jugent établie « avec peu d'évidence » à 5 %.

**Ajustement.** Le terme de correction d'erreur est de -1,38. Il est négatif et significatif. Selon les auteurs, tout écart à l'équilibre est résorbé en un an. Une valeur inférieure à -1 peut aussi traduire des oscillations.

**Court terme :**

| Variable | Effet |
|---|---|
| Migration nette | +0,8 point immédiatement, +0,34 point un an plus tard, puis -0,98 point deux ans plus tard (coûts d'intégration, saturation des infrastructures) |
| Chômage | Pas d'effet instantané significatif ; une baisse d'un point donne +0,29 point après un an et +0,26 point après deux ans |
| Croissance démographique | Effet de dilution : -16,32 point immédiatement, partiellement rattrapé l'année suivante (+9,66 point) |

**Long terme :**
- La migration nette soutient durablement le PIB par habitant (+0,55 point).
- La croissance démographique réduit durablement le PIB par habitant.
- Le chômage n'a pas d'effet significatif à l'équilibre, ce que les auteurs rattachent au poids de l'économie informelle.

**Prévision.** Le modèle suit de près la série réelle du PIB par habitant : croissance rapide de 2003 à 2010, choc pétrolier de 2014 à 2016, reprise récente. Les écarts sont mineurs, aux points de retournement.

## 7. Conclusion et recommandations

L'arrivée de migrants a un effet structurellement positif sur le PIB par habitant gabonais, alors que la croissance démographique autochtone le dilue durablement. Les variations du chômage n'ont pas d'effet instantané significatif.

**Recommandations :**
- déployer des programmes d'accueil (formation professionnelle, langue, reconnaissance des diplômes) pour prolonger l'effet positif de la migration ;
- planifier la dynamique démographique ;
- stimuler le marché du travail local, diversifier et moderniser l'économie.

## 8. Limites

- L'étude omet des variables explicatives potentielles, notamment les envois de fonds des migrants.
- L'échantillon est court (23 observations pour un modèle d'une quinzaine de paramètres), ce qui limite la robustesse des estimations.
- Les tests de racine unitaire donnent parfois des résultats contradictoires (ADF et PP divergent pour `Tx.Chom`, `Tx.CD` et `Tx.Migran`, KPSS tranche).

## 9. Références principales

- Ahouré, M., Kouassi, S. et N'Diaye, A. (2023). *Remittances, Institutions and Growth in Sub-Saharan Africa*. Journal of Economics & Finance.
- Bucci, A., Dovis, M. et Peri, G. (2019). *Dilution Effects, Population Growth and Economic Growth under Human Capital Accumulation and Endogenous Technological Change*.
- Harris, J. R. et Todaro, M. P. (1970). *Migration, Unemployment and Development: A Two-Sector Analysis*. American Economic Review, 60(1), 126-142.
- Kwara, M. A. et Abdullahi, A. (2024). *Nigerian Economic Growth: Does Net Migration Improve It? Evidence from the ARDL Modelling Technique*. UJED Journal of Economics and Development, 1(1), 63-78.
- Lewis, W. A. (1954). *Economic Development with Unlimited Supplies of Labour*. The Manchester School, 22(2), 139-191.
- Ortega, F. et Peri, G. (2009). *The Causes and Effects of International Migrations: Evidence from OECD Countries 1980-2005*. IZA Discussion Paper.
- Rapoport, H. et Docquier, F. (2005). *The Economics of Migrants' Remittances*. Handbook of the Economics of Giving, Altruism and Reciprocity, vol. 2, 1135-1198.
- Solow, R. M. (1956). *A Contribution to the Theory of Economic Growth*. Quarterly Journal of Economics, 70(1), 65-94.
