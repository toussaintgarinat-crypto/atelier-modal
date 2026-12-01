# Atelier modal — solfège & improvisation (piano / guitare)

**Atelier modal** est une application web (installable, utilisable hors ligne) pour apprendre la
théorie modale et travailler l'improvisation sur piano et guitare. Elle fonctionne sans serveur ni
dépendance : du HTML, du CSS et du JavaScript pur. Interface en **français et en anglais** (bouton FR / EN dans l'en-tête ; la langue du navigateur est utilisée par défaut).

La page [Pourquoi Atelier modal ?](pourquoi.html) résume la proposition de valeur en un coup d'œil.

## Ce que fait l'application

### Explorer les gammes et les modes
- Choisis une tonalité (majeure ou mineure) et visualise la gamme sur un **clavier de piano** et un
  **manche de guitare** (vue piano, guitare ou duo), avec diagrammes d'accords pour la guitare.
- Onglet **Modes** : lydien, ionien, mixolydien, dorien, éolien, etc., ainsi que les gammes mineure
  mélodique, mineure harmonique et blues. Chaque mode indique sa **note caractéristique** et un
  conseil d'improvisation pour le faire sonner.
- Bascule **Majeur / Mineur** dans l'en-tête : en mineur, la rangée de tonalités part de la relative de Do (**La mineur**, puis
  Si♭m, Si m, Do m…) ; passer de l'un à l'autre déplace la tonique sur la relative (Do ↔ La).
- Bandeau **Modes du mineur harmonique** (même tonique) : les sept modes — mineur harmonique, locrien ♮6, ionien ♯5, dorien ♯4,
  phrygien dominant, lydien ♯2, ultralocrien (♭♭7) — avec leur gamme parente.
- Onglet **Exercices** : en mode mineur, gammes en position (naturelle, harmonique, mélodique), arpèges m et m7, séquences,
  et double-stops en tierces (le long et en travers du manche).
- Notation au choix : **Do Ré Mi**, **C D E** ou **degrés** (1, ♭3, 5…).

### Comprendre l'harmonie
- Onglet **Harmonie** : accords de la tonalité en **triades ou en accords de septième** (maj7, m7, 7, m7♭5) pour les 12 tonalités, majeures ou mineures, accords par tonalité,
  cycle des quartes, substitutions et explications du « pourquoi » d'un enchaînement.
- Écoute des accords en **plaqué, arpège** ou accords tenus, avec exploration libre.

### Jouer avec un orchestre
- Sur les onglets **Grilles** et **Morceaux**, la carte **🥁 Orchestre** fait jouer la grille par une **basse, un piano et une
  batterie** générés en direct (huit styles : swing, ballade, valse jazz, bossa nova, samba, pop rock, funk, shuffle).
  Les sons (banque SoundFont de 4,7 Mo) ne sont téléchargés qu'à la première utilisation, puis gardés hors ligne.
- **Modes de travail** : boucle sur une mesure, un groupe de mesures ou une section ; **tour des 12 tonalités** (une quarte, un
  demi-ton ou un ton de plus à chaque chorus) ; **tempo qui monte** de quelques BPM à chaque chorus ; nombre de chorus au choix.
- **Retirer un instrument** : basse, piano (ou guitare selon le style) et batterie se coupent d'un appui, avec un réglage de volume pour chacun — pratique pour jouer soi-même la partie retirée.
- **Raccourcis clavier** : `Espace` lancer / arrêter, `↑` `↓` tempo ±5, `←` `→` tonalité ± demi-ton, `L` supprimer la boucle.
- **Import iReal Pro** (onglet Morceaux) : on colle un lien `irealb://` ou une playlist entière ; les morceaux deviennent des
  morceaux Atelier modal (reprises et fins déroulées), jouables avec l'orchestre.

### Jouer sur des grilles d'accords
- Onglet **Grilles** : progressions prêtes à l'emploi (Pop/Rock I-V-vi-IV, Soul I-vi-ii-V, vamps
  dorien et lydien…) lues en **boucle** avec synthèse sonore intégrée (aucun fichier audio).
- Change la couleur d'un accord sur place, vois quelle gamme jouer dessus, et improvise par-dessus.

### Créer et gérer ses morceaux
- Onglet **Morceaux** : crée tes propres morceaux, section par section, avec accords écrits en degrés,
  donc **transposables** d'un clic (par demi-ton, carte « Transposer ») et **modulables par section**
  (chaque section peut avoir sa propre tonalité, par demi-tons ou en choisissant la tonalité).
- **Zoom des sections** (grille et portée) et saisie ligne par ligne, « système par système ».
- **Voix « Thème »** : une mélodie par section, jouée par-dessus les accords.
  - Saisie **en touchant la portée**, avec un **clavier à l'écran flottant** et déplaçable (durées,
    silences, curseur, effacement, touches noires, notes empilées pour écrire des accords).
  - **Clic droit ou appui long** pour retirer une note ; saisie texte possible (`G4:3 Bb4:1 | …`).
  - Une mesure est ajoutée automatiquement en fin de section ; accords proposés pour la mesure.
- **Plusieurs voix par section** : contrechant, basse, instruments, chacune sur sa **portée** avec la
  clé de ton choix (Sol, Fa, Ut 3, Ut 4) et son instrument. Les accords s'écrivent au-dessus de la
  portée du thème (ou sur une portée d'accords à part, façon recueil de jazz).
- **Outil Arranger** : répartir les accords sur des mesures, **harmoniser le thème**, échanger les lignes
  entre portées.
- **Playlists** de morceaux et de partitions : lecture enchaînée, tonalité de lecture au choix,
  **renommage** d'un élément directement depuis la liste.
- **Extraits** : envoie vers une playlist des mesures d'un morceau ou une zone découpée d'une photo.

### Partition imprimable et export par instrument
- **Export PDF / impression** d'un morceau : accords, thème, tonalité de chaque section.
- **Export d'une partie par instrument** (avec les accords) : choisis la portée, la première et la
  dernière mesure, ou le morceau en entier.

### Analyser une partition ou une grille
- **Analyse par photo** : prends en photo une grille d'accords ; un modèle de vision (via
  [OpenRouter](https://openrouter.ai), OpenAI, Google Gemini, OpenCode Go ou toute API compatible OpenAI, avec ta propre clé, stockée seulement sur ton appareil) lit les
  accords. Lecture automatique si la clé est réglée, résultat analysé **accord par accord**.
- Saisie manuelle possible, sans aucune clé. Un bouton photo dans Morceaux mène directement à l'analyse,
  et le résultat peut être enregistré, joué dans une autre tonalité ou partagé.

### Partitions (photos et PDF)
- Onglet **Partitions** : garde tes photos et PDF tels quels, séparés des morceaux.
- **Visionneuse PDF** page par page, accès direct à une page, défilement pendant le découpage.
- **Découpage** d'une zone (photo ou PDF) pour en extraire une partie, ajoutable à une playlist.
- Ouvrir, renommer, partager (menu de partage du téléphone), télécharger, supprimer.
- Les fichiers restent **sur l'appareil** (IndexedDB), jamais envoyés ailleurs.

### Partager et sauvegarder
- **Partage** d'un morceau par **QR code ou lien**, et réception (scan, collage d'un lien, import).
- **Sauvegarde ZIP ou dossier** (clé USB, mail…) avec **import** : morceaux, playlists, partitions.
- **Google Drive** (accès limité aux fichiers créés par l'application, portée `drive.file`) :
  - sauvegarde **sélective** (tu choisis ce qui part) ;
  - partitions écrites en **PDF**, **un PDF par instrument, avec les accords** ;
  - partitions récupérées **à la demande**.

## Licence et crédits
Atelier modal est distribué sous **GNU AGPL v3 ou ultérieure** (voir [`LICENSE`](LICENSE)), parce qu'il intègre le moteur
d'accompagnement d'[OpenStand](https://github.com/canbmaj7/openstand) (AGPL-3.0-or-later). Le code source complet est ce dépôt.

- [OpenStand](https://github.com/canbmaj7/openstand) — moteur d'accompagnement, styles, import iReal Pro (AGPL-3.0-or-later)
- [SpessaSynth](https://github.com/spessasus/spessasynth_lib) de spessasus — synthétiseur SoundFont (Apache-2.0)
- [GeneralUser GS](https://www.schristiancollins.com/generaluser.php) de S. Christian Collins — banque de sons (voir `openstand/GeneralUser-GS-LICENSE.txt`)

iReal Pro est une marque de son propriétaire ; Atelier modal n'y est pas affilié : il lit les liens de partage que les
utilisateurs possèdent déjà.

## Confidentialité
Tout est stocké localement dans le navigateur. Les seules communications externes sont optionnelles :
l'analyse par photo (le fournisseur que tu choisis) et la sauvegarde Google Drive, toutes deux à ton initiative.

## Installation et utilisation

1. **Tout de suite, sans internet** : double-clique sur `index.html`. L'application s'ouvre dans le
   navigateur (ordinateur, tablette, téléphone) et fonctionne hors ligne, son compris.
2. **En application web installable** : héberge le dossier sur un service statique gratuit (Vercel,
   Netlify Drop, Cloudflare Pages, GitHub Pages), puis ouvre le lien :
   - iPhone / iPad (Safari) : Partager > « Sur l'écran d'accueil » ;
   - Android (Chrome) : menu > « Installer l'application » ;
   - Windows / Mac / Linux (Chrome ou Edge) : icône d'installation dans la barre d'adresse.

   (L'installation nécessite une adresse https ; un fichier ouvert en local n'est pas « installable ».)
3. **Applications natives (optionnel)** : le dossier peut être emballé avec Capacitor (iOS / Android)
   ou Tauri / Electron (Windows / Mac / Linux).

## Structure du projet

| Fichier | Rôle |
|---|---|
| `index.html`, `style.css` | page et styles |
| `pourquoi.html` | page « Pourquoi Atelier modal ? » |
| `app.js` | cœur : théorie (gammes, modes, accords), instruments, lecture audio, grilles |
| `analyse.js` | analyse par photo / saisie manuelle, playlists |
| `transpose.js`, `modul.js` | transposition et modulation par section |
| `melody.js` | voix « Thème » : saisie de mélodie, harmonisation, export |
| `partitions.js` | onglet Partitions (photos / PDF) |
| `share.js`, `qrcode.js` | partage par lien et QR code |
| `i18n.js`, `i18n-en.js` | langue de l'interface : dictionnaire français → anglais appliqué à l'affichage |
| `agencement.js` | navigation en deux groupes, barre du haut et cartes repliables |
| `bande.js` | orchestre (basse, piano, batterie), modes de travail, raccourcis, import iReal Pro |
| `openstand/`, `vendor/` | moteur d'accompagnement d'OpenStand : sources, et version empaquetée avec sa banque de sons (voir `openstand/README.md`) |
| `LICENSE` | GNU AGPL v3 |
| `sauvegarde.js` | sauvegarde ZIP et Google Drive |
| `manifest.webmanifest`, `sw.js`, `icons/` | installation et mode hors ligne |
| `vercel.json` | en-têtes pour l'hébergement Vercel |


## 📖 Texte → morceau (moteur readsic)

L'onglet **Texte** analyse un texte phrase par phrase (mots-clés locaux, ou LLM avec ta propre clé : Mistral, OpenAI, OpenRouter…), en tire un storyboard musical (lieux, tension, phases, modulations, leitmotifs) et le convertit en morceau ouvert dans **Morceaux**.

```bash
npm install && npm start   # http://localhost:8080 ; npm test pour les tests
```

Structure ajoutée : `texte.js` (onglet), `readsic/` (moteur), `api/` + `server.mjs` + `providers.mjs` (analyse LLM côté serveur, optionnelle), `test/`. Voir le dépôt `music-studio` pour le détail des modes LLM.
