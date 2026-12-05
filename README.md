# 600 Emoji — Galerie hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 600_Emoji »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/600_Emoji/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 3 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web statique hors-ligne, navigable depuis le système de fichiers local (`file://`). Aucun framework, aucune dépendance réseau bloquante. HTML/CSS/JS pur en français.

## Ouverture

Double-cliquez sur `index.html` à la racine. Votre navigateur (Chrome, Firefox, Edge récent) ouvre la galerie.

## Structure

```
/index.html                  ← accueil racine (2 sections)
/image/index.html            ← hub des collections d'images
/image/A_Emoji/
    index.html               ← page 1 (50 fichiers)
    page-2.html              ← page 2 (50)
    page-3.html              ← page 3 (50)
    page-4.html              ← page 4 (50)
/image/B_Emoji/              ← idem 4 pages
/image/C_Emoji/              ← idem 4 pages
/musique/index.html          ← lecteur audio (7 MP3)
```

## Fonctionnalités

### Trois menus (sur chaque page)

1. **Menu principal** (`nav.main-menu`) — 11 liens vers les sections distantes de Pascal Delfosse, ouvrent dans un nouvel onglet.
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — 4 boutons :
   - **Musique** (gradient animé) : ouvre `/musique/index.html` dans une fenêtre séparée (480×380 px). Le nom de fenêtre est fixe (`lecteurMusique`), donc l'audio persiste entre les navigations.
   - **Police** : cycle entre 5 polices (calligraphique par défaut, Courier, Georgia, Trebuchet, Verdana). Persistance via `localStorage["font-idx"]`.
   - **Accueil** : retour à l'index racine (chemin relatif).
   - **Mode** : bascule clair/sombre. Persistance via `localStorage["theme"]`.

### Centrage horizontal — triple verrouillage

Les trois menus sont centrés par trois mécanismes superposés :

1. Règles CSS inline avec `!important` (sélecteurs `body > nav.X`).
2. Attributs `style=""` directement sur chaque élément.
3. Fonction JavaScript `lockCentering()` exécutée une seule fois au `DOMContentLoaded`, via `el.style.setProperty(k, v, 'important')` (jamais `cssText +=`, jamais de `MutationObserver`).

### Lightbox

Cliquez sur n'importe quelle image d'une galerie pour l'ouvrir en plein écran. Navigation :
- **Flèches gauche/droite** : image précédente / suivante.
- **Échap** : fermer.
- Clic en dehors de l'image ou bouton « Fermer » : fermer.

### Pagination

Dossier de plus de 50 fichiers → scission par pages de 50. Navigation « Précédent · 1 · 2 · 3 · 4 · Suivant ». La page courante est non-cliquable et mise en évidence.

## Ressources externes

Les CSS et favicons externes (`filedn.eu/...Site_Web/`) sont déclarés avec `onerror="this.remove()"` : si le réseau est indisponible, ils s'effacent silencieusement sans casser la page. Tout le style/JS nécessaire au fonctionnement est inliné dans chaque HTML.

**`script.js` distant exclu volontairement.** Audit pré-vol a révélé qu'il installe un `MutationObserver` sur `document.documentElement` (subtree + childList) et écrase `document.title` à partir de `location.pathname`. Comportements incompatibles avec une exécution `file://` locale et avec les règles dures de stabilité DOM. Le menu et les interactions ont été reproduits en HTML/JS inline équivalent.

**`menu.js` distant exclu volontairement.** Il exécute `header.innerHTML = menuContent + header.innerHTML`, ce qui détruirait les boutons de la barre d'outils.

## Test hors-ligne

1. Désactivez votre carte réseau (ou bloquez `filedn.eu` dans les DevTools).
2. Rechargez n'importe quelle page : le site reste fonctionnel (centrage, navigation, lightbox, musique, thème, police).
3. Seuls les styles cosmétiques distants et la favicon distante disparaissent — aucune erreur JavaScript bloquante.

## Récapitulatif chiffré

- **Médias indexés** : 607 (600 PNG dans `image/` + 7 MP3 dans `musique/`).
- **Pages HTML produites** : 15.
- **Collections** : 4 (A_Emoji, B_Emoji, C_Emoji, musique).
- **Liens cassés** : 0.
- **Pages orphelines** : 0.
- **Idempotence** : régénération produit fichiers identiques (md5 vérifié).

## Compatibilité

Chrome, Firefox, Edge — versions des deux dernières années. Encodage UTF-8 sans BOM. Chemins relatifs uniquement.
