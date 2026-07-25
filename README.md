# StreamUp : Simple Poll - Twitch Widget

Affiche les sondages Twitch pendant le stream : le titre, les choix, les barres qui bougent
en direct, et le gagnant mis en avant à la clôture. Ça se branche sur Streamer.bot, qui reçoit
les événements de sondage depuis Twitch.

Ce n'est pas un widget StreamElements. C'est un fichier HTML à ajouter comme source Navigateur
dans OBS.

## Par où commencer

Tout se passe ici : **https://github.com/Kick4xe/streamup-simple_poll-twitch_widget**

**Le configurateur en ligne** (pour régler l'apparence et fabriquer votre adresse) :
https://kick4xe.github.io/streamup-simple_poll-twitch_widget/configurateur.html

**Pour l'overlay, il faut télécharger les fichiers.** Bouton vert **Code** > **Download ZIP**
sur le dépôt, puis décompressez où vous voulez sur votre PC.

Contrairement à mon overlay musique, celui-ci **ne peut pas s'utiliser directement depuis une
adresse en ligne** : il a besoin de parler à Streamer.bot sur votre machine, et les navigateurs
refusent ce genre de connexion depuis une page https. L'explication complète est un peu plus
bas. Le configurateur, lui, s'utilise en ligne sans problème.

Ensuite : réglez l'apparence dans le configurateur, copiez ce qui vient après le nom du fichier
(la partie qui commence par `?`), et collez-la à la suite du chemin de votre fichier local dans
OBS.

## Avant de commencer

Il faut deux choses côté Streamer.bot :

1. Streamer.bot connecté à Twitch avec le compte du streamer (c'est ce compte qui reçoit les
   événements de sondage).
2. Le serveur WebSocket activé : onglet Servers/Clients, WebSocket Server, avec Auto Start.
   Par défaut c'est `127.0.0.1` sur le port `8080`. Si vous changez le port, indiquez-le dans
   l'adresse de l'overlay avec `?port=`.

## Un point important sur l'hébergement

Cet overlay parle à Streamer.bot par une connexion locale non chiffrée. Les navigateurs
refusent ce genre de connexion depuis une page en https. Donc **gardez le fichier en local**
dans OBS (source Navigateur, case « Fichier local » cochée) : mis en ligne, il risque de ne
plus rien recevoir.

Si vous voulez quand même tester en ligne, ouvrez-le avec `?debug=1` : il affiche clairement
si la connexion est bloquée. Le configurateur, lui, peut être hébergé sans problème, il ne se
connecte à rien.

C'est la différence avec mon overlay musique, qui peut vivre en ligne parce qu'il parle
directement à Spotify en https. Ici, les sondages passent forcément par Streamer.bot.

## Mise en place dans OBS

1. Source Navigateur, cochez « Fichier local », choisissez `poll-overlay.html`.
2. Mettez une taille large (par exemple 1200 × 400), le panneau se centre tout seul.
3. Décochez « Arrêter la source lorsqu'elle n'est pas visible ».

Le fond est transparent, seul le panneau s'affiche.

## Régler l'apparence

Ouvrez `configurateur.html` : vous réglez tailles, couleurs, police et contenu, l'aperçu se met
à jour, et l'adresse à coller dans OBS se construit toute seule. Quatre styles préréglés servent
de point de départ.

Si vous préférez le faire à la main, tout passe par l'adresse :

| Paramètre | Ce que ça fait |
|---|---|
| `?w=900` | Largeur maximale du panneau |
| `?titlesize=30` | Taille du titre |
| `?labelsize=20` | Taille des intitulés de choix |
| `?barheight=22` | Hauteur des barres |
| `?radius=18` | Arrondi des coins |
| `?compact=1` | Version resserrée (moins de marges) |
| `?shadow=0` | Sans ombre portée |
| `?accent=RRGGBB` | Couleur des barres |
| `?winner=RRGGBB` | Couleur du gagnant |
| `?text=RRGGBB` | Couleur des textes |
| `?panel=RRGGBB` + `?panelalpha=0.9` | Fond du panneau |
| `?font=Inter` | Police (Google Fonts) |
| `?percent=0` | Masquer les pourcentages |
| `?counts=0` | Masquer le nombre de votes |
| `?rewards=0` | Ne pas compter les votes en points de chaîne |
| `?hideAfter=8000` | Délai avant masquage après la clôture (ms) |
| `?host=` / `?port=` | Adresse du serveur WebSocket |
| `?debug=1` | Panneau de diagnostic |
| `?test=1` | Faux sondages en boucle, sans Streamer.bot |

Exemple : `poll-overlay.html?compact=1&w=700&accent=00B4FF`

## Le mode test

Avec `?test=1`, un faux sondage tourne en boucle : création, barres qui montent, gagnant, puis
masquage, et ça recommence. Pratique pour placer et dimensionner l'overlay sans lancer un vrai
sondage sur la chaîne.

## Quand ça ne marche pas

Ouvrez l'overlay avec `?debug=1`. Le panneau affiche la version du fichier, le mode, l'état de
la connexion, le nombre d'événements reçus et le dernier message brut.

- « BLOQUÉ » : vous avez ouvert une version hébergée en https. Repassez en fichier local.
- « DÉCONNECTÉ » : le serveur WebSocket de Streamer.bot n'est pas démarré, ou pas sur ce port.
- Connecté mais rien à l'écran pendant un sondage : vérifiez que Streamer.bot est bien connecté
  au compte du streamer. Le message brut, s'il arrive, s'affiche dans le panneau.
- Vous venez de modifier le fichier et rien ne change : c'est le cache. Dans OBS, faites
  « Actualiser le cache de la page en cours » sur la source.

Un mot sur la lecture des données : la structure exacte envoyée par Streamer.bot pour les
sondages n'est pas documentée. Le fichier accepte donc plusieurs orthographes de champs
(`votes`, `Votes`, `totalVotes`…) pour éviter de casser à la première variation. Si un jour
rien ne s'affiche alors que les événements arrivent, le mode debug montre le message brut et
il suffit d'ajouter le nom manquant.

## Crédits

Un projet **StreamUp**, par **Kickaxe** (Jérémy) · [twitch.tv/kick4xe](https://twitch.tv/kick4xe) · 2026

Partagé à titre personnel, pour des proches et pour les personnes accompagnées via StreamUp.
Si vous le repartagez, gardez la mention d'origine.
