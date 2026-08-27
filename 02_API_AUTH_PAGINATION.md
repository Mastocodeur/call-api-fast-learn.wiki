# Authentification, Sessions, Pagination et Rate Limiting

Ce document couvre les aspects avancés des appels API : comment s'authentifier correctement (clés API, OAuth2, JWT, Azure APIM), gérer des sessions persistantes, parcourir des résultats paginés, et respecter les limites de débit.

> **Prérequis :** [`01_API_GUIDE.md`](./01_API_GUIDE.md) — fondamentaux des appels API.

## Authentification

L'**authentification** est le mécanisme par lequel le client prouve au serveur qu'il a le droit d'accéder aux données. Sans authentification valide, le serveur répondra `401 Unauthorized` ou `403 Forbidden`.

### Via header (le plus courant)

```python
headers = {"Authorization": "Bearer MA_CLE_API"}
response = requests.get(url, headers=headers)
```

### Via query parameter

```python
response = requests.get(url, params={"api_key": "MA_CLE_API"})
```

### Via header custom

```python
headers = {"X-API-Key": "MA_CLE_API"}
response = requests.get(url, headers=headers)
```

### OAuth2 — Authentification par token

Les exemples ci-dessus utilisent une **clé API statique**. Les APIs d'entreprise (Microsoft, Google, AWS…) utilisent un standard plus robuste : **OAuth 2.0**.

#### Qu'est-ce qu'OAuth2 ?

**OAuth 2.0** est un **standard ouvert d'autorisation** défini par la [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749). Il permet à une application d'accéder à des ressources protégées **sans jamais manipuler directement le mot de passe de l'utilisateur**, en reposant sur des **tokens temporaires** à durée de vie limitée.

**Différence fondamentale avec une clé API :**

| | Clé API | OAuth2 |
|---|---------|--------|
| **Durée de vie** | Permanente (jusqu'à révocation manuelle) | Temporaire (expire en général au bout d'1h) |
| **Obtention** | Copiée une fois depuis un portail | Demandée dynamiquement à chaque session |
| **Permissions** | Fixes | Granulaires via les scopes |
| **Risque en cas de fuite** | Accès permanent tant que la clé n'est pas révoquée | Accès limité à la durée du token |
| **Usage typique** | APIs publiques simples | APIs d'entreprise, données sensibles |

#### Vocabulaire OAuth2

| Terme | Définition | Exemple concret |
|-------|------------|-----------------|
| **Resource Owner** | L'entité qui possède les données protégées | Un employé dont on veut lire le calendrier Outlook |
| **Client** | L'application qui veut accéder aux données | Le script Python qui appelle l'API interne |
| **Authorization Server** | Le serveur qui vérifie l'identité et délivre les tokens | `login.microsoftonline.com` |
| **Resource Server** | Le serveur qui héberge les données protégées | `api.entreprise.com` |
| **Access Token** | Le jeton temporaire qui autorise l'accès à l'API | Un JWT valide 1 heure |
| **Refresh Token** | Jeton à longue durée de vie pour renouveler l'access token | Valide plusieurs jours |
| **Scope** | La liste des permissions demandées | `api://mon-api/.default`, `Mail.Read` |
| **Grant Type** | Le flux utilisé pour obtenir le token | `client_credentials`, `authorization_code` |
| **Tenant ID** | Identifiant de l'organisation dans Azure AD | GUID de l'organisation |
| **Client ID** | Identifiant unique de l'application enregistrée | GUID généré lors de l'enregistrement |
| **Client Secret** | Le "mot de passe" de l'application | Chaîne secrète générée dans Azure AD |

#### Le schéma général

```
Temps 1 — Obtenir un token :
  Client  →  POST /token (credentials + scope)  →  Authorization Server
  Client  ←  access_token (+ refresh_token)      ←  Authorization Server

Temps 2 — Appeler l'API :
  Client  →  GET /api + Header "Authorization: Bearer <token>"  →  Resource Server
  Client  ←  Données protégées                                   ←  Resource Server
```

#### Les flux OAuth2 (Grant Types)

##### 1. Client Credentials — machine-to-machine

Le flux le plus simple. **Pas d'utilisateur humain** — l'application s'authentifie directement avec ses propres identifiants (`client_id` + `client_secret`). Utilisé pour les scripts, crons, backends.

```python
import requests

token_response = requests.post(
    "https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token",
    data={
        "grant_type": "client_credentials",
        "client_id": "mon_client_id",
        "client_secret": "mon_client_secret",
        "scope": "api://mon-api/.default",
    },
    timeout=10,
)
token_response.raise_for_status()
access_token = token_response.json()["access_token"]

response = requests.get(
    "https://api.exemple.com/data",
    headers={"Authorization": f"Bearer {access_token}"},
    timeout=10,
)
```

Pour l'utiliser, il faut **4 informations** :

| Information | Description |
|-------------|-------------|
| **URL du token** | `https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token` |
| **`client_id`** | Identifie l'application enregistrée |
| **`client_secret`** | Prouve que l'application est légitime |
| **`scope`** | Les permissions demandées (ex. `api://mon-api/.default`) |

##### 2. Authorization Code — applications web

L'utilisateur est redirigé vers une page de login, se connecte, et le serveur retourne un **code** échangé contre un token.

```
1. App        →  Redirige l'utilisateur vers la page de login  →  Auth Server
2. Utilisateur →  Se connecte                                   →  Auth Server
3. Auth Server →  Redirige vers l'app avec un ?code=...        →  App
4. App        →  POST /token (code + client_secret)            →  Auth Server
5. App        ←  access_token + refresh_token                   ←  Auth Server
```

**Quand l'utiliser :** applications web avec backend (Django, Flask…).

##### 3. Authorization Code + PKCE — applications publiques

Même principe que l'Authorization Code, sans `client_secret`. Un mécanisme cryptographique **PKCE** sécurise l'échange.

**Quand l'utiliser :** applications mobiles, Single Page Applications (React, Vue…), applications desktop.

##### 4. Device Code — appareils sans navigateur

Pour les appareils sans navigateur (TV, IoT, CLI), l'utilisateur se connecte sur un autre appareil en entrant un code affiché à l'écran.

**Quand l'utiliser :** CLI tools, Smart TV, objets connectés.

##### Résumé des flux

| Flux | Utilisateur humain ? | Secret côté client ? | Cas d'usage |
|------|---------------------|---------------------|-------------|
| **Client Credentials** | Non | Oui | Scripts, backends, crons |
| **Authorization Code** | Oui | Oui | Apps web avec backend |
| **Authorization Code + PKCE** | Oui | Non | Apps mobiles, SPA |
| **Device Code** | Oui (sur un autre appareil) | Non | TV, IoT, CLI |

#### Le token : structure et cycle de vie

##### Qu'est-ce qu'un JWT ?

La plupart des serveurs d'autorisation émettent des tokens au format **JWT** (JSON Web Token). Un JWT est une chaîne encodée en Base64 composée de 3 parties séparées par des points :

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIn0.SflKxwRJSMeKKF2QT4fwpM...
|__________ Header ___________|.________ Payload _________|._____ Signature _____|
```

| Partie | Contenu |
|--------|---------|
| **Header** | Algorithme de signature et type (`{"alg": "RS256", "typ": "JWT"}`) |
| **Payload** | Qui l'a émis, pour qui, quand il expire, les scopes accordés |
| **Signature** | Preuve cryptographique que le token n'a pas été modifié |

Claims courants dans le payload :

| Claim | Signification | Exemple |
|-------|---------------|---------|
| `iss` | Émetteur | `https://login.microsoftonline.com/{tenant}/v2.0` |
| `sub` | Sujet — l'identité authentifiée | ID de l'application |
| `aud` | Audience — pour quelle API ce token est valide | `api://mon-api` |
| `exp` | Expiration — timestamp UNIX | `1718200000` |
| `iat` | Issued At — quand le token a été émis | `1718196400` |
| `scope` | Les permissions accordées | `Sites.Read Mail.Send` |

> Un JWT peut être décodé par n'importe qui. **Ne jamais stocker d'informations secrètes dans un JWT.**

##### Expiration et renouvellement

Un access token a une **durée de vie limitée** (souvent 1 heure). Une fois expiré, l'API répondra `401 Unauthorized`.

```python
def get_or_refresh_token(client_id, client_secret, scope, token_url):
    """Obtient un nouveau token (flux client_credentials)."""
    response = requests.post(
        token_url,
        data={
            "grant_type": "client_credentials",
            "client_id": client_id,
            "client_secret": client_secret,
            "scope": scope,
        },
        timeout=10,
    )
    response.raise_for_status()
    data = response.json()
    return data["access_token"], data["expires_in"]
```

Le champ `expires_in` indique la durée de vie en secondes. Un code robuste renouvelle le token **avant** son expiration.

#### OAuth2 et Azure API Management (APIM)

Dans un environnement d'entreprise, les APIs sont souvent derrière un **gateway Azure API Management (APIM)**. En plus du token OAuth2, le gateway demande une **clé de subscription** (`Ocp-Apim-Subscription-Key`). Les deux sont nécessaires :

```
Client  →  [Ocp-Apim-Subscription-Key]  →  APIM Gateway  →  [Bearer Token]  →  API Backend
```

```python
headers = {
    "Cache-Control": "no-cache",
    "Ocp-Apim-Subscription-Key": "cle_subscription_apim",
    "Authorization": f"Bearer {access_token}",
}
```

| Header | Rôle |
|--------|------|
| `Ocp-Apim-Subscription-Key` | Ouvre la porte du gateway APIM |
| `Authorization: Bearer <token>` | Ouvre la porte du backend |
| `Cache-Control: no-cache` | Force le gateway à ne pas servir de réponse en cache |

#### Ressources

| Ressource | Description |
|-----------|-------------|
| [RFC 6749 — OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749) | Le standard complet |
| [RFC 7519 — JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519) | Le standard JWT |
| [Microsoft — Client Credentials Flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow) | Documentation Microsoft |
| [jwt.io](https://jwt.io/) | Outil pour décoder un JWT |
| [oauth.net](https://oauth.net/2/) | Guide communautaire OAuth2 |

## Sessions

Une **session** est un objet qui persiste la configuration entre plusieurs requêtes. Sans session, chaque appel ouvre une nouvelle connexion TCP et il faut re-spécifier les headers. Avec `requests.Session()`, on configure une seule fois.

```python
session = requests.Session()
session.headers.update({"Authorization": f"Bearer {api_key}"})
session.timeout = 10

users = session.get(f"{BASE_URL}/users").json()
posts = session.get(f"{BASE_URL}/posts").json()
```

Avantages :
- **Moins de répétition** : headers, auth, timeout définis une seule fois
- **Performance** : réutilisation de la connexion TCP (keep-alive)
- **Cookies** : automatiquement conservés entre les requêtes

## Pagination

La **pagination** est le mécanisme par lequel une API découpe un grand ensemble de résultats en **pages** de taille fixe. Quasiment toutes les APIs qui retournent des listes utilisent la pagination.

### Paramètres de pagination courants

| Paramètre | Description | Exemple |
|-----------|-------------|---------|
| `page` | Numéro de la page courante | `?page=2` |
| `per_page` / `limit` / `page_size` | Nombre de résultats par page | `?per_page=50` |
| `offset` | Nombre de résultats à sauter | `?offset=100` |
| `cursor` / `after` | Jeton pour la page suivante | `?cursor=abc123` |

> La plupart des APIs imposent un **maximum de résultats par page** (souvent 100 ou 1000). Toujours vérifier la documentation.

### Parcourir toutes les pages

```python
def get_all_results(base_url, headers):
    """Récupère toutes les pages d'une API paginée."""
    results = []
    page = 1

    while True:
        response = requests.get(
            base_url,
            headers=headers,
            params={"page": page, "per_page": 100},
            timeout=10,
        )
        response.raise_for_status()
        data = response.json()

        if not data:
            break

        results.extend(data)
        page += 1

    return results
```

### Pagination par curseur

Certaines APIs (Slack, Stripe, GitHub GraphQL…) utilisent un **curseur** au lieu de numéros de page — plus fiable si les données changent entre deux requêtes :

```python
def get_all_with_cursor(base_url, headers):
    """Récupère toutes les pages via pagination par curseur."""
    results = []
    cursor = None

    while True:
        params = {"limit": 100}
        if cursor:
            params["cursor"] = cursor

        response = requests.get(base_url, headers=headers, params=params, timeout=10)
        response.raise_for_status()
        body = response.json()

        results.extend(body["data"])

        cursor = body.get("next_cursor")
        if not cursor:
            break

    return results
```

## Rate Limiting (limitation de débit)

Le **rate limiting** limite le nombre de requêtes qu'un client peut envoyer sur une période donnée. Si la limite est dépassée, le serveur répond **429 Too Many Requests**.

### Connaître les limites

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Nombre max de requêtes par période |
| `X-RateLimit-Remaining` | Nombre de requêtes restantes |
| `X-RateLimit-Reset` | Timestamp de réinitialisation du compteur |
| `Retry-After` | Secondes à attendre avant de réessayer |

```python
remaining = int(response.headers.get("X-RateLimit-Remaining", -1))
if remaining == 0:
    reset_time = int(response.headers.get("X-RateLimit-Reset", 0))
    print(f"Rate limit atteint. Reset dans {reset_time} secondes.")
```

### Gérer le rate limiting avec retry

```python
import time

def request_with_retry(url, headers, max_retries=3):
    """Envoie une requête avec retry automatique en cas de rate limit."""
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers, timeout=10)

        if response.status_code != 429:
            response.raise_for_status()
            return response

        retry_after = int(response.headers.get("Retry-After", 2 ** attempt))
        print(f"Rate limit atteint. Retry dans {retry_after}s (tentative {attempt + 1}/{max_retries})")
        time.sleep(retry_after)

    raise Exception("Rate limit : nombre max de tentatives dépassé")
```

### Bonnes pratiques

- **Lire la doc** : chaque API a ses propres limites (ex. 60/min, 5000/h)
- **Respecter `Retry-After`** : ce header indique exactement combien de temps attendre
- **Backoff exponentiel** : si pas de `Retry-After`, attendre 1s, puis 2s, puis 4s…
- **Ne pas boucler sans délai** : en pagination, ajouter `time.sleep(0.1)` entre chaque page si l'API est stricte
