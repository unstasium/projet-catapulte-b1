---
layout: default
title: Base
parent: Mécanique
grand_parent: Conception
nav_order: 2
---

# Base

## Rôle

La base est la planche en bois de **170 × 170 mm** et **5 mm d'épaisseur** découpée au laser. Elle reprend le plan standard du cahier des charges et sert de support à l'ensemble de la catapulte. Une plaque centrale de 3 mm est posée dessus.

## Modèle 3D

**Base — Partie 1** (plateau 170 × 170 × 5 mm) :

{% include model3d.html src="assets/models/base-1.glb" alt="Base de la catapulte - plateau 170 x 170 x 5 mm" %}

**Base — Partie 2** (plaque centrale 154 × 154 × 3 mm) :

{% include model3d.html src="assets/models/base-2.glb" alt="Base de la catapulte - plaque centrale 154 x 154 x 3 mm" %}

## Conception et fabrication

| Élément | Dimensions | Matériau | Procédé |
|---|---|---|---|
| Base — Partie 1 (plateau) | 170 × 170 × 5 mm | Contreplaqué 5 mm | Découpe laser |
| Base — Partie 2 (plaque centrale) | 154 × 154 × 3 mm | Contreplaqué 3 mm | Découpe laser |

- Le plateau de 5 mm respecte les dimensions imposées par le cahier des charges (170 × 170 mm).
- La plaque centrale laisse un bord libre de **8 mm** sur le pourtour du plateau.
- Les fichiers de découpe sont à déposer dans `project/mcad/laser-cutting/`.
