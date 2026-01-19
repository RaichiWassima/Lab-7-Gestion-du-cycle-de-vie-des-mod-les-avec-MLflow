# MLOps Lab — Gestion du cycle de vie des modèles avec MLflow

Ce projet met en œuvre un pipeline MLOps complet autour du cycle de vie d'un modèle de churn en utilisant **MLflow Tracking**, **MLflow Model Registry** et une **API FastAPI** pour le service d’inférence.

---

## Objectifs du Lab

- Gérer l’**entraînement**, l’**évaluation** et le **versionnement** d’un modèle de Machine Learning.
- Enregistrer automatiquement **paramètres**, **métriques** et **artefacts** via MLflow.
- Utiliser le **Model Registry** pour la **promotion** et le **rollback** des modèles.
- Servir la version **active** du modèle au travers d’une **API FastAPI**.
- Illustrer des bonnes pratiques MLOps : traçabilité, reproductibilité, gouvernance des modèles.

---

## Structure du projet

```text
mlops-lab-01/
 ├── src/
 │   ├── train.py           # Entraînement + logging MLflow + Model Registry
 │   ├── promote.py         # Promotion de la dernière version vers l’alias "production"
 │   ├── rollback.py        # Rollback vers une version antérieure
 │   ├── api.py             # API FastAPI qui charge le modèle actif depuis MLflow
 ├── data/
 │   └── processed.csv      # Données prétraitées utilisées pour l’entraînement
 ├── mlflow/                # Artefacts + base SQLite de MLflow (non versionné)
 ├── models/                # Modèles locaux (non versionné)
 ├── logs/                  # Logs de prédiction (non versionné)
 ├── requirements.txt
 ├── README.md
 └── .gitignore
