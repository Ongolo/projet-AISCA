# 🔄 Churn Segmentation API

API FastAPI de prédiction de churn et segmentation client, développée de A à Z — de la modélisation au déploiement.

---

## 📌 Description

Ce projet propose une API REST capable de :
- **Prédire la probabilité de churn** d'un client (oui/non + score de probabilité)
- **Segmenter les clients** par profil de risque grâce à un clustering K-Means
- Exposer des endpoints documentés via **Swagger UI**

Dataset utilisé : [Telco Customer Churn (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## 🛠️ Stack technique

| Composant | Technologie |
|---|---|
| API | FastAPI |
| ML - Prédiction | Scikit-learn (Random Forest / Logistic Regression) |
| ML - Segmentation | K-Means (Scikit-learn) |
| Sérialisation | Joblib |
| Documentation | Swagger UI (intégré FastAPI) |
| Langage | Python 3.10+ |

---

## 📁 Structure du projet

```
churn-segmentation-api/
│
├── app/
│   ├── main.py              # Point d'entrée FastAPI
│   ├── model/
│   │   ├── churn_model.pkl  # Modèle de prédiction sérialisé
│   │   └── kmeans_model.pkl # Modèle de segmentation sérialisé
│   ├── schemas.py           # Schémas Pydantic (input/output)
│   └── predict.py           # Logique de prédiction
│
├── notebooks/
│   └── training.ipynb       # Entraînement et évaluation des modèles
│
├── requirements.txt
└── README.md
```

---

## 🚀 Installation & Lancement

```bash
# Cloner le repo
git clone https://github.com/Ongolo/churn-segmentation-api.git
cd churn-segmentation-api

# Installer les dépendances
pip install -r requirements.txt

# Lancer l'API
uvicorn app.main:app --reload
```

L'API sera disponible sur `http://localhost:8000`
Documentation Swagger : `http://localhost:8000/docs`

---

## 📬 Exemple de requête

**POST** `/predict`

```json
{
  "tenure": 12,
  "MonthlyCharges": 65.5,
  "TotalCharges": 786.0,
  "Contract": "Month-to-month",
  "PaymentMethod": "Electronic check",
  "InternetService": "Fiber optic"
}
```

**Réponse :**

```json
{
  "churn_probability": 0.73,
  "decision": "yes",
  "segment": "High Risk"
}
```

---

## 📊 Performance du modèle

| Métrique | Score |
|---|---|
| Accuracy | ~82% |
| ROC-AUC | ~0.85 |
| Précision (churn=1) | ~0.79 |

---

## 👤 Auteur

**Yannick Ongolo** — Étudiant en Master Data Engineering & IA @ EFREI Paris  
[LinkedIn](https://www.linkedin.com/in/yvan-yannick-ongolo) | [GitHub](https://github.com/Ongolo)# projet-AISCA
