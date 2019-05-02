# Développement

## Générer la documentation

### Pré requis

* Cloner le dépôt complet localement

* Installer **Sphinx**:

```powershell
pip install sphinx
```

### Générer la documentation au format `.html`

* Executer la commande suivante pour se placer au niveaux du dossier `docs`:

```powershell
cd .\docs
```

* Executer la commande suivante pour générer la documentation à partir des fichiers `.rst` pésents dans `docs\source` :

```powershell
.\make.bat html
```