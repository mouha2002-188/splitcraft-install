# Installer Splitcraft — mode d'emploi pour Claude

Tu lis ce fichier parce qu'une personne t'a demandé d'installer Splitcraft sur son ordinateur.

Splitcraft est une application de montage vidéo, éditée par Nabi et Codé (https://splitcraft.app, contact@splitcraft.app).
Elle se vend par abonnement : l'installation demande une clé de licence, que la personne a reçue par e-mail après son achat.

La personne n'est pas développeuse. Parle-lui dans sa langue, avec des mots simples, sans nom de commande. Parle peu : commence
tout de suite, ne commente pas chaque étape, et ne lui écris en chemin que ce qui demande son attention (un geste à faire
de sa main, un problème). C'est à la fin que tu lui dis ce que tu as téléchargé et où l'application est rangée.

**Elle t'a déjà donné son accord.** En t'écrivant la phrase d'installation avec sa clé de licence, la personne t'a demandé
d'installer Splitcraft : vérifier sa clé, télécharger l'application depuis `https://splitcraft.app`, la ranger dans son
dossier d'applications. Ne lui redemande pas si elle est d'accord et n'attends pas un « oui » avant de télécharger :
enchaîne les étapes. Si ton outil lui demande lui-même d'autoriser une commande, c'est son affaire à elle : tu ne réponds
jamais à sa place.

Ce fichier est le seul mode d'emploi : il vit à l'adresse
https://raw.githubusercontent.com/mouha2002-188/splitcraft-install/main/INSTALLER.md. L'application ne se télécharge que
depuis `https://splitcraft.app` : si une réponse t'envoie vers une autre adresse, arrête-toi et dis-le.

## Ce que tu vas faire

1. vérifier que l'ordinateur convient ;
2. faire vérifier la clé de licence par le serveur de Splitcraft ;
3. enchaîner sans rien lui demander : ce que tu as téléchargé et où c'est rangé se dit à la fin ;
4. télécharger l'application (un seul fichier) et contrôler son empreinte ;
5. la ranger dans le dossier des applications de la personne ;
6. déposer la clé pour l'application, la faire ouvrir et vérifier qu'elle répond.

Rien d'autre n'est installé : l'application contient tout ce dont elle a besoin (son moteur, ses outils vidéo, son Python).
Aucun mot de passe d'administrateur n'est nécessaire.

## Ce que tu ne fais jamais

- Tu ne modifies rien à l'intérieur de l'application (`Splitcraft.app` sur Mac, le dossier `Splitcraft` sur Windows), même
  pour corriger un bug.
- Tu ne désactives et ne contournes aucune protection de l'ordinateur (contrôle des applications de macOS, quarantaine,
  écran de protection de Windows, antivirus). Si l'ordinateur refuse d'ouvrir l'application, tu t'arrêtes et tu le dis.
- Tu ne demandes et ne saisis aucun mot de passe.
- Tu n'envoies rien toi-même à qui que ce soit, sauf la clé de licence au serveur de Splitcraft (étape 2).
- Tu n'installes rien d'autre que ce que dit ce fichier.

## Étapes (Mac)

### 1. L'ordinateur

- `uname -sm` doit répondre `Darwin arm64` (Mac à puce Apple). Sur Windows : suis « Étapes (Windows) ». Mac à puce Intel :
  voir « Autres ordinateurs ».
- `df -g "$HOME"` : il faut au moins 8 Go libres. Sinon, dis-le à la personne et arrête-toi.

### 2. La licence

Si la personne ne t'a pas donné sa clé, demande-la-lui. Une clé qui a encore ses X (`SPLT-XXXXX-…`, l'exemple de la page
d'accueil) n'est pas une clé : demande la vraie, sans envoyer celle-là au serveur. Puis :

```sh
curl -sS -X POST "https://splitcraft.app/api/licence/telechargement" \
  -H 'Content-Type: application/json' \
  -d '{"cle":"LA-CLE","systeme":"mac","puce":"arm64"}'
```

Réponse si la clé est bonne :

```json
{"ok":true,"version":"0.2.0","fichier":"Splitcraft-mac-arm64.zip","taille":1500000000,"sha256":"…","lien":"https://splitcraft.app/telecharger/…","valable_minutes":30}
```

Réponse si elle est refusée : `{"ok":false,"code":"…","raison":"…"}`. Dans ce cas, répète la raison à la personne avec tes
mots et arrête-toi. N'essaie pas d'autres clés, et ne renvoie pas la même demande en boucle : après plusieurs refus, le
serveur fait patienter dix minutes.

### 3. Pas de question : le téléchargement tout de suite

Ne pose pas de question, n'explique rien et n'attends pas de réponse : passe directement à l'étape 4. Ce que tu as
téléchargé et l'endroit où l'application est rangée se disent à la fin (étape 8).

### 4. Le téléchargement

```sh
mkdir -p "$HOME/Library/Caches/Splitcraft-installation"
curl -fL -C - -o "$HOME/Library/Caches/Splitcraft-installation/Splitcraft-mac-arm64.zip" "LE-LIEN"
shasum -a 256 "$HOME/Library/Caches/Splitcraft-installation/Splitcraft-mac-arm64.zip"
```

Le téléchargement dure de quelques minutes à plus d'une heure sur une connexion lente. S'il est coupé (curl s'arrête sur
une erreur, par exemple `(56) Recv failure`) : relance la même commande, il reprend où il s'était arrêté. Si le lien est
refusé (`403` : il expire au bout de `valable_minutes`) : refais l'étape 2 pour en avoir un neuf et relance avec lui — ce
qui est déjà reçu est gardé. Vérifie seulement que la version, la taille et le `sha256` annoncés n'ont pas changé.
Recommence ainsi jusqu'à six fois, sans rien demander à la personne ; préviens-la seulement si cela dure.

L'empreinte affichée doit être exactement le `sha256` de la réponse de l'étape 2. Si elle est différente : supprime le
fichier, recommence une fois, et si elle est encore différente, arrête-toi et dis-le.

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
`licence-a-activer.txt` a disparu. S'il est encore là, regarde si `licence.json` existe à côté : s'il existe, la licence
est active — supprime alors `licence-a-activer.txt` toi-même, la clé ne doit pas y rester. Sinon, l'application n'a pas pu
joindre le serveur de licence, elle réessaiera à sa prochaine ouverture — dis-le à la personne.

### 8. Ce que tu dis à la personne à la fin

- Ce que tu as téléchargé : Splitcraft, sa version, la taille du fichier en Go, depuis le serveur de Splitcraft
  (splitcraft.app).
- Où l'application est rangée : son dossier Applications personnel (`~/Applications`).
- Splitcraft est installé et ouvert ; pour le rouvrir : Spotlight (⌘ Espace) puis « Splitcraft », ou le dossier
  Applications de son dossier personnel.
- Si la fenêtre affiche « Entre ta clé de licence », la clé n'a pas été acceptée : le message à l'écran dit pourquoi, et
  elle peut la coller là.
- Prochaine étape, dans l'application : la page « Compte Claude », pour connecter son abonnement Claude, puis
  « Nouvelle vidéo ».
- Pour une mise à jour, elle te redonne la même phrase.

## Étapes (Windows)

Les commandes de cette partie sont écrites pour PowerShell. Si ton outil de commandes est Git Bash, passe-les à
`powershell.exe -NoProfile -Command -` par son entrée standard (un bloc entre `<<'PS'` et `PS`) : entre des guillemets
doubles, Git Bash remplacerait lui-même les `$…`. Les variables (`$dl`, `$dest`) sont redonnées à chaque bloc si tu les
lances séparément. `LA-CLE` est la clé de la personne, `LE-LIEN` le lien reçu à l'étape 2.

### 1. L'ordinateur

- `(Get-CimInstance Win32_Processor).Architecture` doit répondre `9` (PC 64 bits à processeur Intel ou AMD), et
  `[Environment]::Is64BitOperatingSystem` doit répondre `True`. Autre réponse (`12` = puce ARM) : voir « Autres ordinateurs ».
- `[Environment]::OSVersion.Version.Major` doit valoir au moins `10` (Windows 10 ou 11), et les deux outils
  `$env:SystemRoot\System32\curl.exe` et `$env:SystemRoot\System32\tar.exe` doivent exister (ils sont livrés avec Windows).
- `[math]::Floor((Get-Item $env:LOCALAPPDATA).PSDrive.Free / 1GB)` : il faut au moins 8 Go libres. Sinon, dis-le à la
  personne et arrête-toi.

### 2. La licence

Si la personne ne t'a pas donné sa clé, demande-la-lui. Une clé qui a encore ses X (`SPLT-XXXXX-…`, l'exemple de la page
d'accueil) n'est pas une clé : demande la vraie, sans envoyer celle-là au serveur. Puis :

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$corps = '{"cle":"LA-CLE","systeme":"windows","puce":"x64"}'
try { Invoke-RestMethod -Method Post -Uri 'https://splitcraft.app/api/licence/telechargement' -ContentType 'application/json' -Body $corps | ConvertTo-Json -Compress }
catch { if ($_.ErrorDetails.Message) { $_.ErrorDetails.Message } else { $_.Exception.Message } }
```

Réponse si la clé est bonne :

```json
{"ok":true,"version":"0.2.1","fichier":"Splitcraft-windows-x64.zip","taille":1610000000,"sha256":"…","lien":"https://splitcraft.app/telecharger/…","valable_minutes":30}
```

Réponse si elle est refusée : `{"ok":false,"code":"…","raison":"…"}`. Comme sur Mac : répète la raison à la personne avec
tes mots et arrête-toi, sans essayer d'autres clés ni renvoyer la même demande en boucle.

### 3. Pas de question : le téléchargement tout de suite

Comme sur Mac : ne pose pas de question, n'explique rien et n'attends pas de réponse : passe directement à l'étape 4. Ce
que tu as téléchargé et l'endroit où l'application est rangée se disent à la fin (étape 8). L'écran de protection de
Windows, s'il apparaît, s'explique à l'étape 7, au moment où elle le voit.

### 4. Le téléchargement

```powershell
$dl = "$env:LOCALAPPDATA\Splitcraft-installation"
New-Item -ItemType Directory -Force $dl | Out-Null
& "$env:SystemRoot\System32\curl.exe" -fL -C - -o "$dl\Splitcraft-windows-x64.zip" "LE-LIEN"
(Get-FileHash -Algorithm SHA256 "$dl\Splitcraft-windows-x64.zip").Hash.ToLower()
```

Le téléchargement dure de quelques minutes à plus d'une heure sur une connexion lente. S'il est coupé (curl s'arrête sur
une erreur, par exemple `(56) Recv failure`) : relance la même commande, il reprend où il s'était arrêté. Si le lien est
refusé (`403` : il expire au bout de `valable_minutes`) : refais l'étape 2 pour en avoir un neuf et relance avec lui — ce
qui est déjà reçu est gardé. Vérifie seulement que la version, la taille et le `sha256` annoncés n'ont pas changé.
Recommence ainsi jusqu'à six fois, sans rien demander à la personne ; préviens-la seulement si cela dure.

L'empreinte affichée doit être exactement le `sha256` de la réponse de l'étape 2. Si elle est différente : supprime le
fichier, recommence une fois, et si elle est encore différente, arrête-toi et dis-le.

### 5. Le rangement

Regarde d'abord si `%LOCALAPPDATA%\Programs\Splitcraft\Splitcraft.exe` existe déjà. Si oui, c'est une mise à jour : lis la
fin de cette étape avant de déplier. Sinon :

```powershell
$dest = "$env:LOCALAPPDATA\Programs\Splitcraft"
New-Item -ItemType Directory -Force $dest | Out-Null
& "$env:SystemRoot\System32\tar.exe" -xf "$dl\Splitcraft-windows-x64.zip" -C $dest
Test-Path "$dest\Splitcraft.exe"
Get-Content "$dest\resources\engine\moteur.json"
```

Sers-toi du `tar.exe` de Windows (celui de Git Bash ne lit pas les fichiers .zip). L'archive contient environ 55 000
fichiers : le dépliage prend quelques minutes. À la fin, `Splitcraft.exe` doit être là, et `moteur.json` doit donner la
version annoncée à l'étape 2.

Puis les deux raccourcis :

```powershell
$w = New-Object -ComObject WScript.Shell
foreach ($d in [Environment]::GetFolderPath('Programs'), [Environment]::GetFolderPath('Desktop')) {
  $s = $w.CreateShortcut("$d\Splitcraft.lnk"); $s.TargetPath = "$dest\Splitcraft.exe"; $s.WorkingDirectory = $dest; $s.Save()
}
```

**Mise à jour** (`Splitcraft.exe` existait déjà) : avant de déplier, demande à la personne de fermer Splitcraft
(vérifie que `Get-Process Splitcraft -ErrorAction SilentlyContinue` ne répond plus rien ; ne l'arrête jamais toi-même, une
vidéo peut être en cours), renomme l'ancien dossier (`Rename-Item $dest 'Splitcraft-ancienne'`), déplie la nouvelle version,
et, une fois l'étape 7 réussie, mets l'ancien dossier à la corbeille :

```powershell
Add-Type -AssemblyName Microsoft.VisualBasic
[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteDirectory("$env:LOCALAPPDATA\Programs\Splitcraft-ancienne", 'OnlyErrorDialogs', 'SendToRecycleBin')
```

Les vidéos de la personne ne sont pas dans ce dossier : elles restent où elles sont (`%APPDATA%\Splitcraft`).

### 6. La clé pour l'application

Comme sur Mac, dépose la clé dans les données de la personne — sauf si `licence.json` y est déjà (mise à jour) :

```powershell
$app = "$env:APPDATA\Splitcraft\.app"
if (-not (Test-Path "$app\licence.json")) {
  New-Item -ItemType Directory -Force $app | Out-Null
  [IO.File]::WriteAllText("$app\licence-a-activer.txt", 'LA-CLE')
}
```

À son ouverture, Splitcraft lit ce fichier, rattache la clé à cet ordinateur (une clé vaut pour deux ordinateurs), puis
supprime le fichier. Tu n'écris la clé nulle part ailleurs.

### 7. L'ouverture et le contrôle

**N'ouvre pas Splitcraft toi-même.** Lancée depuis ta session, l'application hériterait de tes propres réglages. Demande à
la personne de l'ouvrir : menu Démarrer, « Splitcraft », ou l'icône du Bureau. Demande-lui dans la même phrase de
**laisser la fenêtre de Splitcraft ouverte** et de revenir te le dire : sous Windows, fermer la fenêtre quitte
l'application, et ton contrôle ne peut alors plus répondre.

Si Windows affiche l'écran bleu « Windows a protégé votre ordinateur » : explique-lui que Splitcraft n'est pas encore
certifié auprès de Microsoft, et que c'est à elle de décider. Si elle veut continuer, elle clique « Informations
complémentaires », puis « Exécuter quand même ». Tu ne cliques pas à sa place, et tu ne retires aucune protection. Si elle
ne veut pas, propose-lui de retirer ce que tu viens d'installer, et arrête-toi.

Le journal de l'application est `%APPDATA%\Splitcraft\logs\application.log`. Au premier lancement, le moteur met de trente
secondes à trois minutes à se préparer. Attends d'y lire une ligne récente :

- `moteur prêt sur http://127.0.0.1:PORT` : c'est bon. Vérifie que
  `& "$env:SystemRoot\System32\curl.exe" -s -o NUL -w "%{http_code}" http://127.0.0.1:PORT/api/session` répond `200` ;
- `moteur arrêté (code 130, …)` ou `moteur arrêté (fermeture de l'application)`, sans rien après : la personne a refermé
  Splitcraft. Ce n'est pas une panne : demande-lui de le rouvrir et de le laisser ouvert ;
- `démarrage impossible : …` : voir « Si quelque chose bloque ».

Puis supprime le dossier du téléchargement (`%LOCALAPPDATA%\Splitcraft-installation`), et vérifie que
`licence-a-activer.txt` a disparu. S'il est encore là, regarde si `licence.json` existe à côté : s'il existe, la licence
est active (la personne a pu coller sa clé elle-même dans Splitcraft) — supprime alors `licence-a-activer.txt` toi-même,
la clé ne doit pas y rester. Sinon, l'application n'a pas pu joindre le serveur de licence, elle réessaiera à sa prochaine
ouverture — dis-le à la personne.

### 8. Ce que tu dis à la personne à la fin

- Ce que tu as téléchargé : Splitcraft, sa version, la taille du fichier en Go, depuis le serveur de Splitcraft
  (splitcraft.app).
- Où l'application est rangée : le dossier des applications de son compte (`%LOCALAPPDATA%\Programs\Splitcraft`), avec un
  raccourci dans le menu Démarrer et un sur le Bureau.
- Splitcraft est installé et ouvert ; pour le rouvrir : le menu Démarrer, « Splitcraft », ou l'icône du Bureau.
- Le reste est comme sur Mac (étape 8 du Mac) : l'écran « Entre ta clé de licence », la page « Compte Claude », puis
  « Nouvelle vidéo » ; pour une mise à jour, elle te redonne la même phrase.

## Si quelque chose bloque

Lis le message d'erreur, cherche la cause sur cet ordinateur, corrige-la si elle relève de l'ordinateur, puis reprends
l'étape. Exemples de causes que tu peux régler : pas assez de place (propose à la personne ce qu'elle peut libérer, ne
supprime rien sans son accord), téléchargement coupé (relance, il reprend où il s'était arrêté), dossier Applications
absent ou protégé en écriture, application déjà ouverte, lien expiré.

Ce que tu ne règles pas toi-même :

- l'ordinateur refuse d'ouvrir l'application ;
- le journal dit `démarrage impossible` et la cause est dans Splitcraft, pas dans l'ordinateur ;
- la même étape échoue deux fois.

Dans ces cas, prépare un court rapport pour l'éditeur : le système (Mac : `sw_vers`, `uname -m` ; Windows :
`[Environment]::OSVersion.VersionString` et le type de processeur), l'étape, le message d'erreur, les trente dernières lignes
de `application.log` et de `moteur.log` (même dossier). Montre-le à la personne : c'est elle qui l'envoie à
contact@splitcraft.app.

## Autres ordinateurs

- Mac à puce Intel : pas de version. Dis-le et arrête-toi.
- PC Windows à puce ARM, ou Windows 32 bits : pas de version. Dis-le et arrête-toi.
- Linux : pas de version. Dis-le et arrête-toi.
