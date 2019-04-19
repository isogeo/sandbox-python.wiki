# Développement

## Environnement de développement

### Pré requis :
* Python 3.7
* Un fichier json d'authentification Isogeo (du type `client_secrets.json`). Il doit être stocké **dans le dossier `api`**.

### Environnement :
* Création de l'environnement virtuel via virtualenv : 

```powershell
python -m venv .virtualenv
.virtualenv\Scripts\activate
```

* Installation du package isogeo-pysdk :

```powershell
pip install isogeo-pysdk
```

### Recommandation :

Utiliser Visual Studio Code comme IDE