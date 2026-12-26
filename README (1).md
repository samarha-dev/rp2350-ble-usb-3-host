# Pico BLE HID : 3 hôtes

Adaptateur qui transforme un dongle 2,4 GHz (clavier + souris) en périphérique Bluetooth Low Energy, avec bascule entre 3 hôtes. Cible : **Waveshare RP2350B-Plus-W**.

Fork de [`kenji/pico_ble_hid`](https://git.kkozai.com/kenji/pico_ble_hid).

> **État : compile, pas encore testé sur la carte.**

## Fonctions

- 3 emplacements d'hôte, chacun avec sa propre adresse BLE (`Pico KM 1` à `3`)
- Appairage sans code, avec annonce Swift Pair pour Windows
- Emplacement actif et appairages enregistrés en flash
- Un emplacement déjà appairé refuse un nouvel appairage

## Utilisation

| Bouton (`GP5` ↔ `GND`) | Effet |
|---|---|
| Appui court | Hôte suivant |
| Appui de 3 s | Réappairer l'emplacement courant |

| LED | Signification |
|---|---|
| 1, 2 ou 3 clignotements | Numéro de l'emplacement |
| Clignotement rapide | Prêt à appairer |
| Fixe | Connecté |
| Éclair toutes les 2 s | Attend son hôte |

Après un réappairage, « oublier » aussi l'ancien périphérique sur l'hôte.

## Câblage minimal

| Carte | USB-A femelle |
|---|---|
| `GP0` (résistance 22–27 Ω) | `D+` |
| `GP1` (résistance 22–27 Ω) | `D-` |
| `GND` | `GND` |
| Alimentation 5 V | `5V` |

Sur batterie (Pimoroni LiPo SHIM) : relier `VBUS`, `VSYS`, `GND`, `3V3_EN` et `3V3 OUT`, et fournir le 5 V du dongle par un boost alimenté depuis `VSYS`.

## Flasher

1. Maintenir `BOOT` en branchant l'USB-C.
2. Copier le fichier `.uf2` sur le disque qui apparaît.

## Compiler

Prérequis : `cmake`, `arm-none-eabi-gcc` avec newlib, [pico-sdk](https://github.com/raspberrypi/pico-sdk) (avec ses sous-modules) et [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB).

```bash
export PICO_SDK_PATH=/chemin/vers/pico-sdk
export PICO_PIO_USB_PATH=/chemin/vers/Pico-PIO-USB
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

Résultat : `build/ble_hid-waveshare_rp2350b_plus_w.uf2`

## Différences avec le projet d'origine

- Ajout de `slots.c` / `slots.h` (hôtes, bouton, LED)
- Ajout de la définition de carte dans `boards/` (radio sur GPIO 36–39)
- Initialisation USB avant la radio, pour éviter un conflit de PIO
- Chemins de compilation lus depuis l'environnement
- Mode passthrough USB retiré du bouton

## Limites

- Descripteur HID combiné limité à 512 octets
- Non conçu pour le jeu compétitif

## Licence et crédits

Code distribué sous **GNU LGPL v3** (voir `LICENSE` et `COPYING.LESSER`), comme le projet d'origine de kenji.

Les bibliothèques gardent leurs propres licences. **BTstack** est sous licence non commerciale, complétée par la licence Raspberry Pi pour ses cartes : à vérifier avant toute vente.
