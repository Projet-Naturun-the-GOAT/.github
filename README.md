# Naturun The Goat 🐐

Projet de deuxième année de Master MIAGE à l'Université Evry-Paris Saclay en Projet Applicatif/Architecture Orientée Services

## 📚 Sommaire
- [Présentation de l'équipe](#-présentation-de-léquipe--les-rôles-de-chacun)
- [Présentation du projet](#-présentation-du-projet)
- [Architecture du projet](#-architecture-du-projet)
- [Ambition finale](#-ambition-finale)
- [Règles de développement](#-règles-de-développement)
- [Installation & utilisation](#️-installation--utilisation)

## 🧩 Projet Naturun

### 👥 Présentation de l'équipe & les rôles de chacun

- Aymerick RAKOTOARIVONY : Lead Front
- Yohann FREMONT : Coordinateur Front
- Lilian MARIE-JOSEPH : DevOps Docker
- Davidson CHARLOT : Dev IA
- Nathan BAPIN : Lead Dev Back
- Quentin AYRAL : Coordinateur Back
- Idel SADI : Dev Full stack

### 🌀 Présentation du projet

Ce projet a pour but de créer une IA capable de réussir un labyrinthe avec le moins de coups possibles.
Un des objectifs est de réaliser plusieurs difficultés dans un premier temps puis de permettre d'y jouer de manière interactive.

### 🏗️ Architecture du projet

Le projet est divisé en deux repositories principaux :

#### 📘 [Frontend - Naturun_The_Goat_FRONT](https://github.com/Projet-Naturun-the-GOAT/Naturun_The_Goat_FRONT)
Le front-office de l'application, développé avec TypeScript.
- Interface utilisateur pour interagir avec les labyrinthes
- Visualisation de l'IA en action
- Gestion des différents niveaux de difficulté

#### 🔧 [Backend - Naturun_The_Goat_Back](https://github.com/Projet-Naturun-the-GOAT/Naturun_The_Goat_Back)
Le back-office de l'application, développé principalement avec Python.
- Logique de l'IA pour résoudre les labyrinthes
- API pour la communication avec le frontend
- Gestion des données et des algorithmes

### 🎯 Ambition finale

- Créer une IA performante capable de résoudre des labyrinthes optimalement.
- Apprendre à travailler en groupe et synchroniser le travail de deux équipes (Frontend et Backend).
- Accroître les connaissances dans des domaines nouveaux (Intelligence artificielle, TypeScript, Docker, gestion d'API).

### 🧱 Règles de développement

#### Gestion des issues

- Crée une issue pour chaque tâche / bug.
- Utilise les labels (bug, feature, enhancement, documentation, etc.).
- Lie chaque issue à une PR.

#### Nommage des branches

- `feature/<nom_fonctionnalité>` pour les nouvelles features.
- `fix/<nom_bug>` pour les corrections.
- `refactor/<nom>` pour les refactorisations.

#### Pull Requests

- Une PR = une fonctionnalité / un correctif.
- Vérifie que les tests passent avant soumission.
- Au moins 1 review approuvée avant merge (aide de GitHub Copilot).

#### Tests & couverture

- Tous les nouveaux modules doivent avoir des tests unitaires.
- Couverture minimale : 80%.

## ⚙️ Installation & utilisation

### Prérequis

- **Frontend** : Node.js version 20.18.0 recommandé
- **Backend** : Python 3.x
- Visual Studio Code (recommandé)
- Docker (en cours d'intégration)

### Installation complète

#### 1. Frontend

```bash
# Cloner le repository frontend
git clone https://github.com/Projet-Naturun-the-GOAT/Naturun_The_Goat_FRONT.git
cd Naturun_The_Goat_FRONT

# Installer les dépendances
npm install

# Lancer le projet
npm run dev
```

L'application frontend sera accessible à l'adresse http://localhost:3000/

#### 2. Backend

```bash
# Cloner le repository backend
git clone https://github.com/Projet-Naturun-the-GOAT/Naturun_The_Goat_Back.git
cd Naturun_The_Goat_Back

# Installer les dépendances
pip install -r requirements.txt

# Lancer le projet
python -m src.main
```

#### 3. Tests (Backend)

```bash
# Exécuter les tests avec couverture
coverage run -m pytest
```

### Utilisation

1. Démarrer le backend en premier
2. Démarrer le frontend
3. Accéder à l'application via le navigateur à http://localhost:3000/
4. Interagir avec l'IA et tester les différents niveaux de labyrinthe

---

**📝 Note** : Ce repository `.github` contient les fichiers de configuration et templates pour l'ensemble de l'organisation Projet-Naturun-the-GOAT.