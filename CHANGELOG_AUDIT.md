# Journal des améliorations — audit PFE

Cette version conserve l'architecture et le pipeline général du projet, avec les améliorations validées après audit.

## Changements principaux

- README restructuré : contexte, problématique, objectifs, pipeline, données, métriques, limites et résultats de référence.
- Code `src/` reformatté, documenté et rendu plus lisible.
- Ajout d'une baseline `DummyClassifier`.
- Ajout des métriques PR-AUC et MCC.
- Ajout de matrices de confusion normalisées et courbes Precision-Recall.
- Conservation de l'imputation et de la standardisation à l'intérieur des pipelines scikit-learn.
- Sécurisation du calcul de Larson et documentation de la conversion mg/L → meq/L.
- Ajout de tests unitaires pour les fonctions chimiques (`6 tests`).
- Interprétabilité améliorée par permutation importance et support SHAP pour les modèles compatibles.
- Notebooks réorganisés selon : objectif → méthode → code → résultat → interprétation → conclusion.
- Agressivité séparée en deux expériences :
  - A : avec `Cl`, `SO4`, `HCO3` ;
  - B : sans `Cl`, `SO4`, `HCO3`.
- Notebook de synthèse adapté pour comparer potabilité, agressivité A et agressivité B.
- Langelier reste volontairement non calculé en l'absence de température documentée.
- Les datasets publics ne sont pas présentés comme des données directes de la station d'Al Hoceima.

## Validation technique

- `pytest -q` : **6 tests réussis**.
- Les 5 notebooks ont été exécutés de bout en bout sans erreur.
- Les figures, tableaux CSV et modèles sérialisés ont été générés.


## Correction méthodologique finale

- Sélection du meilleur modèle uniquement par validation croisée sur le train.
- Jeu de test réservé à une évaluation finale indépendante.
- Application de cette règle au notebook 03 et aux expériences A/B du notebook 04.
- Notebook 05 modifié pour synthétiser uniquement les modèles déjà sélectionnés par CV, sans re-sélection sur le test.
