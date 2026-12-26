# YSoccer Career Manager (v1.1)

A standalone, zero-install **bilingual (EN / FR)** external career companion for **YSoccer 19**.

*Un compagnon carrière externe, autonome, **bilingue (FR / EN)** et sans installation pour **YSoccer 19**.*

---
A venir dans la prochaine version (v1.2) :

**- Ajout d'un système de Promotion / Relégation (D1 / D2 / D3)**

**- Une meilleure ergonomie pour la gestion de l'effectif**

---

*AI Disclosure : AI tools were used to assist with bug fixing (Google Antigravity to be precise)*

---

## English

### Features

- **In-Season & Multi-Season Career Loop**:
  - Import any YSoccer competition save (`data/saves/competitions/savegame.json`, `DIY/*.json` or `PRESET/*.json`) or individual `team.*.json` files.
  - Choose your **Managed Club**, track your **Season** counter, **Transfer Budget**, and full **Season History & Trophies**.
- **Squad & Tactics Management**:
  - Reorder players with `▲` / `▼` to set your **Starting XI** (first 11 players, highlighted in green) with a live XI role summary (`GK / DEF / MID / ATT`).
  - Switch team **Tactics** (`4-4-2`, `4-3-3`, `3-5-2`, `ATTACK`, `DEFEND`, `SWEEP`, etc.).
  - Sell players from your squad to grow your transfer budget.
- **League Standings & Top Scorers**:
  - View the full league table (`Pos`, `Club`, `P`, `W`, `D`, `L`, `GF`, `GA`, `GD`, `Pts`) and Top 15 goalscorers directly from your `savegame.json`.
- **Transfer Market, External Pool & Free Agents (Regens)**:
  - Sign players from other league clubs, or import extra `team.*.json` clubs into a **Market Pool** (outside your active league).
  - Automatic generation of **Free Agents / Regens** calibrated to your league's average rating at the end of every season (or on demand).
- **End-of-Season Progression & Export**:
  - Load your end-of-season `savegame.json` to collect prize money based on your final position and apply **player stat progression** (`0–7` outfield skills, `1–49` GK value).
  - **Export `savegame.json`**: patches your transfers, lineups, and tactics directly inside your active competition save so YSoccer loads them immediately.
  - **Export `team.*.json`**: downloads modified team files.

### Quick Start

1. Keep `career_manager.html` and `3.4.17.js` (local Tailwind runtime) in the same folder.
2. Open `career_manager.html` in any modern browser.
3. Import your competition file (from `data/saves/competitions/DIY` or `data/saves/competitions/PRESET`) and select your club.
4. Make transfers, adjust your starting XI and tactics, then:
   - Click **Export `savegame.json`** and replace the file in `data/saves/competitions/` to continue your current competition.
   - Or click **Export `team.*.json`** to export team files in `data/teams/`.

[Squad & Tactics](screenshots/career_squad.png) 
[Transfer Market](screenshots/career_market.png) 

---

## Français

### Fonctionnalités

- **Boucle Carrière multi-saisons** :
  - Importez une sauvegarde de compétition YSoccer (`data/saves/competitions/savegame.json` , `DIY/*.json` ou `PRESET/*.json`) ou vos fichiers `team.*.json`.
  - Choisissez votre **Club dirigé**, suivez la **Saison**, votre **Budget transfert** et votre **Palmarès / Historique**.
- **Gestion de l'effectif & Tactique** :
  - Réorganisez les joueurs avec `▲` / `▼` pour composer votre **Onze de départ** (11 premiers en vert) avec résumé en direct (`GK / DEF / MID / ATT`).
  - Changez la **Tactique** (`4-4-2`, `4-3-3`, `3-5-2`, `ATTACK`, `DEFEND`, `SWEEP`, etc.).
  - Vendez des joueurs pour augmenter votre budget.
- **Classement & Buteurs** :
  - Affichez le classement complet (`#`, `Club`, `J`, `V`, `N`, `D`, `BP`, `BC`, `Diff`, `Pts`) et le Top 15 des buteurs directement depuis `savegame.json`.
- **Mercato, Vivier externe & Agents Libres (Regens)** :
  - Recrutez dans les autres clubs du championnat ou importez des `team.*.json` supplémentaires via **+ Vivier Mercato** (hors championnat).
  - Génération automatique d'**Agents Libres / Regens** calibrés sur le niveau du championnat à chaque fin de saison (ou à la demande).
- **Fin de saison, Progression & Export** :
  - Importez votre `savegame.json` de fin de saison pour encaisser les primes de classement et faire **progresser vos joueurs** (`0–7` pour les joueurs de champ, `1–49` pour les gardiens).
  - **Exporter `savegame.json`** : met à jour vos transferts, votre XI et votre tactique directement dans la sauvegarde du championnat pour que YSoccer les voie immédiatement.
  - **Exporter `team.*.json`** : télécharge les fichiers d'équipes modifiés.

### Démarrage rapide

1. Conservez `career_manager.html` et `3.4.17.js` dans le même dossier.
2. Ouvrez `career_manager.html` dans votre navigateur.
3. Importez votre fichier compétition (depuis `data/saves/competitions/DIY` ou `data/saves/competitions/PRESET`) et sélectionnez votre club.
4. Effectuez vos transferts, ajustez votre onze et votre tactique, puis :
   - Cliquez sur **Exporter `savegame.json`** et replacez-le dans `data/saves/competitions/` pour continuer la compétition en cours.
   - Ou cliquez sur **Exporter `team.*.json`** pour exporter les équipes modifiées.
