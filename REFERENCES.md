# Références du code — Warframe Tracker 9.0

| Code | Module | Définition | Extrait |
|---|---|---|---|
| AYA-01 | mod-ayatan | Module Ayatan : sculptures et étoiles. | `const AYATAN_DATA = [` |
| AYA-02 | mod-ayatan | Récupération / sauvegarde des quantités | `function getEmptyCount(id) {` |
| AYA-03 | mod-ayatan | Étoiles | `function getCyan() {` |
| AYA-04 | mod-ayatan | Interface : ajuster étoiles (+/-) | `function adjStar(type, delta) {` |
| AYA-05 | mod-ayatan | Interface : saisie directe des étoiles | `function setStarFromInput(type, val) {` |
| AYA-06 | mod-ayatan | Interface : ajuster quantités (+/-) pour une sculpture | `function adjAyatan(id, field, delta) {` |
| AYA-07 | mod-ayatan | Interface : saisie directe pour une sculpture | `function setAyatanCount(id, field, val) {` |
| AYA-08 | mod-ayatan | Rendu principal | `function renderAyatan() {` |
| AYA-09 | mod-ayatan | Mise à jour des champs d'étoiles | `const cyanInput = document.getElementById("ayatan-cyan");` |
| BAR-01 | mod-baro | Module Baro Ki'Teer : catalogue du Voyageur du Néant. | `const BARO_CAT = [` |
| BAR-02 | mod-baro | Mods accrus et spéciaux. | `{` |
| BAR-04 | mod-baro | Armes Prisma, Vandal, Wraith et autres. | `{` |
| BAR-08 | mod-baro | Armures. | `{` |
| BAR-09 | mod-baro | Syandanas. | `{` |
| BAR-10 | mod-baro | Éphémères, badges et sceaux. | `{` |
| BAR-11 | mod-baro | Aspects Immortels. | `{` |
| BAR-12 | mod-baro | Rendu de Baro Ki'Teer, avec les ducats restants par catégorie. | `function rBaro() {` |
| DSH-08 | mod-dash | Incarnon : armes de rotation au niveau IV ou plus, par set. | `document.getElementById("dash-inc-rot-bars").innerHTML = INC_SET` |
| DSH-09 | mod-dash | Incarnon : répartition des armes permanentes par évolution. | `const niv = [0, 0, 0, 0, 0, 0];` |
| DSH-11 | mod-dash | Bilan de toutes les sections, base des statistiques. | `const ICI = (k) => (+g(k, 0) ? 1 : 0);` |
| DSH-12 | mod-dash | Paliers de titre, un tous les 10 %. | `const PALIERS = ["Initié", "Novice", "Disciple", "Chercheur", "C` |
| DSH-13 | mod-dash | Chiffres clés du tableau de bord. | `function chiffres(b) {` |
| DSH-14 | mod-dash | Rendu de l'accueil. | `function rAccueil() {` |
| DSH-15 | mod-dash | Rendu de la page Statistiques. | `function rDash() {` |
| DSH-16 | mod-dash | Graphiques des liches et des honorias. | `[[KW, "kuva", "dash-ch-k"], [PW, "principe", "dash-ch-p"], [CW, ` |
| DSH-17 | mod-dash | Carte de statistiques en image, créée dans le navigateur. | `async function carteStats() {` |
| EVT-01 | mod-ev | Arcanes ×21 (arc:true = stepper) | `{ id: "jd_0",  nm: "Tempo",                  cost: 2,  arc: true` |
| EVT-02 | mod-ev | Items via clans | `{ id: "jd_30", nm: "Sceau de Clan Doré",        cost: 15 },` |
| EVT-03 | mod-ev | Fragments d'Archonte (1× chacun) | `{ id: "jd_35", nm: "Fragment d'Archonte Écarlate",  cost: 100 },` |
| EVT-04 | mod-ev | Éphéméras | `{ id: "jd_38", nm: "Ephemera Aspirus",              cost: 40  },` |
| EVT-05 | mod-ev | Récompenses Honoria / Décos | `{ id: "jd_41", nm: "Honoria Particule Volatile",    cost: 100 },` |
| EVT-06 | mod-ev | Stalker | `{ id: "jd_43", nm: "Aspect Lacéra Mépris",          cost: 30  },` |
| EVT-07 | mod-ev | Armes / Décos / Scènes | `{ id: "jd_55", nm: "Sceau Ventre de la Bête",       cost: 15  },` |
| EVT-08 | mod-ev | PALETTES COULEURS | `{ id: "dd_00", nm: "Palette Plage", cost: 50 },` |
| EVT-09 | mod-ev | MODS | `{ id: "dd_02", nm: "Bouclier Electromagnétique", cost: 140 },` |
| EVT-10 | mod-ev | BALLONS & PELUCHES | `{ id: "dd_11", nm: "Ballon Peluche", cost: 230 },` |
| EVT-11 | mod-ev | ASPECTS (Skins : Armes & Objets) | `{ id: "dd_20", nm: "Aspect de Bubonico de l'Aube", cost: 250 },` |
| EVT-12 | mod-ev | SCENES | `{ id: "dd_31", nm: "Scène de Bataille d'Eau", cost: 490 },` |
| EVT-13 | mod-ev | BADGES / SCEAUX | `{ id: "dd_33", nm: "Sceau Bataille d'Eau", cost: 175 },` |
| EVT-14 | mod-ev | POSTERS / AFFICHES | `{ id: "dd_41", nm: "Poster Bataille d'Eau Style Chill", cost: 17` |
| EVT-15 | mod-ev | GESTES / EPHEMERAS | `{ id: "dd_44", nm: "Ephemera Bataille d'eau", cost: 1 },` |
| EVT-16 | mod-ev | GLYPHES | `{ id: "dd_50", nm: "Glyphe Communautaire Grendel Bataille d’Eau"` |
| EVT-17 | mod-ev | HONORIA | `{ id: "dd_70", nm: "Honoria Sur Cette Plage d’Une Terre", cost: ` |
| EVT-18 | mod-ev | SYANDANA / SUGATRA | `{ id: "dd_75", nm: "Syandana Samia Towsun", cost: 350 },` |
| EVT-19 | mod-ev | ARMES | `{ id: "dd_80", nm: "Furax Wraith - Schéma", cost: 120 },` |
| EVT-20 | mod-ev | AUTRES | `{ id: "dd_85", nm: "Scène Du Relais d'Hydroid", cost: 490 },` |
| EVT-21 | mod-ev | Event : Fléau Céleste (Celestial Flare) – tous les 2 ans environ | `const EV_CD = [` |
| EVT-22 | mod-ev | Event : Nights Of Naberus (Halloween) | `const EV_NB = [` |
| EVT-23 | mod-ev | Event : Tennobaum (Noël) | `const EV_TB = [` |
| EVT-24 | mod-ev | Fonctions utilitaires. | `function adjJadeArc(k, d) {` |
| EVT-25 | mod-ev | evCurrRow : champ "X possédés" avec +/- | `function evCurrRow(label, key, curr) {` |
| EVT-26 | mod-ev | evSummary : bande de résumé | `function evSummary(needed, have, unit) {` |
| EVT-27 | mod-ev | evCollapse : panneau repliable | `function evCollapse(id, title, sub, col, owned, total, bodyHtml)` |
| EVT-28 | mod-ev | Rendu principal des événements. | `function rEv() {` |
| EVT-30 | mod-ev | 2. JADE (arcanes ×21 + items 1×) | `const jadePV = +g('ev__jade_pv', 0);` |
| EVT-31 | mod-ev | Stepper compact sur une ligne, style num-wrap | `jadeArcH += '<div class="ev-row" style="align-items:center;gap:6` |
| EVT-32 | mod-ev | Liste des événements : monnaie, préfixe de clé, objets. | `const EV_LISTES = [` |
| EVT-33 | mod-ev | Objet possédable en plusieurs exemplaires (arcanes, etc.) — stepper plafonné à 21 | `const have = Math.min(21, +g(k, 0));` |
| EVT-34 | mod-ev | Opération Atramentum, avec les prix en Lambeaux de Cauchemars. | `{ id: "at_0", nm: "Ephemera Primatura", cost: 65 },` |
| EVT-35 | mod-ev | Fléau Céleste : Provisions d'Opération. Le rang requis est entre parenthèses. | `{ id: "ps_0", nm: "Fosfor Blau (Schéma)", cost: 250 },` |
| EVT-36 | mod-ev | Tennobaum 2026 : paliers de cadeaux de la communauté, sans prix. | `{ id: "tn_0", nm: "20 000 cadeaux — Glyphe Communautaire Brysko ` |
| FRM-01 | mod-farm | Clé de sauvegarde d'un objet : `k` si présent, sinon le nom. Un objet avec `k` peut être renommé sans perdre sa case. | `const farmKey = (p) => p.k \|\| p.n.replace(/[^a-z0-9]/gi, "_");` |
| FRM-02 | mod-farm | Arc 2 — LUA'S PREY (Nov 2022) | `{` |
| FRM-03 | mod-farm | Arc 3 — CITRINE'S LAST WISH (Fév 2023) | `{` |
| FRM-04 | mod-farm | Arc 4 — DUVIRI PARADOX (Avril 2023) | `{` |
| FRM-05 | mod-farm | Arc 5 — ABYSS OF DAGATH (Oct 2023) | `{` |
| FRM-06 | mod-farm | Arc 6 — DANTE UNBOUND (Mars 2024) | `{` |
| FRM-07 | mod-farm | Arc 7 — JADE SHADOWS (Juin 2024) | `{` |
| FRM-08 | mod-farm | Arc 8 — KOUMEI AND THE FIVE FATES (Oct 2024) | `{` |
| FRM-09 | mod-farm | Arc 9 — 1999 / HÖLLVANIA (Déc 2024) | `{` |
| FRM-10 | mod-farm | Arc 10 — THE ISLE WEAVER (Juin 2025) | `{` |
| FRM-11 | mod-farm | Arc 11 — THE VALLIS UNDERMIND (Oct 2025) | `{` |
| FRM-12 | mod-farm | Arc 12 — THE OLD PEACE : LA TRIADE DU DIABLE (Déc 2025) | `{` |
| FRM-13 | mod-farm | Arc 13 — L'OMBROMANE / THE SHADOWGRAPHER (Mars 2026) | `{` |
| FRM-14 | mod-farm | Arc 14 — JADE SHADOWS : CONSTELLATIONS (Juin 2026) | `{` |
| FRM-15 | mod-farm | Arc 15 — ICE BLADE OF NARIN (Sept 2026) | `{` |
| FRM-16 | mod-farm | Arc Alliance de Fornax. | `{` |
| FRM-17 | mod-farm | Arc Glaive Pourfendeur (Perita). | `{` |
| FRM-18 | mod-farm | Arc boutique en Jetons (Helamek), décorations comprises. | `{` |
| FRM-19 | mod-farm | Arc 1 — NEW WAR : VEILBREAKER (Sep 2022) | `{` |
| FRM-21 | mod-farm | Section 1 | `[` |
| FRM-22 | mod-farm | Section 2 | `[` |
| FRM-23 | mod-farm | Prix affiché : texte libre, Rania / Belric, Émeraude / Écarlate ou monnaie simple. | `function coutDe(fb, p, q) {` |
| FRM-26 | mod-farm | État d'un arc : objets, reste après réserve, pourcentage. | `function etatArc(arc) {` |
| FRM-28 | mod-farm | Section repliable d'un arc ou d'une planète. | `function pliArc(arc, ouvert) {` |
| FRM-29 | mod-farm | Réserves de monnaie d'un arc. | `function reserves(arc) {` |
| FRM-31 | mod-farm | Blocs personnalisés | `const cu = Array.isArray(g("farm_customs", [])) ? g("farm_custom` |
| FRM-32 | mod-farm | Arc Murmures dans les Murs (Cavia). | `{` |
| FRM-33 | mod-farm | Arc La Nouvelle Guerre : Caliban, armes et mods Narmer. | `{` |
| FRM-34 | mod-farm | Arc Les Anges du Zariman : Gyre, armes, arcanes, scènes. | `{` |
| FRM-35 | mod-farm | Frames des planètes, zones ouvertes, missions spéciales, dojo et quêtes. | `const PLANETES = [` |
| FRM-36 | mod-farm | Ordre des arcs, boutiques de syndicat à part, arc en cours. | `const ARCS = FARCS.filter((a) => !a.synd);` |
| FRM-37 | mod-farm | Rendu des planètes et des boutiques de syndicat. | `function rPlanetes() {` |
| FRM-38 | mod-farm | Exemplaires restants d'un objet. | `function resteDe(fb, p) {` |
| FRM-39 | mod-farm | Ligne d'un objet : case ou quantité, nom, détail, prix. | `function ligneFarm(fb, p) {` |
| FRM-40 | mod-farm | Totaux d'une liste de blocs. | `function sommes(liste) {` |
| HON-01 | mod-hon | Clé de sauvegarde d'une Honoria, même principe que FRM-01. | `const honKey = (h) => "hon__" + h.cat + "__" + (h.k \|\| h.nm.repl` |
| HON-02 | mod-hon | Début des honorias « Divers ». | `{ cat: "Divers", k: "Ack_Ack", nm: "Ack-Ack", pos: "Préfixe", co` |
| HON-03 | mod-hon | Rendu des honorias par catégorie. | `function rHon() {` |
| INC-01 | mod-incarnon | Module Incarnon Genesis. Choix par arme : évo II = A/B ; évos III, IV et V = A/B/C. | `const INC_SETS = [` |
| INC-02 | mod-incarnon | Colonne de gauche : tableau des armes. | `if (!el \|\| !ep) return; // [INC-02]` |
| INC-03 | mod-incarnon | Sélecteur d'évolution (0 à 5). | `: "var(--grey2)"; // [INC-03]` |
| INC-04 | mod-incarnon | Atout II, affiché à partir de l'évolution 2. | `"</div>"; // [INC-04]` |
| INC-05 | mod-incarnon | Atout III, affiché à partir de l'évolution 3. | `: '<span style="color:var(--grey2);font-size:13px">—</span>'; //` |
| INC-06 | mod-incarnon | Atout IV, affiché à partir de l'évolution 4. | `: '<span style="color:var(--grey2);font-size:13px">—</span>'; //` |
| INC-07 | mod-incarnon | Atout V, affiché à partir de l'évolution 5. | `const p5arr = w.p5 && w.p5.length > 0 ? w.p5 : null;` |
| INC-08 | mod-incarnon | Panneau fixe de droite : builds actifs. | `el.innerHTML = tout; // [INC-08]` |
| LOK-01 | mod-look | Fonds d'écran dessinés. | `const FONDS = {` |
| LOK-02 | mod-look | Apparence d'origine. RGB éteint par défaut. | `const LOOK = { fond: "arcs", accent: "#ff1654", flou: 4, op: 52,` |
| LOK-03 | mod-look | Applique l'apparence enregistrée. | `function appliquerLook() {` |
| LOK-04 | mod-look | Panneau Apparence. | `function rReglages() {` |
| LOK-05 | mod-look | Image de l'utilisateur : réduite puis gardée dans le navigateur, absente de l'INI. | `async function importerFond(fichier) {` |
| MAJ-01 | mod-update | Version de l'application, lue dans &lt;meta name="version"> : rien à modifier dans le script. | `let APP_VERSION = "0";` |
| MAJ-02 | mod-update | Conversion des données en texte INI, et retour. Partagée avec l'export et l'import. | `function exportIniToString() {` |
| MAJ-03 | mod-update | Recherche de mise à jour : lit version.json (champs version et changelog) et le compare à la version locale. | `async function checkForUpdate() {` |
| MAJ-04 | mod-update | Compare le numéro placé avant le premier espace. | `const parseVer = (str) => parseFloat((str \|\| "0").split(" ")[0])` |
| MAJ-05 | mod-update | Sauvegarde des données | `localStorage.setItem("pending_update_ini", exportIniToString());` |
| MAJ-06 | mod-update | Rechargement de la page : GitHub Pages sert alors la nouvelle version. | `window.location.reload(true);` |
| MAJ-07 | mod-update | Restauration des données après une mise à jour. Appelée au chargement (mod-ui), avant renderAll(). | `function restoreAfterUpdate() {` |
| MAJ-08 | mod-update | Petit délai avant l'alerte, le temps que la page s'affiche. La fonction renvoie true si renderAll() est déjà fait. | `setTimeout(() => {` |
| PAC-04 | mod-pa | Kullervo Prime Access. | `{` |
| PAC-05 | mod-pa | PA initiaux | `const PA_INIT = [` |
| PAC-06 | mod-pa | Liste des Prime Access, du plus récent au plus ancien. | `function getAllPAs() {` |
| PAC-07 | mod-pa | Rendu principal | `function rPA() {` |
| PAC-08 | mod-pa | PA EN COURS | `let curH = "";` |
| PAC-09 | mod-pa | HISTORIQUE | `const others = allPAs.filter(pa => pa.id !== currId);` |
| PAC-10 | mod-pa | Formulaire d'ajout dynamique. Structure temporaire : tableau d'items en cours de saisie | `let _paItems = [{ nm: "", parts: [{ part: "", relic: "", tier: "` |
| PAC-11 | mod-pa | Filtrer les parties vides | `const items = _paItems` |
| PAC-12 | mod-pa | Reset formulaire | `document.getElementById("apa-name").value = "";` |
| PAC-13 | mod-pa | Prime Access Yareli, Caliban et Gyre, encore farmables. | `{` |
| PAC-14 | mod-pa | Historique des Prime Access, à cocher directement. | `histH = others.map((pa) => {` |
| STA-01 | mod-state | Reprise des sauvegardes antérieures à la 8.2 : reporte les cases des doublons supprimés. S'exécute une seule fois. | `function migrer() {` |
| STA-02 | mod-state | Échappement HTML des textes et pourcentage arrondi vers le bas. | `const att = (t) => String(t).replace(/&/g, "&amp;").replace(/"/g` |
| STA-03 | mod-state | Passe un titre en capitales vers une casse normale, à l'affichage seulement. | `function casse(t) {` |
| STA-04 | mod-state | Section repliable commune à toutes les pages : titre, détail, barre, compteur. L'état ouvert est mémorisé. | `function pli(k, ouvert, titre, detail, col, n, tot, corps) {` |
| STA-05 | mod-state | Ouverture et fermeture des sections repliables. | `document.addEventListener("click", (e) => {` |
| STA-06 | mod-state | Un clic sur toute la ligne coche sa case. | `const l = e.target.closest(".fb-row,.hon-item,.ev-row,.pa-part")` |
| STA-07 | mod-state | Sauvegarde dans le navigateur, avec message si l'espace manque. | `function saveAll() {` |
| STA-08 | mod-state | Rend le focus clavier à la case cochée après un nouveau rendu. | `document.addEventListener("change", (e) => {` |
| STA-09 | mod-state | Sauvegarde immédiate à la fermeture de la page. | `window.addEventListener("pagehide", () => _t && saveAll());` |
| STA-10 | mod-state | Éclaircit une couleur trop sombre pour rester lisible en texte. | `function lisible(c) {` |
| SYN-01 | mod-syndic | Syndicats sans packs de reliques. | `const SPE = [` |
| SYN-02 | mod-syndic | Objets échangés contre de la réputation : cartes de Portau, spécimens rares. | `fornax: {` |
| SYN-04 | mod-syndic | Boutiques / Articles des Syndicats (échanges de réputation) | `const SPE_SHOP = {` |
| SYN-05 | mod-syndic | Loid — Sanctum Anatomica (Vocas + échanges) | `loid: {` |
| SYN-06 | mod-syndic | Arthur — The Hex / Höllvania (1999) | `arthur: {` |
| SYN-07 | mod-syndic | Zariman — Irréductibles | `zariman: {` |
| SYN-09 | mod-syndic | Ajuste la quantité d'un article de boutique. | `function adjShop(k, d) {` |
| SYN-10 | mod-syndic | Construit le bloc boutique d'un syndicat. | `function boutiqueSy(id, pre) {` |
| SYN-14 | mod-syndic | Alliés des six syndicats principaux. | `const ALLIES = { loka: "perrin", perrin: "loka", vr: "ma", ma: "` |
| SYN-15 | mod-syndic | Réserve d'un syndicat : saisie, ou déduite du rang. | `function stockDe(k) {` |
| SYN-16 | mod-syndic | Total = réserve + médaillons + 50 % de l'allié. Réserve à 0 : 50 % de tout le stock de l'allié. Réserve saisie : 50 % de ses médaillons seulement. | `function calcSynd(pre) {` |
| SYN-17 | mod-syndic | Packs des zones ouvertes et de Teshin (15 Essences d'Acier le pack, 25 packs par semaine au plus). | `SEC.forEach((sy) => {` |
| SYN-18 | mod-syndic | Saisie directe et boutons + et − des syndicats. | `function saisieSy(k, f, val) {` |
| SYN-19 | mod-syndic | Rendu des pages Packs de reliques et Autres syndicats. | `function rSynd() {` |
| SYN-20 | mod-syndic | Mise à jour des totaux sans perdre la saisie en cours. | `function majSynd() {` |
| UIX-01 | mod-ui | Restauration après mise à jour, avant le premier rendu. | `const didRestore = restoreAfterUpdate();` |
| UIX-02 | mod-ui | Menu : cinq groupes et leurs pages. | `const MENU = [` |
| UIX-03 | mod-ui | Navigation, avec adresse et bouton Retour du navigateur. | `function aller(id, plie) {` |
| UIX-04 | mod-ui | Pourcentages du menu. | `function majMenu() {` |
| UIX-05 | mod-ui | Recherche dans toutes les pages, sans tenir compte des accents. | `const LIGNES = ".fb-row,.hon-item,.ev-row,.pa-part,.shop-row,#p-` |
| UIX-06 | mod-ui | Masquer ce qui est terminé. | `function basculerMasquer(v) {` |
| UIX-07 | mod-ui | Ouverture des panneaux Apparence et Données. | `function ouvrir(id) {` |
| UIX-08 | mod-ui | Suit les nouveaux rendus pour mettre à jour le menu. | `let t;` |
| VLT-01 | mod-pa | Légendes Prime : pièces, reliques et tiers. | `const VAULT = [` |
| VLT-02 | mod-pa | Liste complète (base + ajouts), clé de sauvegarde et compte des pièces trouvées. | `const getVault = () => [...VAULT, ...(Array.isArray(g("vault_lis` |
| VLT-03 | mod-pa | Rendu des trois pages du Vault. | `function rVault() {` |
| VLT-04 | mod-pa | Suppression d'une Prime ajoutée à la main, avec ses cases. | `function removeVault(id) {` |
| VLT-05 | mod-pa | Masque nom, date et « PA en cours » quand la destination est le Vault. | `function togDest() {` |
| VLT-06 | mod-pa | Enregistrement du formulaire vers le Vault, puis remise à zéro. | `if (vault) {` |
| VLT-07 | mod-pa | Ouvre le formulaire d'ajout réglé sur le Vault. | `function ajouterVault() {` |
| VLT-08 | mod-pa | Primes du Vault et Primes toujours disponibles, avec leurs reliques. | `{ id: "lavos_prime", nm: "Lavos Prime", src: "vault", date: "202` |
| VLT-09 | mod-pa | Classement : Warframes, armes, compagnons et Archwing. | `const COMPAGNONS = new Set(["carrier_prime", "wyrm_prime", "heli` |
| VLT-10 | mod-pa | Origine des Primes : Vault, Légendes Prime, hors du Vault, ajouts de l'utilisateur. | `const SOURCES = [` |

## Codes retirés en 9.0

Ces numéros ne seront pas réutilisés : AYA-10, CSS-01, CSS-02, CSS-03, DSH-01, DSH-02, DSH-03, DSH-04, DSH-05, DSH-06, DSH-07, DSH-10, FRM-24, FRM-25, FRM-27, FRM-30, HTM-01, HTM-02, HTM-03, SYN-03, SYN-08, SYN-11, SYN-12, SYN-13.
