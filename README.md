# Logistic Regression as a Neural Network

Ce dépôt montre comment implémenter une régression logistique en utilisant une architecture de réseau de neurones simple. L'objectif est d'appliquer les concepts de propagation avant, rétropropagation et optimisation à un jeu de données de classification binaire.

## Description du projet

Le projet contient un notebook (`TP1.ipynb`) qui :

- charge et visualise des images de chats et non-chats ;
- initialise les paramètres du modèle ;
- exécute une propagation avant et arrière ;
- calcule la perte et la précision ;
- met à jour les paramètres avec la descente de gradient ;
- teste le modèle sur un ensemble de données de validation.

## Structure du dépôt

- `TP1.ipynb`
  - Notebook Jupyter principal.
  - Contient le code, les explications et les résultats d'exécution.
- `Logistic Regression as a Neural Network/`
  - Dossier du projet principal.
  - `lr_utils.py` : fonctions utilitaires pour le chargement des données, la normalisation, et la manipulation des images.
  - `datasets/` : jeux de données au format HDF5.
    - `train_catvnoncat.h5` : données d'entraînement.
    - `test_catvnoncat.h5` : données de test.
  - `images/` : images utilisées pour l'illustration et les tests visuels.
- `README.md` : documentation du projet.

## Détails du notebook

Le notebook couvre les étapes suivantes :

1. Chargement des données
   - chargement du dataset HDF5 ;
   - visualisation des exemples d'images ;
   - inspection des dimensions des ensembles d'entraînement et de test.
2. Prétraitement
   - redimensionnement et vectorisation des images ;
   - normalisation des valeurs de pixels ;
   - conversion des étiquettes en format adapté.
3. Implémentation du modèle
   - initialisation des paramètres ;
   - définition de la fonction de propagation avant ;
   - calcul du coût de la régression logistique ;
   - propagation arrière pour calculer les gradients.
4. Entraînement
   - boucle de descente de gradient ;
   - suivi du coût et de la précision pendant l'entraînement.
5. Évaluation
   - prédiction sur le jeu de test ;
   - calcul de la précision finale ;
   - affichage d'exemples classés.

## Exécution du projet

1. Ouvrez le dossier du projet dans VS Code ou Jupyter.
2. Lancez Jupyter Notebook ou Jupyter Lab :
   ```powershell
   jupyter notebook TP1.ipynb
   ```
3. Exécutez les cellules du notebook dans l'ordre.
4. Si besoin, installez les dépendances Python nécessaires :
   ```powershell
   pip install numpy matplotlib h5py jupyter
   ```

## Utilisation de Git

Dans le dossier du projet, exécutez :

```powershell
cd "C:\Users\hp\Downloads\1773396944887_Logistic Regression as a Neural Network (3)"
git init
git remote add origin https://github.com/pan-gloss/logistic-regression-.git
git add .
git commit -m "Initial commit"
git push -u origin master
```

> Si vous utilisez l'authentification GitHub, créez un token d'accès personnel et utilisez-le comme mot de passe si nécessaire.

## Conseil

Supprimez le fichier `git-installer.exe` du dossier du projet avant de pousser, car il n'est pas utile dans le dépôt et il augmente la taille du commit.
