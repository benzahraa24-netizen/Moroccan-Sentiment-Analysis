# 🇲🇦 Analyse de Sentiments des Avis Produits (Contexte E-commerce)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Spaces-FFD21E)
![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-yellow)





---

## 📑 Table des Matières
1. [Contexte et Problématique](#-contexte-et-problématique)
2. [Jeu de Données](#-jeu-de-données)
3. [Architecture et Modélisation](#-architecture-et-modélisation)
4. [Résultats et Comparaison](#-résultats-et-comparaison)
5. [Interface et Déploiement](#-interface-et-déploiement)
6. [Installation et Utilisation Locale](#-installation-et-utilisation-locale)
7. [Perspectives d'Évolution](#-perspectives-dévolution)

---

## 🎯 Contexte et Problématique

Avec l'explosion des plateformes e-commerce, les entreprises accumulent une quantité massive d'avis clients. Ces données textuelles (non structurées et très variées) rendent l'analyse manuelle non seulement lente, mais humainement impossible à grande échelle.

**Notre objectif** est d'apporter une solution d'Intelligence Artificielle capable de :
1. Analyser automatiquement les avis textuels laissés par les clients.
2. Identifier et classer le sentiment exprimé en trois catégories : **Positif, Négatif ou Neutre**.
3. Comparer scientifiquement les approches traditionnelles de Machine Learning avec les modèles de Deep Learning récents (Transformers).

---

## 📊 Jeu de Données (Dataset)

Le pipeline a été entraîné et évalué sur un jeu de données réel issu du e-commerce.

* **Source de données :** Dataset **Amazon Reviews (Français)** récupéré via le Hub Hugging Face.
* **Nature des données :** Commentaires textuels réels laissés par des acheteurs.
* **Prétraitement & Annotation :** Les notes (étoiles) attribuées par les utilisateurs ont été converties en classes de sentiments pour permettre un apprentissage supervisé (ex: 1-2 = Négatif, 3 = Neutre, 4-5 = Positif).

---

## 🧠 Architecture et Modélisation

Nous avons développé et comparé deux approches d'analyse de texte (NLP) pour évaluer l'évolution des performances :

### 1. Le Modèle Classique (Baseline)
Cette approche représente les techniques statistiques traditionnelles en NLP.
* **Prétraitement :** Nettoyage du texte, suppression des stopwords, lemmatisation.
* **Vectorisation :** **TF-IDF** (Term Frequency-Inverse Document Frequency) pour transformer le texte en matrices numériques.
* **Algorithme de Classification :** **Régression Logistique** (`Scikit-Learn`).
* *Avantages :* Modèle très léger, rapide à entraîner, et dont les décisions sont facilement interprétables.

### 2. Le Modèle Avancé (Deep Learning / Transformer)
Cette approche représente l'état de l'art actuel en intelligence artificielle.
* **Modèle de base :** **CamemBERT**, un modèle linguistique pré-entraîné sur de vastes corpus de textes en français.
* **Méthode :** **Fine-Tuning** (Raffinage) du modèle à l'aide de `PyTorch` et `Transformers` spécifiquement sur notre tâche d'analyse d'avis produits.
* *Avantages :* Compréhension profonde du contexte, détection du sarcasme, et gestion des doubles négations.

---

## 🏆 Résultats et Comparaison

Le passage d'un modèle statistique classique à une architecture Transformer a permis un gain significatif de performance de **+8 points**, prouvant la supériorité de CamemBERT pour saisir les nuances du langage.

| Modèle | Précision (Accuracy) | Observation |
| :--- | :--- | :--- |
| **Régression Logistique (Baseline)** | 72% | Bonne performance de base, mais peine sur les phrases longues ou nuancées. |
| **CamemBERT (Fine-Tuned)** | **80%** | Excellente capacité de généralisation et compréhension globale du contexte. |

---

## 🚀 Interface et Déploiement



Pour rendre ce modèle accessible aux utilisateurs finaux (ex: managers e-commerce), nous avons développé une application front-end avec **Streamlit** déployée sur **Hugging Face Spaces**.

L'application propose deux modes d'utilisation distincts :

1. ⚡ **Mode 1 : Temps Réel (Inférence Unique)**
   * **Cas d'usage :** Tester instantanément un avis spécifique.
   * **Fonctionnement :** L'utilisateur tape une phrase, le modèle l'analyse en direct et renvoie le sentiment prédit accompagné d'un score de confiance (probabilité).

2. 📁 **Mode 2 : Traitement Batch (Fichier CSV)**
   * **Cas d'usage :** Analyse de grands volumes de données pour la Business Intelligence.
   * **Fonctionnement :** L'utilisateur importe un fichier CSV contenant des centaines d'avis. Le système annote automatiquement chaque ligne avec le sentiment correspondant et génère un fichier téléchargeable.

---

## 💻 Installation et Utilisation Locale

Si vous souhaitez exécuter ce projet sur votre propre machine, suivez ces étapes :

### 1. Cloner le dépôt
```bash
git clone [https://github.com/VOTRE_PSEUDO/Moroccan-Sentiment-Analysis.git](https://github.com/VOTRE_PSEUDO/Moroccan-Sentiment-Analysis.git)
cd Moroccan-Sentiment-Analysis