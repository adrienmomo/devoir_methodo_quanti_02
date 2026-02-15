# Analyse multicanal et adoption d'une offre premium

```
M2 RCM FC 2025-2026 - IAE Orléans
Examen 02 de méthodologie quantitative
Adrien MOMO
```

## Enseignant

Joseph Kaswengi - Méthodologie Quantitative M2 RCM

##

Ce dépôt contient un notebook Jupyter qui analyse si **le comportement multicanal influence la probabilité d'adoption d'une offre premium**, à partir des données clients (fichier `superstore_data.csv`).

## Contenu

- **`analyse_multicanal_premium.ipynb`** — Notebook d'analyse (exploration, opérationnalisation, statistiques descriptives, analyses bivariées, régression logistique, conclusion).
- **`superstore_data.csv`** — Données clients (achats par canal, réponse à la campagne, variables sociodémographiques).

## Prérequis

- **Python 3.8** ou plus récent
- **Jupyter** (Notebook ou JupyterLab) pour exécuter le notebook

## Installation

1. **Cloner ou télécharger** le dossier du projet et ouvrir un terminal dans ce dossier.

2. **Créer un environnement virtuel** (recommandé) :
   ```bash
   python3 -m venv venv
   source venv/bin/activate   # sur Windows : venv\Scripts\activate
   ```

3. **Installer les dépendances** :
   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn
   ```

   Ou avec le fichier de dépendances (si vous en créez un) :
   ```bash
   pip install -r requirements.txt
   ```

## Démarrage du notebook

1. **Lancer Jupyter** depuis le dossier du projet :
   ```bash
   jupyter notebook
   ```
   ou, avec JupyterLab :
   ```bash
   jupyter lab
   ```

2. Dans l’interface qui s’ouvre dans le navigateur, **ouvrir** `analyse_multicanal_premium.ipynb`.

3. **Exécuter le notebook** :
   - **Tout exécuter** : menu *Cell* → *Run All*
   - **Cellule par cellule** : *Shift + Entrée* (ou le bouton *Run*)

4. Le notebook charge le fichier **`superstore_data.csv`** depuis le répertoire courant. Assurez-vous que ce fichier est bien dans le même dossier que le notebook (ou adaptez le chemin dans la cellule de chargement : `pd.read_csv('superstore_data.csv')`).

## Structure du notebook

| Section | Contenu |
|--------|--------|
| 1 | Chargement et exploration des données |
| 2 | Opérationnalisation (multicanal, adoption premium) |
| 3 | Statistiques descriptives |
| 4 | Analyses bivariées (tableau croisé, test du khi-deux) |
| 5 | Régression logistique (effet du multicanal + contrôles) |
| 6 | Conclusion |

Chaque section contient du code exécutable et des paragraphes rédigés pour un rapport.

## Fichier de dépendances (optionnel)

Vous pouvez créer un fichier `requirements.txt` avec :

```
jupyter>=1.0
pandas>=1.3
numpy>=1.20
matplotlib>=3.4
seaborn>=0.11
scipy>=1.7
scikit-learn>=1.0
```

Puis installer avec : `pip install -r requirements.txt`.

## Auteur / Contexte

Projet réalisé dans le cadre du M2 RCM (méthodologie quantitative). Question de recherche : *Le comportement multicanal influence-t-il la probabilité d'adoption d'une offre premium ?*
