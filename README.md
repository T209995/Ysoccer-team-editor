# YSoccer Team Editor (v5.0)

A standalone, zero-install **bilingual (EN / FR)** browser-based team editor for **YSoccer 19**.

*Un éditeur d'équipes autonome, **bilingue (FR / EN)** et sans installation pour **YSoccer 19**.*

---
[CAREER_MANAGER.md](./CAREER_MANAGER.md)
---

## English

### Features

- **Native YSoccer 19 JSON format** (`team.<name>.json`):
  - Outfield skills on the `0–7` scale (`passing`, `shooting`, `heading`, `tackling`, `control`, `speed`, `finishing`) with automatic `bestSkills` and average display.
  - Real goalkeeper `value` scale (`1–49`), with backward compatibility when importing older files using `100000+` values.
  - Full team metadata: `name`, `type` (`CLUB` / `NATIONAL` / `CUSTOM`), `country`, `league`, `city`, `stadium`, `coach` (`name` + `nationality`), and preset `tactics` (`4-4-2`, `4-3-3`, `3-5-2`, `ATTACK`, `DEFEND`, `SWEEP`, etc.).
- **Visual Kit Editor**:
  - 3 editable kits (*Home*, *Away*, *Third*) with 21 verified YSoccer styles (`PLAIN`, `SIDE_LINES`, `VERTIC_STRIP`, `ARMBAND`, `BAND`, `CHECK`, `BIG_CHECK`, `VERTICAL`, `HORIZONTAL`, `VERTICAL_HALF`, `DIAGONAL_HALF`, `DIAGONAL`, `CROSS`, `BIG_V`, `STRIP`, `TWO_STRIPES`, `DOUBLE_STRIPE`, `LARGE_STRIPS`, `LINE`, `SLEEVES`, `SPICE`) and live SVG preview.
- **Squad Management**:
  - Reorder players with `▲` / `▼` (first 11 players = starting XI, highlighted in green).
  - Editable shirt number (`1–99`), auto-renumbering, `shirtName`, individual `nationality` (ISO-3), `skinColor`, `hairColor`, and `hairStyle`.
  - Real-time validation bar (squad size, goalkeeper count, duplicate shirt numbers, average rating).
- **Quick Import & Export**:
  - Import existing YSoccer `team.*.json` files.
  - Quick **Wikipedia / text list import** recognizing EN & FR roles (`GK`, `RB`, `LB`, `CB`, `DM`, `CM`, `AM`, `RW`, `LW`, `ST`, `CF`, `TD`, `TS`, `MD`, `MS`, etc.).
  - Automatic filename hints for custom assets (`team.<name>.json`, `logo.<name>.png` / `flag.<name>.png`, `kit_home.<name>.png`).
  - Automatic draft saving in `localStorage`.
- **Optional Gemini AI Assistant**:
  - Can pre-fill realistic player stats (`0–7`), goalkeeper values (`1–49`), and optionally appearance (`skinColor`, `hairColor`, `hairStyle`) calibrated to *Amateur*, *Pro*, or *Legend* level, and adapted to a specific season/era.
  - **Privacy note**: The AI feature is **100% optional**. The editor works completely offline without an API key. If used, your Gemini API key is stored locally in your browser's `localStorage` and sent only to Google's Gemini API endpoint.

### Quick Start

1. Keep `team_editor.html` and `3.4.17.js` (local Tailwind Play CDN script) in the same folder.
2. Open `team_editor.html` directly in any modern browser.
3. Switch language anytime using the **FR / EN** toggle in the header.
4. Click **Download team.*.json** and place the exported file inside the appropriate YSoccer folder, e.g.:
   - `data/teams/CUSTOM/...`
   - or alongside your season/league team files in `data/teams/<era>/...`

> **Note on `3.4.17.js`**: This file is the bundled Tailwind runtime script so `team_editor.html` works out of the box offline inside YSoccer's `data/` directory.

---

## Français

### Fonctionnalités

- **Format JSON natif YSoccer 19** (`team.<nom>.json`) :
  - Notes des joueurs de champ de `0` à `7` (`passing`, `shooting`, `heading`, `tackling`, `control`, `speed`, `finishing`) avec calcul automatique de `bestSkills` et de la moyenne.
  - Échelle de valeur gardien (`1–49`)
  - Métadonnées complètes : `name`, `type` (`CLUB` / `NATIONAL` / `CUSTOM`), `country`, `league`, `city`, `stadium`, `coach` (`name` + `nationality`) et tactiques (`4-4-2`, `4-3-3`, `3-5-2`, `ATTACK`, `DEFEND`, `SWEEP`, etc.).
- **Éditeur visuel de maillots** :
  - *Domicile*, *Extérieur*, *Troisième* avec les 21 styles vérifiés et un **aperçu SVG en direct**.
- **Gestion de l'effectif** :
  - Réorganisation via `▲` / `▼` (les 11 premiers joueurs = onze de départ, badge vert).
  - Numéro de maillot (`1–99`), renumérotation auto, `shirtName`, `nationality` individuelle (ISO-3), `skinColor`, `hairColor` et `hairStyle`.
  - Bandeau de validation en temps réel (effectif, gardiens, numéros en double, moyenne).
- **Import / Export rapides** :
  - Import de fichiers `team.*.json` existants.
  - **Import Wikipédia / texte** reconnaissant les postes FR/EN (`GK`, `RB`, `LB`, `CB`, `DM`, `CM`, `AM`, `RW`, `LW`, `ST`, `CF`, `TD`, `TS`, `MD`, `MS`, `GARDIEN`, `DEFENSEUR`, `MILIEU`, `ATTAQUANT`, etc.).
  - Rappel automatique des noms de fichiers attendus (`team.<nom>.json`, `logo.<nom>.png` / `flag.<nom>.png`, `kit_home.<nom>.png`).
  - Sauvegarde automatique du brouillon dans `localStorage`.
- **Assistant IA Gemini (optionnel)** :
  - Pré-remplit des statistiques réalistes (`0–7`), la valeur des gardiens (`1–49`) et en option l'apparence (`skinColor`, `hairColor`, `hairStyle`), selon le calibrage (*Amateur*, *Pro*, *Légende*) et l'époque/saison.
  - **Confidentialité** : l'IA est **100 % optionnelle**. L'outil fonctionne entièrement hors-ligne sans clé API. Si vous l'utilisez, votre clé reste uniquement dans le `localStorage` de votre navigateur.

### Démarrage rapide

1. Conservez `team_editor.html` et `3.4.17.js` (script local Tailwind) dans le même dossier.
2. Ouvrez `team_editor.html` dans votre navigateur.
3. Basculez la langue à tout moment via le bouton **FR / EN** en haut à droite.
4. Cliquez sur **Télécharger team.*.json** et placez le fichier dans le dossier YSoccer souhaité (par ex. `data/teams/CUSTOM/...`).

---
