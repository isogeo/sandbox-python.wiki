# Développement

## Structure du code

### Dossier `_spef`

Dossier contenant des illustrations concernant les spécifications fonctionnelles du moteur de recherche.

### Dossier `isogeo_search_engine`

Dossier contenant le module de génération du moteur de recherche et ses sous-modules, à savoir : le fichier `main_search_engine.py`, le dossier `ui` et le dossier `api` :

* ### Dossier `api`

    Dossier contenant le [module de connexion à l'API Isogeo](https://github.com/isogeo/sandbox-python/blob/dev-v2/api/) (fichier `api_client.py`) en lecture. Ce module fait appel au package [isogeo-pysdk](https://github.com/isogeo/isogeo-api-py-minsdk) permettant de faire des requêtes concernant une application de l'API isogeo.

* ### Dossier `ui`

    Dossier contenant le [module permettant de générer l'interface utilisateur](https://github.com/isogeo/sandbox-python/blob/dev-v2/ui/) (fichier `ui_objs.py`) du moteur de recherche. Cette interface est générée grâce au package [tkinter](https://docs.python.org/3/library/tk.html) et contient des widgets permettant à l'utilisateur de filtrer les requêtes faites à l'API Isogeo en choisissant certaines valeurs de champs de métadonnées.

* ### Fichier `main_search_engine.py`

    Script à lancer pour générer le moteur de recherche. Il fait appel aux modules [ui_objs](https://github.com/isogeo/sandbox-python/blob/dev-v2/ui/ui_objs.py) et [api_client](https://github.com/isogeo/sandbox-python/blob/dev-v2/api/api_client.py) pour connecter l'interface graphique à l'API Isogeo afin de constituer le moteur de recherche.

### Dossier `docs`

Dossier contenant les fichiers permettant de générer la [documentation](Doc) :

* ### Dossier `source`

    Dossier contenant les fichiers `.rst` à partir desquels la documentation est générée.

* ### Fichiers `Makefile` et `make.bat`

    Fichiers permettant de générer la documentation à partir des fichiers `.rst`