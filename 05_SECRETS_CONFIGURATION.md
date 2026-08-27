# Gestion des secrets et configuration

Quand une application communique avec des APIs, des bases de données ou des services externes, elle a besoin d'informations sensibles : clés API, mots de passe, tokens d'accès, identifiants de connexion. Ces informations s'appellent des **secrets**. Mal gérés, ils se retrouvent dans le code source, dans l'historique Git, voire sur GitHub — accessibles à quiconque consulte le dépôt. Ce guide explique comment les gérer proprement avec Python.

## Pourquoi c'est important

Un secret qui fuite dans un dépôt public (ou même privé partagé) peut être exploité en quelques minutes. Des bots scannent GitHub en continu à la recherche de clés AWS, tokens Slack, credentials de bases de données. Les conséquences vont du simple quota consommé par un tiers à la compromission complète d'une infrastructure.

Règle absolue : **aucun secret ne doit apparaître dans le code source ni dans l'historique Git.**

Pour cela il est important de toujours s'assurer avant votre premier commit que les fichiers contenant les secrets soient renseignés dans le `.gitignore` et qu'aucun secret n'est exposé en clair dans vos codes. 

## Le fichier `.env`

Le standard pour stocker des secrets en développement local est le fichier **`.env`** — un fichier texte à la racine du projet qui contient des paires `CLÉ=VALEUR` :

```
# .env
OPENWEATHER_API_KEY=votre_cle_openweathermap_ici
DATABASE_PASSWORD=votre_mot_de_passe_ici
AZURE_CLIENT_SECRET=votre_client_secret_ici
```

### Règles de base

| Règle | Pourquoi |
|-------|----------|
| Ajouter `.env` dans `.gitignore` | Pour ne jamais le committer — **c'est la toute première chose à faire** |
| Créer un `.env.example` avec des valeurs factices | Pour que les autres développeurs sachent quelles variables renseigner |
| Ne jamais committer le vrai `.env` | Même après suppression, il resterait dans l'historique Git |
| Un `.env` par environnement (dev, staging, prod) | Chaque environnement a ses propres credentials |

### Syntaxe du `.env`

```bash
# Les commentaires commencent par #
MA_CLE=valeur_simple

# Les guillemets sont optionnels mais utiles pour les espaces
MA_VARIABLE="valeur avec des espaces"

# Les variables multi-lignes utilisent des guillemets
CERTIFICAT="-----BEGIN CERTIFICATE-----
contenu_du_certificat
-----END CERTIFICATE-----"
```

## Module `python-dotenv`

[`python-dotenv`](https://pypi.org/project/python-dotenv/) est la librairie de référence pour charger les variables d'un fichier `.env` dans l'environnement Python. C'est la solution la plus simple et la plus répandue.

### Installation

```bash
pip install python-dotenv
# ou avec uv
uv add python-dotenv
```

### Fonctionnement

```python
import os
from dotenv import load_dotenv

# Charge les variables du fichier .env dans os.environ
load_dotenv()

# Récupère une variable comme n'importe quelle variable d'environnement
api_key = os.getenv("OPENWEATHER_API_KEY")
db_password = os.getenv("DATABASE_PASSWORD")
```

`load_dotenv()` lit le fichier `.env`, parse chaque ligne `CLÉ=VALEUR`, et injecte les paires dans `os.environ`. Ensuite, `os.getenv("NOM")` récupère la valeur — exactement comme une variable d'environnement système classique.

### Points forts

- **Simple** : 2 lignes de code pour charger et lire une variable
- **Standard** : utilisé par la majorité des projets Python open-source
- **Léger** : pas de dépendances, pas de configuration complexe
- **Compatible** : le format `.env` est compris par Docker, Docker Compose, Heroku, etc.

### Limites

| Limite | Conséquence |
|--------|-------------|
| Pas de validation | Si une variable manque, `os.getenv()` retourne `None` silencieusement — le bug apparaît plus tard |
| Pas de typage | Tout est `str` — il faut convertir manuellement (`int(os.getenv("PORT"))`) |
| Pas de valeurs par défaut centralisées | Les défauts sont éparpillés dans le code (`os.getenv("PORT", "8000")`) |
| Pas de documentation intégrée | Rien ne dit quelles variables sont requises vs optionnelles |
| Secrets en clair dans `os.environ` | Un `print(os.environ)` ou un log maladroit expose tout |

Pour un petit script ou un notebook, `python-dotenv` fait le travail. Mais dès que l'application grandit (plusieurs services, dizaines de variables, travail en équipe), ses limites deviennent un frein.

## Module `pydantic-settings`

[`pydantic-settings`](https://pypi.org/project/pydantic-settings/) est une extension de [Pydantic](https://docs.pydantic.dev/) spécialisée dans la configuration d'applications. Elle charge les variables d'environnement (et le `.env`) dans un **modèle Python typé et validé** au démarrage.

### Installation

```bash
pip install pydantic-settings
# ou avec uv
uv add pydantic pydantic-settings
```

> `pydantic-settings` dépend de `pydantic`, les deux sont nécessaires.

### Fonctionnement

On définit une classe `Settings` qui hérite de `BaseSettings`. Chaque attribut de la classe correspond à une variable d'environnement :

```python
from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
    )

    # Champ requis (pas de défaut) → erreur au démarrage si absent du .env
    DATABASE_PASSWORD: SecretStr

    # Champ optionnel avec valeur par défaut
    API_TIMEOUT: int = 30

    # Champ secret avec défaut vide (optionnel mais protégé)
    OPENWEATHER_API_KEY: SecretStr = Field(default=SecretStr(""))


# Instanciation unique — charge et valide tout le .env d'un coup
settings = Settings()
```

### Utilisation

```python
from config import settings

# Accès direct aux champs typés
timeout = settings.API_TIMEOUT          # → int, pas str
print(type(timeout))                    # <class 'int'>

# Les SecretStr ne s'affichent pas par accident
print(settings.DATABASE_PASSWORD)       # → **********
print(repr(settings.DATABASE_PASSWORD)) # → SecretStr('**********')

# Pour obtenir la vraie valeur (dans le code qui en a besoin)
real_password = settings.DATABASE_PASSWORD.get_secret_value()
```

### Qu'est-ce que `SecretStr` ?

`SecretStr` est un type Pydantic conçu pour les valeurs sensibles. Il se comporte comme un `str`, mais avec une protection contre l'affichage accidentel :

| Opération | `str` classique | `SecretStr` |
|-----------|----------------|-------------|
| `print(valeur)` | Affiche le secret en clair | Affiche `**********` |
| `repr(valeur)` | Affiche le secret en clair | Affiche `SecretStr('**********')` |
| Sérialisation JSON | Inclut le secret | Exclu par défaut |
| Accès à la vraie valeur | Direct | `valeur.get_secret_value()` |
| Logs accidentels | Le secret fuite | Le secret est masqué |

C'est une protection contre les erreurs humaines (un `print()` de debug oublié, un log trop verbeux), pas un chiffrement. Le secret reste en mémoire — mais il ne se retrouvera pas dans les logs ou les réponses API par inadvertance.

### Validation au démarrage

L'un des avantages majeurs de `pydantic-settings` est la **validation immédiate**. Au moment où `Settings()` est instancié, Pydantic vérifie que :

- Tous les champs **requis** (sans valeur par défaut) sont présents dans le `.env`
- Chaque valeur est **convertible dans le type déclaré** (`int`, `Path`, `SecretStr`…)

Si une variable requise manque ou qu'un type est incompatible, Pydantic lève une erreur **claire et détaillée** immédiatement :

```
pydantic_core.ValidationError: 2 validation errors for Settings
DATABASE_PASSWORD
  Field required [type=missing]
API_TIMEOUT
  Input should be a valid integer, unable to parse string as an integer [type=int_parsing]
```

L'application ne démarre pas dans un état invalide. Comparé à `os.getenv()` qui retourne `None` sans broncher, c'est un filet de sécurité considérable — les erreurs de configuration sont détectées **au lancement**, pas 3 heures plus tard quand le code essaie d'utiliser la variable manquante.

### Points forts

- **Typage automatique** : `int`, `float`, `bool`, `Path`, `list`, `SecretStr`… — pas de conversion manuelle
- **Validation au démarrage** : erreur immédiate si une variable est manquante ou mal typée
- **Protection des secrets** : `SecretStr` empêche l'affichage accidentel dans les logs
- **Configuration centralisée** : toutes les variables documentées dans une seule classe
- **Valeurs par défaut** : définies au même endroit que la déclaration du champ
- **Propriétés calculées** : on peut dériver des valeurs à partir d'autres champs

## Comparatif `python-dotenv` vs `pydantic-settings`

| Critère | `python-dotenv` | `pydantic-settings` |
|---------|-----------------|---------------------|
| **Complexité** | Minimale — 2 lignes de code | Modérée — une classe à définir |
| **Typage** | Non — tout est `str` | Oui — conversion automatique |
| **Validation** | Non — `None` silencieux si absent | Oui — erreur explicite au démarrage |
| **Protection des secrets** | Non — affichés en clair partout | Oui — `SecretStr` masque l'affichage |
| **Configuration centralisée** | Non — variables éparpillées | Oui — une seule classe fait référence |
| **Autocomplétion IDE** | Non — `os.getenv()` retourne `str \| None` | Oui — chaque champ est typé et documenté |
| **Dépendances** | 1 paquet léger | 2 paquets (Pydantic + pydantic-settings) |
| **Cas d'usage idéal** | Scripts, notebooks, petits projets | Applications structurées, projets d'équipe |

### Quand utiliser quoi ?

**Utiliser `python-dotenv` quand :**
- Il s'agit d'un script rapide ou d'un notebook
- Le projet n'a que 1 à 3 variables d'environnement
- Aucune configuration n'est nécessaire

**Utiliser `pydantic-settings` quand :**
- L'application a plus de 5 variables de configuration
- Le projet implique une équipe et les erreurs de config coûtent cher
- L'autocomplétion et le typage dans l'IDE sont souhaités
- Des secrets sensibles (clés API, mots de passe) doivent être protégés des logs
- L'application doit refuser de démarrer si la config est incomplète

## Exemple concret dans ce projet

Ce projet utilise `pydantic-settings` via le module `src/config.py`. Voici comment l'utiliser dans le code :

```python
from src.config import settings

# Clé secrète → .get_secret_value() pour obtenir la vraie valeur
api_key = settings.OPENWEATHER_API_KEY.get_secret_value()

# Champ classique → accès direct
endpoint = settings.OPENAI_AZURE_ENDPOINT

# Propriété calculée → dérivée d'autres champs
authority = settings.outlook_authority
scopes = settings.outlook_scopes
```

Le fichier `.env.example` à la racine du projet liste toutes les variables attendues avec des valeurs factices. Pour configurer le projet :

```bash
# Copier le template
cp .env.example .env

# Remplir les vraies valeurs
nano .env
```

## Injecter les secrets dans le code

Charger les secrets dans `settings` n'est que la première étape. L'objectif est ensuite de les **injecter là où ils sont consommés** — headers HTTP, connexions BDD, clients SDK — sans jamais les exposer en clair.

### Dans des headers HTTP (`requests`)

Le pattern le plus courant : construire le dictionnaire `headers` à partir de `settings`.

```python
import requests
from src.config import settings

headers = {
    "Authorization": f"Bearer {settings.OPENAI_API_KEY.get_secret_value()}",
    "Ocp-Apim-Subscription-Key": settings.APIM_SUBSCRIPTION_KEY.get_secret_value(),
    "Content-Type": "application/json",
}

response = requests.get("https://api.example.com/data", headers=headers, timeout=10)
response.raise_for_status()
data = response.json()
```

> **À ne pas faire** : construire les headers dans chaque fichier qui fait un appel. Centraliser dans une fonction ou une session.

### Avec une `Session` réutilisable

Si plusieurs appels partagent les mêmes headers, définir une `Session` une seule fois :

```python
import requests
from src.config import settings

def build_session() -> requests.Session:
    session = requests.Session()
    session.headers.update({
        "Authorization": f"Bearer {settings.OPENAI_API_KEY.get_secret_value()}",
        "Ocp-Apim-Subscription-Key": settings.APIM_SUBSCRIPTION_KEY.get_secret_value(),
    })
    session.timeout = 10
    return session

# Usage
session = build_session()
response = session.get("https://api.example.com/users")
response2 = session.post("https://api.example.com/users", json={"name": "Alice"})
```

Les headers sont définis une seule fois — chaque appel suivant les hérite automatiquement.

### Dans une chaîne de connexion BDD

```python
from src.config import settings

# Construction de l'URL de connexion PostgreSQL
DB_URL = (
    f"postgresql://{settings.AZURE_POSTGRES_USER.get_secret_value()}"
    f":{settings.AZURE_POSTGRES_PASSWORD.get_secret_value()}"
    f"@{settings.AZURE_POSTGRES_HOST}/ma_base"
)

# Avec SQLAlchemy
from sqlalchemy import create_engine
engine = create_engine(DB_URL)
```

### Dans un client SDK tiers

Les SDKs (OpenAI, Azure, Slack…) acceptent généralement la clé en paramètre de constructeur :

```python
from openai import AzureOpenAI
from src.config import settings

client = AzureOpenAI(
    api_key=settings.OPENAI_API_KEY.get_secret_value(),
    azure_endpoint=settings.OPENAI_AZURE_ENDPOINT,
    api_version=settings.OPENAI_API_VERSION,
)

response = client.chat.completions.create(
    model=settings.OPENAI_FILTER_MODEL,
    messages=[{"role": "user", "content": "Bonjour"}],
)
```

### Injection par paramètre (testabilité)

Pour rendre les fonctions testables sans dépendre de `settings` en dur, passer les credentials en paramètre avec `settings` comme valeur par défaut :

```python
from src.config import settings as _settings

def fetch_weather(city: str, api_key: str = None) -> dict:
    key = api_key or _settings.OPENWEATHER_API_KEY.get_secret_value()
    response = requests.get(
        "https://api.openweathermap.org/data/2.5/weather",
        params={"q": city, "appid": key},
        timeout=10,
    )
    response.raise_for_status()
    return response.json()

# En production : utilise settings automatiquement
fetch_weather("Paris")

# En test : on injecte une fausse clé sans toucher au .env
fetch_weather("Paris", api_key="fake_key_for_tests")
```

### Ce qu'il ne faut jamais faire

```python
# ❌ Secret en dur dans le code
headers = {"Authorization": "Bearer <cle_api_en_dur>"}

# ❌ Secret dans un f-string loggé
import logging
logging.info(f"Connexion avec la clé {settings.OPENAI_API_KEY.get_secret_value()}")

# ❌ Afficher settings entier (peut exposer les champs str non-secrets avec leurs valeurs)
print(settings.model_dump())

# ✅ À la place : vérifier qu'un secret est renseigné sans l'afficher
print(bool(settings.OPENAI_API_KEY.get_secret_value()))  # → True / False
```

## Bonnes pratiques

- **`.env` dans `.gitignore`** — toujours, sans exception
- **`.env.example` commité** — avec des valeurs factices, pour documenter les variables attendues
- **Utiliser `SecretStr`** pour tout ce qui est sensible (clés, mots de passe, tokens)
- **Un seul point d'entrée** — toute la config dans un module (`config.py`), importé partout
- **Jamais de `print()` sur un secret** — si besoin de debug, afficher `bool(secret)` ou `len(secret.get_secret_value())`
- **Faire tourner les clés** — si un secret a fuité (même brièvement), le révoquer et en générer un nouveau
