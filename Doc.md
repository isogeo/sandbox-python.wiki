# Développement

## Générer la documentation

### Pré requis

* Cloner le dépôt complet localement

* Installer **Sphinx**:

```powershell
pip install sphinx
```

### Générer les fichiers `.rst`

* Executer la commande suivante pour se placer au niveaux du dossier `docs`:

```powershell
cd .\docs
```

* Executer la commande suivante pour générer les fichiers `.rst` dans `docs\source` :

```powershell
sphinx-apidoc -e -f -M -o .\source\_apidoc ../isogeo_search_engine/
```