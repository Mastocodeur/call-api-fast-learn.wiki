# Guide : Appeler une API avec Python `requests`

Ce guide pose les fondements du requêtage d'API en Python. Il couvre tout ce qu'il faut savoir pour envoyer des requêtes HTTP, comprendre les réponses, gérer les erreurs, et interagir avec n'importe quelle API REST de manière fiable. Que ce soit pour récupérer des données depuis un service externe, automatiser des tâches, ou intégrer des services entre eux — tout commence par un appel API bien construit.

> **Suite :** authentification OAuth2, sessions, pagination et rate limiting sont couverts dans [`02_API_AUTH_PAGINATION.md`](./02_API_AUTH_PAGINATION.md).

## Qu'est-ce qu'un appel API ?

**API** signifie **Application Programming Interface** (interface de programmation d'application). C'est un ensemble de règles et d'endpoints exposés par un serveur qui permettent à des programmes de communiquer entre eux. Concrètement, un appel API est une requête HTTP envoyée à un serveur distant pour **récupérer**, **envoyer**, **modifier** ou **supprimer** des données.

Le schéma est toujours le même :

```
Client (script Python)  --->  Requête HTTP  --->  Serveur API
Client (script Python)  <---  Réponse HTTP  <---  Serveur API
```

## Les méthodes HTTP

Une **méthode HTTP** (aussi appelée "verbe HTTP") indique au serveur **quelle action** effectuer sur une ressource. C'est la première chose que le serveur lit quand il reçoit une requête. Il existe 5 méthodes principales, qui correspondent aux 4 opérations CRUD (Create, Read, Update, Delete) :

| Méthode    | Usage                          | Exemple concret                     |
|------------|--------------------------------|-------------------------------------|
| `GET`      | Récupérer des données          | Lire la liste des utilisateurs      |
| `POST`     | Créer une ressource            | Créer un nouvel utilisateur         |
| `PUT`      | Modifier une ressource         | Mettre à jour un profil             |
| `PATCH`    | Modifier partiellement         | Changer uniquement l'email          |
| `DELETE`   | Supprimer une ressource        | Supprimer un compte                 |
| `QUERY`    | Recherche avec corps de requête| Filtrer des données complexes       |

> **PUT vs PATCH** : `PUT` remplace la ressource **entière** (il faut renvoyer tous les champs), `PATCH` ne modifie que les champs envoyés. En pratique, beaucoup d'APIs n'implémentent que l'un des deux — vérifier la documentation.

### Idempotence

Une opération est **idempotente** si l'appliquer plusieurs fois donne le même résultat que l'appliquer une seule fois.

| Méthode | Idempotente ? | Pourquoi |
|---------|---------------|----------|
| `GET` | Oui | Lire ne modifie rien |
| `PUT` | Oui | Remplacer par les mêmes données = même état final |
| `DELETE` | Oui | Supprimer ce qui est déjà supprimé ne change rien |
| `QUERY` | Oui | Lecture seule, comme `GET` |
| `PATCH` | Non (en général) | Dépend de l'implémentation (ex. incrémenter un compteur) |
| `POST` | Non | Crée une nouvelle ressource à chaque appel |

**Pourquoi c'est important en pratique** : si le réseau coupe et que vous ne savez pas si la requête est passée, vous pouvez **réessayer sans risque** une méthode idempotente. Pas une méthode qui ne l'est pas — un double `POST` créerait deux ressources.

### La méthode `QUERY`

`QUERY` est une méthode HTTP récente (draft IETF) conçue pour les **recherches complexes** qui ne rentrent pas dans une URL `GET`. Comme `GET`, elle est **safe** (lecture seule, pas de modification) et **idempotente** — mais contrairement à `GET`, elle accepte un **corps de requête** pour décrire les critères de filtrage.

**Pourquoi pas simplement `POST` ?**

`POST` est utilisé pour créer des ressources — sémantiquement incorrect pour une recherche. `GET` ne peut pas avoir de corps. `QUERY` comble ce vide : une recherche lisible, sans effet de bord, avec un body.

| | `GET` | `POST` | `QUERY` |
|---|---|---|---|
| Corps de requête | Non (déconseillé) | Oui | Oui |
| Safe (lecture seule) | Oui | Non | Oui |
| Idempotent | Oui | Non | Oui |
| Usage sémantique | Récupérer | Créer | Rechercher |

```python
# requests n'a pas de méthode .query() — utiliser requests.request()
response = requests.request(
    method="QUERY",
    url="https://api.exemple.com/products",
    json={
        "filters": {
            "category": "granulats",
            "price": {"min": 20, "max": 100},
            "available": True
        },
        "sort": {"field": "price", "order": "asc"}
    },
    headers={"Authorization": f"Bearer {access_token}"},
    timeout=10,
)
response.raise_for_status()
results = response.json()
```

> **Support** : `QUERY` est encore un draft IETF — pas universellement supporté. Vérifier la documentation de l'API avant de l'utiliser. Si l'API ne le supporte pas, `POST` sur un endpoint `/search` reste l'alternative standard.

## Anatomie d'un appel `requests`

Chaque appel avec la librairie `requests` suit la même structure : on appelle une méthode (`get`, `post`, `put`, `patch`, `delete`) en lui passant une URL et des paramètres optionnels. La librairie construit la requête HTTP, l'envoie au serveur, et retourne un objet `Response` contenant le résultat.

```python
response = requests.get(url, params=..., headers=..., json=..., timeout=...)
```

### Paramètres principaux

| Paramètre  | Type   | Description |
|------------|--------|-------------|
| `url`      | `str`  | L'adresse de l'endpoint API (obligatoire) |
| `params`   | `dict` | Paramètres ajoutés à l'URL sous forme de query string (`?key=value&key2=value2`) |
| `headers`  | `dict` | En-têtes HTTP (authentification, type de contenu, etc.) |
| `json`     | `dict` | Corps de la requête au format JSON (pour `POST`, `PUT`) |
| `data`     | `dict` | Corps de la requête au format formulaire (alternative à `json`) |
| `files`    | `dict` | Fichiers à uploader (`{"file": open("doc.pdf", "rb")}`) |
| `auth`     | `tuple`| Authentification basique (`("user", "password")`) |
| `timeout`  | `int`  | Temps max d'attente en secondes avant abandon |

## L'objet `response`

L'objet **`Response`** est ce que `requests` retourne après chaque appel. Il contient tout ce que le serveur a renvoyé : le code de statut (est-ce que ça a marché ?), les données demandées, et des métadonnées dans les headers.

| Attribut/Méthode       | Type   | Description |
|------------------------|--------|-------------|
| `response.status_code` | `int`  | Code HTTP (200 = OK, 404 = non trouvé, 500 = erreur serveur) |
| `response.json()`     | `dict` | Corps de la réponse parsé en dictionnaire Python |
| `response.text`       | `str`  | Corps de la réponse en texte brut |
| `response.headers`    | `dict` | En-têtes de la réponse |
| `response.ok`                | `bool` | `True` si le code HTTP est < 400 |
| `response.raise_for_status()` | -  | Lève une exception si le code HTTP indique une erreur (4xx, 5xx) |
| `response.content`          | `bytes` | Corps de la réponse en bytes (utile pour images, PDF, fichiers) |

## Codes HTTP — Fiche synthèse

Un **code de statut HTTP** est un nombre à 3 chiffres que le serveur inclut dans chaque réponse pour indiquer si la requête a réussi ou échoué, et pourquoi.

### 2xx — Succès

| Code | Nom | Signification | Quand on le voit |
|------|-----|---------------|-----------------|
| 200  | OK | Requête réussie, données retournées | Réponse standard à un `GET` réussi |
| 201  | Created | Ressource créée avec succès | Après un `POST` qui crée un objet |
| 204  | No Content | Réussi, mais rien à retourner | Après un `DELETE` réussi |

### 3xx — Redirections

| Code | Nom | Signification | Quand on le voit |
|------|-----|---------------|-----------------|
| 301  | Moved Permanently | L'URL a changé définitivement | L'API a changé d'adresse |
| 302  | Found | Redirection temporaire | Le serveur renvoie ailleurs pour cette requête |
| 304  | Not Modified | Rien n'a changé depuis la dernière requête | Utilisé avec les headers de cache |

> `requests` suit automatiquement les redirections 301/302.

### 4xx — Erreurs client

| Code | Nom | Signification | Ce qu'il faut vérifier |
|------|-----|---------------|----------------------|
| 400  | Bad Request | Requête mal formée | JSON invalide, champ manquant, mauvais type |
| 401  | Unauthorized | Non authentifié | Clé API manquante, expirée ou invalide |
| 403  | Forbidden | Authentifié mais pas autorisé | Droits/scopes insuffisants |
| 404  | Not Found | Ressource inexistante | URL ou ID incorrect |
| 405  | Method Not Allowed | Mauvaise méthode HTTP | POST sur un endpoint GET-only |
| 409  | Conflict | Conflit avec l'état actuel | Ressource déjà existante |
| 422  | Unprocessable Entity | Données comprises mais invalides | Email sans `@`, valeur hors plage |
| 429  | Too Many Requests | Rate limit dépassé | Attendre le délai `Retry-After` |

> Les erreurs 4xx relèvent **de la responsabilité du client**. Lire `response.json()` — il contient presque toujours l'explication.

### 5xx — Erreurs serveur

| Code | Nom | Signification | Ce qu'il faut faire |
|------|-----|---------------|-------------------|
| 500  | Internal Server Error | Bug côté serveur | Réessayer après quelques secondes |
| 502  | Bad Gateway | Serveur intermédiaire sans réponse | Souvent temporaire, réessayer |
| 503  | Service Unavailable | Serveur surchargé ou en maintenance | Réessayer plus tard |
| 504  | Gateway Timeout | Timeout en amont | Comme 502, souvent temporaire |

### Résumé rapide

```
2xx → Tout va bien
3xx → Va voir ailleurs (requests gère ça tout seul)
4xx → Le code appelant a un problème → lire response.json()
5xx → Le serveur a un problème → réessayer plus tard
```

## Gestion des erreurs

```python
import requests

try:
    response = requests.get(url, headers=headers, timeout=10)
    response.raise_for_status()
    data = response.json()
except requests.exceptions.Timeout:
    print("Le serveur n'a pas répondu à temps")
except requests.exceptions.ConnectionError:
    print("Impossible de se connecter au serveur")
except requests.exceptions.HTTPError as e:
    print(f"Erreur HTTP {e.response.status_code}: {e.response.text}")
except requests.exceptions.RequestException as e:
    print(f"Erreur inattendue : {e}")
```

| Exception | Cause |
|-----------|-------|
| `Timeout` | Le serveur n'a pas répondu dans le délai `timeout` |
| `ConnectionError` | DNS introuvable, serveur down, pas de réseau |
| `HTTPError` | Code 4xx/5xx (levée par `raise_for_status()`) |
| `RequestException` | Classe parente — attrape tout ce qui précède |

> **Ordre important** : toujours du plus spécifique au plus général.

## `json=` vs `data=`

```python
# json= → sérialise le dict en JSON, ajoute automatiquement Content-Type: application/json
requests.post(url, json={"name": "Alice"})

# data= → envoie en formulaire (application/x-www-form-urlencoded)
requests.post(url, data={"name": "Alice"})
```

Règle simple : si la doc de l'API attend du JSON (très courant), utiliser `json=`. Si elle attend un formulaire (login, upload), utiliser `data=`.

## Exemple complet

```python
import os
import requests
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("API_KEY")

url = "https://api.example.com/users"
headers = {"Authorization": f"Bearer {api_key}"}
params = {"page": 1, "limit": 10}

response = requests.get(url, headers=headers, params=params, timeout=10)

if response.status_code == 200:
    data = response.json()
    print(data)
else:
    print(f"Erreur {response.status_code}: {response.text}")
```

## Bonnes pratiques

- **Ne jamais mettre la clé API en dur** dans le code, utiliser `.env` + `python-dotenv`
- **Toujours définir un `timeout`** pour éviter que le script bloque indéfiniment
- **Vérifier le `status_code`** ou utiliser `response.ok` avant de traiter la réponse
- **Ajouter `.env` au `.gitignore`** pour ne pas exposer les secrets
- **Utiliser `Session()`** quand on fait plusieurs appels à la même API
- **Gérer la pagination** : ne pas supposer que tout arrive en une seule requête
- **Respecter le rate limiting** : vérifier les headers et implémenter du retry
