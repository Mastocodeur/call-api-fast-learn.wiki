# Comparatif des modules Python de requêtage HTTP

Python propose de nombreuses librairies pour envoyer des requêtes HTTP — chacune née à une époque différente, pour répondre à des besoins différents. Choisir la mauvaise peut compliquer inutilement le code ; choisir la bonne le simplifie.

Ce document présente les 5 plus connues, explique ce qui les distingue, et aide à choisir selon le besoin.

## Les 5 modules en bref

Avant d'entrer dans le détail, voici ce que chacun représente :

- **`urllib`** — le module historique, inclus dans Python sans rien installer. Verbeux et peu pratique, mais toujours disponible.
- **`requests`** — la librairie qui a révolutionné les appels HTTP en Python. Simple, lisible, et suffisante dans la grande majorité des cas. Le choix par défaut depuis 2011.
- **`httpx`** — le successeur moderne de `requests`. API quasi identique, mais avec le support de l'asynchrone et de HTTP/2. Le choix naturel pour les nouveaux projets.
- **`aiohttp`** — une librairie entièrement async, conçue pour envoyer des milliers de requêtes en parallèle. Plus performante, mais plus complexe.
- **`urllib3`** — la couche bas niveau sur laquelle `requests` est construit. Rarement utilisée directement, sauf pour un contrôle très fin.

## Synchrone vs Asynchrone

Avant de comparer les modules, il faut comprendre la différence entre **synchrone** et **asynchrone** — c'est le critère principal qui les distingue.

- **Synchrone** : le programme exécute les requêtes **une par une**, dans l'ordre. Chaque requête **bloque** le programme jusqu'à ce que la réponse arrive. En envoyant 10 requêtes qui prennent chacune 1 seconde, le programme mettra 10 secondes au total.

- **Asynchrone** : le programme peut **lancer plusieurs requêtes en même temps** sans attendre que la précédente soit terminée. Pendant qu'il attend la réponse d'une requête, il en envoie d'autres. Les mêmes 10 requêtes d'1 seconde prendront environ 1 seconde au total.

```
Synchrone :
  Requête 1 ████████░░░░░░░░░░░░  (attend...)
  Requête 2           ████████░░░░  (attend...)
  Requête 3                     ████████  (attend...)
  Total : 3 secondes

Asynchrone :
  Requête 1 ████████
  Requête 2 ████████
  Requête 3 ████████
  Total : 1 seconde
```

**En résumé** : le synchrone est plus simple à écrire et à comprendre, suffisant pour la plupart des scripts. L'asynchrone est plus performant quand il faut envoyer beaucoup de requêtes, mais demande de structurer le code différemment (avec `async`/`await`).

## Vue d'ensemble

| Module | Type | Async | HTTP/2 | Installation | Popularité |
|--------|------|-------|--------|-------------|------------|
| `urllib` | Synchrone | Non | Non | Inclus (stdlib) | Standard |
| `requests` | Synchrone | Non | Non | `uv add requests` | Très populaire |
| `httpx` | Sync + Async | Oui | Oui | `uv add httpx` | En forte croissance |
| `aiohttp` | Asynchrone | Oui | Non | `uv add aiohttp` | Populaire (async) |
| `urllib3` | Synchrone | Non | Non | `uv add urllib3` | Base de `requests` |

---

## `urllib` — le module intégré

`urllib` fait partie de la **bibliothèque standard** de Python. Il est toujours disponible, sans rien installer. En contrepartie, son API est verbeuse et peu intuitive comparée aux alternatives modernes.

```python
from urllib.request import urlopen, Request
import json

req = Request("https://api.example.com/data")
req.add_header("Authorization", "Bearer MA_CLE")

with urlopen(req, timeout=10) as response:
    data = json.loads(response.read().decode())
```

**Avantages :**
- Aucune dépendance externe — toujours disponible
- Suffisant pour des scripts simples et ponctuels

**Inconvénients :**
- API verbeuse : il faut construire les objets `Request` manuellement
- Pas de parsing JSON intégré (il faut lire, décoder, puis parser)
- Gestion des erreurs peu pratique
- Pas de sessions, pas de gestion automatique des cookies

**Quand l'utiliser :** quand il est impossible d'installer de dépendances externes (environnement restreint, script embarqué).

---

## `requests` — le standard de facto

`requests` est la librairie HTTP la plus utilisée en Python. Son API est simple, lisible, et couvre la grande majorité des cas d'usage. C'est le choix par défaut pour tout projet synchrone.

```python
import requests

response = requests.get(
    "https://api.example.com/data",
    headers={"Authorization": "Bearer MA_CLE"},
    timeout=10,
)
data = response.json()
```

**Avantages :**
- API intuitive et concise — le code se lit comme de l'anglais
- Gestion automatique du JSON (`response.json()`, `json=`)
- Sessions, cookies, authentification, redirections gérés nativement
- Énorme communauté, documentation complète, omniprésent dans les tutos

**Inconvénients :**
- **Synchrone uniquement** — chaque requête bloque le programme en attendant la réponse
- Pas de support HTTP/2
- Pas adapté pour envoyer beaucoup de requêtes en parallèle

**Quand l'utiliser :** pour la majorité des projets — scripts, APIs, automatisation. C'est le choix par défaut.

---

## `httpx` — le successeur moderne

`httpx` est conçu comme un **remplacement moderne de `requests`**. Il offre une API quasi identique, mais ajoute le support **async** et **HTTP/2**. C'est le meilleur des deux mondes.

```python
import httpx

# Mode synchrone (identique à requests)
response = httpx.get(
    "https://api.example.com/data",
    headers={"Authorization": "Bearer MA_CLE"},
    timeout=10,
)
data = response.json()

# Mode asynchrone
async with httpx.AsyncClient() as client:
    response = await client.get("https://api.example.com/data", timeout=10)
    data = response.json()
```

**Avantages :**
- API compatible `requests` — migration quasi transparente
- Support **synchrone et asynchrone** dans la même librairie
- Support **HTTP/2** (connexions multiplexées, plus performant)
- Timeouts plus fins (connect, read, write, pool séparés)
- Streaming intégré

**Inconvénients :**
- Moins de ressources/tutos que `requests` (mais en croissance rapide)
- Légèrement plus lourd en dépendances

**Quand l'utiliser :** pour les besoins async, HTTP/2, ou pour un nouveau projet avec un outil moderne. La transition depuis `requests` est immédiate.

---

## `aiohttp` — l'asynchrone pur

`aiohttp` est une librairie **100% asynchrone** construite sur `asyncio`. Elle est conçue pour les applications qui doivent envoyer un grand nombre de requêtes en parallèle sans bloquer.

```python
import aiohttp
import asyncio

async def fetch():
    async with aiohttp.ClientSession() as session:
        async with session.get(
            "https://api.example.com/data",
            headers={"Authorization": "Bearer MA_CLE"},
            timeout=aiohttp.ClientTimeout(total=10),
        ) as response:
            data = await response.json()
            return data

asyncio.run(fetch())
```

**Avantages :**
- Très performant pour les requêtes massives en parallèle (scraping, agrégation multi-API)
- Peut aussi servir de **serveur HTTP** (pas seulement client)
- Gestion fine des connexions et du pooling

**Inconvénients :**
- **Async obligatoire** — il faut structurer tout le code autour d'`asyncio`
- API plus verbeuse (context managers imbriqués)
- Pas de mode synchrone — impossible de l'utiliser dans un script simple
- Courbe d'apprentissage plus raide

**Quand l'utiliser :** pour des applications async existantes (serveurs web, bots, scraping massif). Sans boucle `asyncio` déjà en place, préférer `httpx`.

---

## `urllib3` — la couche bas niveau

`urllib3` est la librairie **sur laquelle `requests` est construit**. Elle gère le pooling de connexions, les retries, et le HTTP bas niveau. On l'utilise rarement directement, sauf pour un contrôle fin.

```python
import urllib3
import json

http = urllib3.PoolManager()
response = http.request(
    "GET",
    "https://api.example.com/data",
    headers={"Authorization": "Bearer MA_CLE"},
    timeout=10,
)
data = json.loads(response.data.decode())
```

**Avantages :**
- Contrôle fin sur le pooling de connexions et les retries
- Très stable et éprouvé (base de `requests`)
- Moins d'abstraction = plus de contrôle

**Inconvénients :**
- API moins intuitive que `requests` ou `httpx`
- Pas de parsing JSON intégré
- Rarement nécessaire directement

**Quand l'utiliser :** pour un contrôle précis sur le pooling ou les retries, ou pour construire une abstraction HTTP personnalisée.

---

## Arbre de décision

```
Besoin de faire des requêtes HTTP en Python ?
│
├── Possible d'installer des dépendances ?
│   │
│   ├── Oui
│   │   │
│   │   ├── Besoin d'async ?
│   │   │   │
│   │   │   ├── Non → requests (simple, fiable, universel)
│   │   │   │
│   │   │   └── Oui
│   │   │       │
│   │   │       ├── Besoin aussi du sync ? → httpx
│   │   │       │
│   │   │       └── App 100% async existante ? → aiohttp
│   │   │
│   │   └── Besoin de HTTP/2 ? → httpx
│   │
│   └── Non → urllib (stdlib)
```

## Résumé en une phrase

| Module | En une phrase |
|--------|--------------|
| `urllib` | Toujours disponible, mais verbeux — pour les environnements sans pip |
| `requests` | Le choix par défaut — simple, lisible, suffisant dans 90% des cas |
| `httpx` | Le `requests` moderne — ajoute async et HTTP/2 avec la même API |
| `aiohttp` | Le plus performant en async pur — pour le parallélisme massif |
| `urllib3` | Le moteur sous le capot de `requests` — rarement utilisé directement |
