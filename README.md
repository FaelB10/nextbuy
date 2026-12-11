# Projet - Analyse / Notebook Python

> Projet réalisé à Epitech Nice, republié ici en une seule version, sans l'historique de travail.
>
> **Équipe :** Faël Baadi et Rayane.

![Aperçu](docs/apercu.webp)

## Prérequis

Assurez-vous d’avoir installé :

* **Python 3.9+**
* **pip**

Vérifiez avec :

```bash
python --version
pip --version
```

---

# 1. Cloner le projet

```bash
git clone <url-du-repo>
cd <nom-du-projet>
```

---

# 2. Créer un environnement virtuel

### Sur Mac / Linux

```bash
python -m venv venv
source venv/bin/activate
```

### Sur Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Lorsque l’environnement est activé, `(venv)` apparaît dans le terminal.

---

# 3. Installer les dépendances

Installer toutes les librairies nécessaires :

```bash
pip install -r requirements.txt
```

---

# 4. Lancer Jupyter Notebook

Démarrer le serveur Jupyter :

```bash
jupyter notebook
```

ou

```bash
jupyter lab
```

Votre navigateur va s’ouvrir automatiquement.

---

# 5. Ouvrir le notebook

Dans l’interface Jupyter :

1. Naviguez dans le dossier du projet
2. Ouvrez le fichier `.ipynb`
3. Exécutez les cellules avec **Shift + Enter**

---

# Structure du projet

```
project/
│
├── notebook.ipynb
│   
│
├── requirements.txt
├── README.md
└── venv/
```

---

# Désactiver l’environnement virtuel

Quand vous avez terminé :

```bash
deactivate
```
