<p align="center">
  <a href="https://www.youtube.com/@RanxFPV">
    <img src="misc/assets/ranxfpv_logo.png" width="240" alt="RanxFPV Logo" />
  </a>
</p>

<h1 align="center">RanxFPV — Betaflight Presets</h1>

<p align="center">
  Presets Betaflight personnels et modulaires pour drones FPV Freestyle / Bando (5" &amp; 7", ELRS 2.4 GHz, DJI O3 / O4 Pro).
</p>

<p align="center">
  <a href="https://www.youtube.com/@RanxFPV"><img src="misc/assets/badge_youtube.png" height="28" alt="YouTube @RanxFPV" /></a>
  &nbsp;
  <a href="https://www.instagram.com/franck_goulvant"><img src="misc/assets/badge_instagram.png" height="28" alt="Instagram @franck_goulvant" /></a>
</p>

---

## Ajouter cette source dans Betaflight Configurator

1. Ouvre l'onglet **Presets** dans Betaflight Configurator.
2. Clique sur **Preset sources…** (en haut à droite) → **Add new source**.
3. Renseigne les champs suivants puis clique sur **Save** :

| Champ | Valeur |
| :--- | :--- |
| **Name** | `RanxFPV` |
| **Url** | `https://github.com/goulvant/firmware-presets` |
| **GitHub branch** | `RanxFPV` |

4. Active la source **`RanxFPV`** et clique sur **OK**.

---

## Presets disponibles

| Catégorie | Preset | Versions BF | Contenu |
| :--- | :--- | :---: | :--- |
| **`OTHER`** | **[RanxFPV Base & Bando Setup](presets/4.5/other/RanxFPV_Bando_Setup.txt)** | `4.5` | Socle commun 6S F7/H7 : 8k/8k, armement 180°, OSD/Airmode/Télémétrie, beepers silencieux, batterie 6S (`4.40V / 3.50V / 3.25V`), `AETR1234` + CRSF + deadband `3`, Props Out + DShot600 Bidir (14 pôles), Blackbox 4 kHz (`FFT_FREQ`), `vbat_sag_compensation = 100`. Options cochables : *Dynamic Idle 32*, *Crash Recovery*, *Blackbox sans GPS*, *DShot Beacon*. |
| **`MODES`** | **[RanxFPV Modes (TX15 ELRS)](presets/4.5/modes/RanxFPV_modes.txt)** | `4.5`, `2025.12`, `2026.6`, `2026.12` | Modes `aux 0..9` : ARM (`AUX1`/`AUX3`), ANGLE (`AUX5`), BEEPER (`AUX2`/`AUX6`), Turtle Mode (`AUX3`). |
| **`OSD`** | **[RanxFPV OSD HD (DJI O3 / O4)](presets/4.5/osd/RanxFPV_OSD.txt)** | `4.5` | Layout OSD HD 53×20 (DJI O3 & O4 Pro), alarme RSSI `-105 dBm`, stats & warnings. Options cochables : *Canvas HD MSP 53×20* et `pilot_name = RanxFPV`. |
| **`RATES`** | **[RanxFPV Rates](presets/4.5/rates/RanxFPV_Rates.txt)** | `4.5`, `2025.12`, `2026.6`, `2026.12` | Rates `ACTUAL` (`rateprofile 0`) : Roll/Pitch `180 / 630 / 0.10`, Yaw `140 / 630 / 0.25`, throttle linéaire (`50 / 0`). |

> **Lien RC :** pour ExpressLRS 2.4 GHz à 250 Hz, utiliser directement le preset officiel Betaflight **ELRS 250Hz**.

---

## Ressources complémentaires

* **[Ranx_BFBBExplorer_Workspace.json](Ranx_BFBBExplorer_Workspace.json)** — Workspace personnalisé pour **Betaflight Blackbox Explorer**.

---

## Sécurité & utilisation

* Ces presets **ne modifient pas** les ports UART (`serial`), la calibration tension/courant ni le réordonnancement moteur (`motor_output_reordering`).
* Après application sur un nouveau build, vérifie toujours **sans hélices** le sens de rotation des moteurs (Props Out), l'ordre des moteurs et le bon fonctionnement des inters (ARM / Turtle / Beeper).

---

<sub>Indexation automatique de `index.json` et `index_hash.txt` assurée par GitHub Actions (`.github/workflows/update-index.yml`). Basé sur l'outillage `indexer/` open-source de Betaflight (licence GPL-3.0).</sub>
