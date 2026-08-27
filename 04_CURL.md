# curl — Requêter une API depuis le terminal

## Qu'est-ce que curl ?

**curl** (Client URL) est un outil en ligne de commande qui permet d'envoyer des requêtes HTTP directement depuis le terminal. Il est préinstallé sur macOS et la plupart des distributions Linux, et disponible sur Windows (inclus depuis Windows 10).

C'est l'outil le plus utilisé au monde pour tester des APIs. Quasiment toutes les documentations d'API fournissent leurs exemples en curl — savoir le lire est essentiel pour ensuite traduire les appels en Python `requests`.

## Vérifier que curl est installé

```bash
curl --version
```

Si la commande retourne un numéro de version, c'est bon. Sinon, installer via le gestionnaire de paquets de l'OS.

## Syntaxe de base

```bash
curl [options] URL
```

Par défaut, curl fait un **GET** et affiche la réponse dans le terminal.

## Les requêtes CRUD avec curl

### GET — Récupérer des données

```bash
# GET simple
curl https://jsonplaceholder.typicode.com/posts/1

# GET avec réponse formatée (pretty print JSON)
curl -s https://jsonplaceholder.typicode.com/posts/1 | python -m json.tool

# GET avec query parameters
curl "https://jsonplaceholder.typicode.com/posts?userId=1&_limit=5"
```

### POST — Créer une ressource

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title": "Mon post", "body": "Contenu", "userId": 1}'
```

### PUT — Modifier une ressource (remplacement complet)

```bash
curl -X PUT https://jsonplaceholder.typicode.com/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Nouveau titre", "body": "Nouveau contenu", "userId": 1}'
```

### PATCH — Modifier partiellement

```bash
curl -X PATCH https://jsonplaceholder.typicode.com/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Titre modifié"}'
```

### DELETE — Supprimer une ressource

```bash
curl -X DELETE https://jsonplaceholder.typicode.com/posts/1
```

### QUERY — Recherche avec corps de requête

`QUERY` est une méthode HTTP récente (draft IETF) qui permet d'envoyer des critères de filtrage dans le corps de la requête, tout en restant une opération de lecture (safe, idempotente). curl la supporte via `-X` comme n'importe quelle méthode.

```bash
curl -X QUERY https://api.example.com/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "filters": {
      "category": "granulats",
      "price": {"min": 20, "max": 100}
    },
    "sort": {"field": "price", "order": "asc"}
  }'
```

> **Support** : `QUERY` étant encore un draft IETF, tous les serveurs ne la reconnaissent pas. Si le serveur retourne `405 Method Not Allowed`, utiliser `POST` sur un endpoint `/search` à la place.

## Options les plus utiles

| Option | Description | Exemple |
|--------|-------------|---------|
| `-X` | Spécifier la méthode HTTP | `-X POST`, `-X DELETE` |
| `-H` | Ajouter un header | `-H "Authorization: Bearer TOKEN"` |
| `-d` | Envoyer des données (body) | `-d '{"key": "value"}'` |
| `-s` | Mode silencieux (pas de barre de progression) | `curl -s URL` |
| `-v` | Mode verbose — affiche headers envoyés et reçus | `curl -v URL` |
| `-o` | Sauvegarder la réponse dans un fichier | `-o response.json` |
| `-i` | Afficher les headers de réponse | `curl -i URL` |
| `-L` | Suivre les redirections (301, 302) | `curl -L URL` |
| `-w` | Afficher des infos après la requête | `-w "%{http_code}"` |

## Authentification

```bash
# Bearer token (le plus courant)
curl -H "Authorization: Bearer MA_CLE_API" https://api.example.com/data

# API key en header custom
curl -H "X-API-Key: MA_CLE_API" https://api.example.com/data

# API key en query parameter
curl "https://api.example.com/data?api_key=MA_CLE_API"

# Basic auth (user:password)
curl -u username:password https://api.example.com/data
```

## Voir les détails de la requête et la réponse

```bash
# -v montre tout : headers envoyés, headers reçus, body
curl -v https://jsonplaceholder.typicode.com/posts/1

# -i montre seulement les headers de réponse + body
curl -i https://jsonplaceholder.typicode.com/posts/1

# Afficher uniquement le code HTTP retourné
curl -s -o /dev/null -w "%{http_code}" https://jsonplaceholder.typicode.com/posts/1
```

Le mode `-v` est très utile pour **débugger** — il montre exactement ce que curl envoie et ce que le serveur retourne.

## Traduire curl en Python requests

La plupart des docs d'API donnent des exemples curl. Voici comment les convertir :

### curl
```bash
curl -X POST https://api.example.com/users \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com"}'
```

### Python requests équivalent
```python
import requests

response = requests.post(
    "https://api.example.com/users",
    headers={"Authorization": "Bearer TOKEN"},
    json={"name": "Alice", "email": "alice@example.com"},
    timeout=10,
)
```

### Table de correspondance

| curl | requests |
|------|----------|
| `URL` (premier argument) | `url` (premier paramètre) |
| `-X POST` | `requests.post(...)` |
| `-X QUERY` | `requests.request("QUERY", ...)` (pas de méthode dédiée) |
| `-H "Authorization: ..."` | `headers={"Authorization": "..."}` |
| `-H "Content-Type: application/json"` + `-d '{...}'` | `json={...}` (automatique) |
| `-d 'key=value'` | `data={"key": "value"}` |
| `-u user:pass` | `auth=("user", "pass")` |
| `-o fichier` | `open("fichier", "wb").write(response.content)` |

## Astuces

- **Guillemets** : sur Windows, utiliser des guillemets doubles `"` pour le JSON et échapper les guillemets internes `\"`. Sur macOS/Linux, entourer avec des simples `'`
- **Multilignes** : utiliser `\` en fin de ligne (macOS/Linux) ou `^` (Windows cmd) pour couper une commande longue
- **Pipe avec jq** : `curl -s URL | jq .` pour formater le JSON (nécessite [jq](https://jqlang.github.io/jq/))
