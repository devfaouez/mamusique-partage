# Page relais `partage.virtuals.ovh`

Fichiers statiques publiés par GitHub Pages sur `https://partage.virtuals.ovh/`, depuis le dépôt public
`mamusique-partage` (branche `main`, dossier racine). La page publiée vit dans ce dépôt public, qui doit être une copie
exacte du dossier `relay/` du dépôt MaMusique (plus les fichiers `CNAME` et `.nojekyll`, propres à GitHub Pages).

Un lien `mamusique://` n'est pas cliquable dans Messages ; l'app partage donc `https://partage.virtuals.ovh/t/#<id>`, qui
ouvre cette page, puis le bouton « Ouvrir dans MaMusique » mène à `mamusique://titre/<id>`.

| Fichier | Rôle |
|---|---|
| `t/index.html` | Page d'un titre partagé. Lit l'identifiant dans le fragment (`#<id>`), le valide comme l'app (1 à 64 caractères `[A-Za-z0-9]`), puis affiche le bouton ; sinon « Lien de partage non valide ». Aucune redirection automatique. |
| `index.html` | Page minimale « MaMusique », sans lien. |

Ce que la page ne contient pas : ni adresse du serveur de musique, ni identifiant de compte, ni jeton, ni nom de titre
(le titre de la page est toujours « Titre partagé — MaMusique »). Aucune ressource externe : CSS et JavaScript sont dans le
fichier, autorisés par leur empreinte SHA-256 dans la Content-Security-Policy en `<meta>`.

**Modifier le CSS ou le JavaScript change leur empreinte** : recalculer la valeur `sha256-…` de la CSP, sinon le navigateur
bloque le script (le bouton n'apparaît plus) ou le style. La commande se lance depuis le dossier qui contient `t/` : la
racine du dépôt public `mamusique-partage`, ou le dossier `relay/` du dépôt MaMusique.

```sh
python3 -c 'import re,sys,hashlib,base64; s=open(sys.argv[1]).read(); [print(t, base64.b64encode(hashlib.sha256(re.search(f"<{t}>(.*?)</{t}>", s, re.S).group(1).encode()).digest()).decode()) for t in ("script","style") if f"<{t}>" in s]' t/index.html
```

## Confidentialité

- L'identifiant est dans le **fragment** (`#…`) : un navigateur ne l'envoie jamais au serveur, il n'apparaît donc ni dans
  les requêtes ni dans les journaux d'accès. Le serveur voit seulement `GET /t/`.
- `Referrer-Policy: no-referrer` (et la balise `<meta name="referrer">`) : rien n'est transmis en quittant la page.
- `noindex` : la page ne doit pas être indexée.

## En-têtes HTTP recommandés pour le serveur

GitHub Pages ne permet pas de définir ces en-têtes : la CSP et la politique de referrer y sont assurées par les balises
`<meta>`, et HTTPS par l'option « Enforce HTTPS ». La liste reste valable pour tout autre hébergement.

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Content-Security-Policy: default-src 'none'; script-src 'sha256-…'; style-src 'sha256-…'; img-src 'none'; connect-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
X-Robots-Tag: noindex, nofollow, noarchive
Permissions-Policy: camera=(), microphone=(), geolocation=()
Cache-Control: no-cache
```

- HTTPS seulement (redirection de HTTP vers HTTPS).
- Pas d'index de dossier (`autoindex off` sous nginx, `Options -Indexes` sous Apache).
- Journaux d'accès : réduits au minimum (ou désactivés) ; les fragments n'y figurent de toute façon jamais.
- `frame-ancestors` ne fonctionne que dans l'en-tête HTTP, pas dans la balise `<meta>`.
- Servir seulement ces fichiers : rien d'autre du dépôt.

## Plus tard : Universal Link

Pour que le lien ouvre l'app directement (sans passer par le bouton), il faudra le programme Apple Developer payant
(décision E), l'entitlement Associated Domains (`applinks:partage.virtuals.ovh`), et le fichier
`/.well-known/apple-app-site-association` à cet emplacement exact, servi en `application/json`, sans redirection.
Il n'est pas encore créé.
