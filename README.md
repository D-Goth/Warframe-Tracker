# Warframe Tracker — D-Goth

**Français** | [English](#english)

Un outil de suivi de progression pour Warframe : un seul fichier HTML, sans installation, sans compte et sans serveur. Vos données restent dans votre navigateur.

Version actuelle : **9.0 — Tau** ([historique des versions](CHANGELOG.md))

![Accueil du tracker : arc en cours et progression par section](docs/captures/accueil.png)

## Fonctionnalités

### Accueil et statistiques

- Votre arc en cours, ce qu'il reste à gagner et les prochains objets à récupérer.
- Un tableau de bord global : frames, Primes, Honorias, liches, Incarnon, arcanes, fragments, Endo, ducats.
- Une carte de statistiques à télécharger en image, avec votre pseudo.

![Page Statistiques](docs/captures/statistiques.png)

### Farm

- **Arcs** : les Warframes, armes, arcanes et cosmétiques de chaque mise à jour, de La Nouvelle Guerre à Tau, avec les coûts et vos réserves de monnaie.
- **Planètes** : les frames qui se farment sur la carte stellaire, dans les zones ouvertes, au dojo ou en quête, avec les lieux et les chances d'obtention.
- **Prime Access** : l'accès en cours et ceux dont les reliques tombent encore.
- **Vault Prime** : toutes les Primes issues de reliques, en trois menus (Warframes, armes, compagnons et Archwing), avec les reliques de chaque pièce.
- **Baro Ki'Teer** : 219 objets avec leurs prix en ducats et en crédits.
- **Événements** : boutiques et récompenses des événements récurrents.

![Arcs, chacun avec sa couleur](docs/captures/farm-arcs.png)

![Vault Prime et reliques de chaque pièce](docs/captures/vault-prime.png)

### Arsenal

- **Liches** : armes Kuva, Principe et Coda, avec élément et bonus.
- **Incarnon** : évolutions I à V et rotation du Circuit.
- **Fragments d'Archonte** : stock, placement par Warframe et bonus choisis.

### Réputation

- **Packs de reliques** : combien de packs vous pouvez prendre, d'après vos réserves, vos médaillons, les 50 % reçus de l'allié, les zones ouvertes et les Essences d'Acier. Deux feuilles pour deux alliances.
- **Autres syndicats** : Loid, Arthur, les Irréductibles, l'Alliance de Fornax et le Glaive Pourfendeur.
- **Puces Pix** : niveaux de l'Archimédée Temporelle.

![Calcul des packs de reliques](docs/captures/packs-de-reliques.png)

### Collection

- **Honorias** : 222 titres, avec leur condition d'obtention.
- **Ayatan** : sculptures, étoiles et valeur en Endo.

### Recherche et apparence

- Une recherche dans tout le tracker, avec ou sans accents. Tapez une relique, par exemple « Axi C14 », pour voir tout ce qu'elle peut donner.
- Un bouton pour masquer ce qui est terminé.
- Une apparence au choix : fond d'écran, votre propre image, couleur d'accent, effet de verre et mode RGB.
- Une présentation adaptée au téléphone.

![Panneau Apparence, avec le mode RGB](docs/captures/apparence.png)

<img src="docs/captures/telephone.png" alt="Le tracker sur téléphone" width="280">

## Utilisation

1. Téléchargez [`WF-Tracker.html`](WF-Tracker.html).
2. Ouvrez-le dans un navigateur récent.
3. Cochez et saisissez : tout est enregistré automatiquement dans votre navigateur.

Pour voir le tracker rempli, importez [`warframe_tracker_Conf_Exemple.ini`](warframe_tracker_Conf_Exemple.ini) depuis « Données ». L'import remplace les valeurs déjà saisies : exportez d'abord les vôtres si vous utilisez déjà le tracker.

## Sauvegarde et mise à jour

Tout se trouve dans le bouton « Données » :

- **Exporter la sauvegarde (INI)** crée un fichier avec toute votre progression.
- **Importer une sauvegarde (INI)** la recharge, sur le même appareil ou sur un autre.
- **Vérifier les mises à jour** compare votre version à celle du dépôt.

Pour mettre à jour un fichier téléchargé :

1. Exportez votre sauvegarde.
2. Remplacez `WF-Tracker.html` par la nouvelle version.
3. Si vos données n'apparaissent pas, importez votre sauvegarde.

Les sauvegardes des versions précédentes restent compatibles.

Votre image de fond n'est pas incluse dans le fichier INI : elle reste sur l'appareil où vous l'avez choisie.

## Vie privée

Aucun compte, aucune publicité, aucun traqueur. Le tracker charge seulement sa police (Google Fonts) et son icône, et interroge GitHub quand vous vérifiez les mises à jour.

## Pour les développeurs

Le code tient dans un seul fichier, découpé en modules `<script id="mod-*">`. Les codes comme `[FRM-01]` renvoient à [`REFERENCES.md`](REFERENCES.md).

## Licence

Projet sous licence **CC BY-NC 4.0** (attribution, pas d'utilisation commerciale). Voir [LICENSE](LICENSE).

Warframe et ses contenus appartiennent à Digital Extremes. Ce projet est réalisé par un joueur et n'est pas affilié à Digital Extremes.

---

<a id="english"></a>

# Warframe Tracker — D-Goth (English)

[Français](#warframe-tracker--d-goth) | **English**

A progression tracker for Warframe in a single HTML file: no install, no account, no server. Your data stays in your browser. The interface is in French.

Current version: **9.0 — Tau** ([changelog, in French](CHANGELOG.md))

## Features

### Home and statistics

- Your current arc, what is left to earn and the next items to get.
- A global dashboard: frames, Primes, Honorias, liches, Incarnon, arcanes, shards, Endo, ducats.
- A stats card you can download as an image, with your player name.

### Farm

- **Arcs**: Warframes, weapons, arcanes and cosmetics from each update, from The New War to Tau, with costs and your currency stock.
- **Planets**: frames farmed on the star chart, in open worlds, in the dojo or through quests, with locations and drop chances.
- **Prime Access**: the current one and those whose relics still drop.
- **Prime Vault**: every Prime that comes from relics, in three menus (Warframes, weapons, companions and Archwing), with the relics for each part.
- **Baro Ki'Teer**: 219 items with ducat and credit prices.
- **Events**: shops and rewards from recurring events.

### Arsenal

- **Liches**: Kuva, Tenet and Coda weapons, with element and bonus.
- **Incarnon**: Evolutions I to V and Circuit rotation.
- **Archon Shards**: stock, placement per Warframe and chosen bonuses.

### Reputation

- **Relic packs**: how many packs you can buy, based on your standing, medallions, the 50% shared by the allied syndicate, open worlds and Steel Essence. Two sheets for two alliances.
- **Other syndicates**: Loid, Arthur, the Holdfasts, the Fornax Alliance and the Cleaving Glaive.
- **Pix Chips**: Temporal Archimedea levels.

### Collection

- **Honorias**: 222 titles and how to unlock them.
- **Ayatan**: sculptures, stars and Endo value.

### Search and appearance

- Search the whole tracker. Type a relic, such as "Axi C14", to see everything it can drop.
- Hide completed items.
- Choose your wallpaper, your own image, accent color, glass effect and RGB mode.
- A layout for phones.

## Usage

1. Download [`WF-Tracker.html`](WF-Tracker.html).
2. Open it in a recent browser.
3. Tick and type: everything is saved automatically in your browser.

To see the tracker filled in, import [`warframe_tracker_Conf_Exemple.ini`](warframe_tracker_Conf_Exemple.ini) from « Données ». Importing replaces the values you already entered, so export yours first if you already use the tracker.

## Backup and updates

Everything is under the « Données » (Data) button:

- **Exporter la sauvegarde (INI)** creates a file with all your progress.
- **Importer une sauvegarde (INI)** loads it back, on the same device or another one.
- **Vérifier les mises à jour** compares your version with this repository.

To update a downloaded file:

1. Export your backup.
2. Replace `WF-Tracker.html` with the new version.
3. If your data does not show up, import your backup.

Backups from earlier versions still work. Your wallpaper image is not part of the INI file: it stays on the device where you chose it.

## Privacy

No account, no ads, no trackers. The tracker only loads its font (Google Fonts) and its icon, and contacts GitHub when you check for updates.

## License

Licensed under **CC BY-NC 4.0** (attribution, non-commercial). See [LICENSE](LICENSE).

Warframe and its content belong to Digital Extremes. This is a player-made project, not affiliated with Digital Extremes.
