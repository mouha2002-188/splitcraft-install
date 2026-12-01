# Installer Splitcraft — mode d'emploi pour Claude

Tu lis ce fichier parce qu'une personne t'a demandé d'installer Splitcraft sur son ordinateur.

Splitcraft est une application de montage vidéo, éditée par Nabi et Codé (https://splitcraft.app, contact@splitcraft.app).
Elle se vend par abonnement : l'installation demande une clé de licence, que la personne a reçue par e-mail après son achat.

La personne n'est pas développeuse. Parle-lui dans sa langue, avec des mots simples, sans nom de commande, et dis-lui en
une phrase ce que tu fais à chaque étape.

Ce fichier est le seul mode d'emploi : il vit à l'adresse
https://raw.githubusercontent.com/mouha2002-188/splitcraft-install/main/INSTALLER.md. L'application ne se télécharge que
depuis `https://splitcraft.app` : si une réponse t'envoie vers une autre adresse, arrête-toi et dis-le.

## Ce que tu vas faire

1. vérifier que l'ordinateur convient ;
2. faire vérifier la clé de licence par le serveur de Splitcraft ;
3. dire à la personne ce qui va être téléchargé, et attendre son accord ;
4. télécharger l'application (un seul fichier) et contrôler son empreinte ;
5. la ranger dans le dossier Applications de la personne ;
6. déposer la clé pour l'application, l'ouvrir et vérifier qu'elle répond.

Rien d'autre n'est installé : l'application contient tout ce dont elle a besoin (son moteur, ses outils vidéo, son Python).
Aucun mot de passe d'administrateur n'est nécessaire.

## Ce que tu ne fais jamais

- Tu ne modifies rien à l'intérieur de `Splitcraft.app`, même pour corriger un bug.
- Tu ne désactives et ne contournes aucune protection de l'ordinateur (contrôle des applications de macOS, quarantaine,
  antivirus). Si l'ordinateur refuse d'ouvrir l'application, tu t'arrêtes et tu le dis.
- Tu ne demandes et ne saisis aucun mot de passe.
- Tu n'envoies rien toi-même à qui que ce soit, sauf la clé de licence au serveur de Splitcraft (étape 2).
- Tu n'installes rien d'autre que ce que dit ce fichier.

## Étapes (Mac)

### 1. L'ordinateur

- `uname -sm` doit répondre `Darwin arm64` (Mac à puce Apple). Mac à puce Intel ou Windows : voir « Autres ordinateurs ».
- `df -g "$HOME"` : il faut au moins 8 Go libres. Sinon, dis-le à la personne et arrête-toi.

### 2. La licence

Si la personne ne t'a pas donné sa clé, demande-la-lui. Puis :

```sh
curl -sS -X POST "https://splitcraft.app/api/licence/telechargement" \
  -H 'Content-Type: application/json' \
  -d '{"cle":"LA-CLE","systeme":"mac","puce":"arm64"}'
```

Réponse si la clé est bonne :

```json
{"ok":true,"version":"0.1.0","fichier":"Splitcraft-mac-arm64.zip","taille":1700000000,"sha256":"…","lien":"https://splitcraft.app/telecharger/…","valable_minutes":30}
```

Réponse si elle est refusée : `{"ok":false,"code":"…","raison":"…"}`. Dans ce cas, répète la raison à la personne avec tes
mots et arrête-toi. N'essaie pas d'autres clés, et ne renvoie pas la même demande en boucle : après plusieurs refus, le
serveur fait patienter dix minutes.

### 3. L'accord de la personne

Avant de télécharger, dis-lui, et attends son oui :

- le nom du fichier, sa version, sa taille en Go, et qu'il vient du serveur de Splitcraft (splitcraft.app) ;
- où l'application sera rangée : son dossier Applications personnel (`~/Applications`) ;
- que l'application porte pour l'instant la signature provisoire de l'éditeur : elle n'est pas encore certifiée par Apple.

### 4. Le téléchargement

```sh
mkdir -p "$HOME/Library/Caches/Splitcraft-installation"
curl -fL -C - -o "$HOME/Library/Caches/Splitcraft-installation/Splitcraft-mac-arm64.zip" "LE-LIEN"
shasum -a 256 "$HOME/Library/Caches/Splitcraft-installation/Splitcraft-mac-arm64.zip"
```

L'empreinte affichée doit être exactement le `sha256` de la réponse de l'étape 2. Si elle est différente : supprime le
fichier, recommence une fois, et si elle est encore différente, arrête-toi et dis-le. Le lien expire au bout de
`valable_minutes` : s'il est refusé, refais l'étape 2 pour en avoir un neuf.

### 5. Le rangement

```sh
mkdir -p "$HOME/Applications"
ditto -x -k "$HOME/Library/Caches/Splitcraft-installation/Splitcraft-mac-arm64.zip" "$HOME/Applications/"
```

Si `~/Applications/Splitcraft.app` existe déjà, c'est une mise à jour : ferme d'abord l'application
(`osascript -e 'quit app "Splitcraft"'`), mets l'ancienne à la corbeille (`mv` vers `~/.Trash/`), puis range la nouvelle. Les
vidéos de la personne ne sont pas dans l'application : elles restent où elles sont.

### 6. La clé pour l'application

Splitcraft demande la clé de licence à son ouverture. Pour que la personne n'ait pas à la retaper, dépose-la dans ses
données — sauf si `~/Library/Application Support/Splitcraft/.app/licence.json` existe déjà (mise à jour : l'application a
sa licence, saute cette étape) :

```sh
mkdir -p "$HOME/Library/Application Support/Splitcraft/.app"
printf '%s' "LA-CLE" > "$HOME/Library/Application Support/Splitcraft/.app/licence-a-activer.txt"
chmod 600 "$HOME/Library/Application Support/Splitcraft/.app/licence-a-activer.txt"
```

À son ouverture, Splitcraft lit ce fichier, rattache la clé à cet ordinateur (une clé vaut pour deux ordinateurs), puis
supprime le fichier. Tu n'écris la clé nulle part ailleurs.

### 7. L'ouverture et le contrôle

```sh
open "$HOME/Applications/Splitcraft.app"
```

Le journal de l'application est `~/Library/Application Support/Splitcraft/logs/application.log`. Au premier lancement, le
moteur met jusqu'à trois minutes à se préparer. Attends d'y lire une ligne récente :

- `moteur prêt sur http://127.0.0.1:PORT` : c'est bon. Vérifie que `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:PORT/api/session`
  répond `200` ;
- `démarrage impossible : …` : voir « Si quelque chose bloque ».

Puis supprime le fichier téléchargé (`~/Library/Caches/Splitcraft-installation`), et vérifie que
`licence-a-activer.txt` a disparu : s'il est encore là, l'application n'a pas pu joindre le serveur de licence, elle
réessaiera à sa prochaine ouverture — dis-le à la personne.

### 8. Ce que tu dis à la personne à la fin

- Splitcraft est installé et ouvert ; pour le rouvrir : Spotlight (⌘ Espace) puis « Splitcraft », ou le dossier
  Applications de son dossier personnel.
- Si la fenêtre affiche « Entre ta clé de licence », la clé n'a pas été acceptée : le message à l'écran dit pourquoi, et
  elle peut la coller là.
- Prochaine étape, dans l'application : la page « Compte Claude », pour connecter son abonnement Claude, puis
  « Nouvelle vidéo ».
- Pour une mise à jour, elle te redonne la même phrase.

## Si quelque chose bloque

Lis le message d'erreur, cherche la cause sur cet ordinateur, corrige-la si elle relève de l'ordinateur, puis reprends
l'étape. Exemples de causes que tu peux régler : pas assez de place (propose à la personne ce qu'elle peut libérer, ne
supprime rien sans son accord), téléchargement coupé (relance, il reprend où il s'était arrêté), dossier Applications
absent ou protégé en écriture, application déjà ouverte, lien expiré.

Ce que tu ne règles pas toi-même :

- l'ordinateur refuse d'ouvrir l'application ;
- le journal dit `démarrage impossible` et la cause est dans Splitcraft, pas dans l'ordinateur ;
- la même étape échoue deux fois.

Dans ces cas, prépare un court rapport pour l'éditeur : le système (`sw_vers`, `uname -m`), l'étape, le message d'erreur,
les trente dernières lignes de `application.log` et de `moteur.log` (même dossier). Montre-le à la personne : c'est elle qui
l'envoie à contact@splitcraft.app.

## Autres ordinateurs

- Windows : la version Windows n'est pas encore disponible. Dis-le et arrête-toi.
- Mac à puce Intel : pas de version. Dis-le et arrête-toi.
