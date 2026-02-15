# EEG

Cette partie de projet s'articule autour de données EEG et traite du paradigme main gauche vs main droite de MotorImagery.

## Auteurs
- Emmanuel Charrier
- Nathan Sourdrille

---

## Objectifs

L’objectif de ce PAO est de :
- Visualiser des signaux EEG issus d’un paradigme de Motor Imagery
- Classifier les intentions motrices (main gauche vs main droite) par ML ou DL.

## Installation / Environnement Python

La version 3.10.12 de Python est conseillée.

Le projet dispose de deux fichiers de requirements: 
- Le fichier requirements.txt permet d'installer les bibliothèques nécessaires à la partie visualisation des données et machine learning.
- Le fichier requirements-deep.txt permet d'installer les bibliothèques nécessaires à la partie deep-learning.

Pour l'installation:

- créer un environnement virtuel: python3 -m venv eegvenv
- activer l'environnement virtuel: source eegvenv/bin/activate
- mettre à jour pip: python -m pip install --upgrade pip
- installer les dépendances, exemple: pip install -r requirements.txt 
- possibilité de créer un kernel: python -m ipykernel install --user --name eeg-venv --display-name "Python (eeg-venv)"
- lancer le notebook: jupyter-notebook
