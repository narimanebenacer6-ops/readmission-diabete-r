# Prédire la réadmission des patients diabétiques à l'hôpital

Projet universitaire en équipe de 3, Master 2 IMSD, Université de Lorraine (2025).
Réalisé par **Ferroudja Arkat, Sanae Oudaoud et Narimane Benacer**.

## Contexte

Une réadmission à l'hôpital peu après une sortie coûte cher et signale souvent un suivi insuffisant. L'objectif était de prédire quels patients diabétiques risquent d'être réadmis, pour mieux cibler leur suivi.

## Données

- Source : *Diabetes 130-US hospitals for years 1999-2008*, UCI Machine Learning Repository : https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008
- **101 766 séjours** hospitaliers, 50 variables : profil du patient, hospitalisation, examens, traitements, historique médical.
- Cible : `readmitted`, ramenée à une variable binaire (0 = non réadmis, 1 = réadmis, quel que soit le délai).

## Démarche (en R)

1. **Préparation** : suppression des variables très incomplètes (`weight`, `payer_code`, `medical_specialty`), encodage des variables catégorielles, création de la cible binaire.

   ![Valeurs manquantes par colonne](fig_valeurs_manquantes.png)
2. **Découpage** : 70 % pour l'entraînement, 30 % pour le test.
3. **Comparaison de 8 approches** :
   - régression logistique complète ;
   - sélection de variables Forward et Backward ;
   - pénalisation LASSO et Elastic Net (11 valeurs de α) ;
   - réduction de dimension PCA et PLS ;
   - Random Forest.
   ![Validation croisée du LASSO](fig_lasso_validation_croisee.png)

   *Choix de la pénalité du LASSO par validation croisée : l'erreur se stabilise au-delà d'environ 70 variables.*

4. **Évaluation** sur le jeu de test : matrices de confusion et **sensibilité** (part des patients réellement réadmis que le modèle détecte).

## Résultats

| Modèle | Sensibilité |
|---|---|
| Régression logistique complète | 47,5 % |
| Forward / Backward (23 variables) | 47,5 % |
| LASSO | 46,9 % |
| PLS (2 composantes) | 46,3 % |
| PCA (58 composantes) | 34,8 % |
| **Random Forest** | **51,4 %** |

Le **Random Forest** est le modèle le plus équilibré.

![Importance des variables du Random Forest](fig_importance_random_forest.png)
 Les variables les plus importantes sont le **nombre d'hospitalisations et de passages aux urgences passés**, le **nombre de diagnostics** et la **durée du séjour** : l'historique du patient et la complexité de son état comptent plus que le reste.

## Limites et regard critique

- **Elastic Net** : le rapport indique une sensibilité d'environ 93 % pour toutes les valeurs de α. Or, avec α = 1, l'Elastic Net est un LASSO, qui détectait 46,9 % des réadmissions. Cet écart suggère que la sensibilité a été calculée sur l'autre classe (dans `caret`, la classe positive par défaut est la première modalité, ici « 0 »). Ce résultat est donc à revérifier avant d'être utilisé.
- **Mode de sortie** : parmi les variables les plus importantes figurent certains modes de sortie (`discharge_disposition_id` 11, 13 et 14). Dans ce jeu de données, ils correspondent notamment aux patients décédés ou orientés en soins palliatifs, qui ne peuvent pas être réadmis. Il faudrait retirer ces séjours pour que le modèle apprenne de vrais signaux de risque.
- Le seuil de décision est fixé à 0,5. Comme les réadmissions sont minoritaires, un seuil plus bas ou un rééquilibrage des classes améliorerait sans doute la détection.
- La sensibilité seule ne suffit pas : il faudrait aussi suivre la spécificité et l'AUC pour juger le nombre de fausses alertes.

## Outils

R · glmnet · randomForest · caret · plsRglm

## Contact

Narimane Benacer, Data Analyst / Business Analyst
LinkedIn : https://www.linkedin.com/in/narimane-benacer-57626533a
Portfolio : https://narimanebenacer6-ops.github.io
