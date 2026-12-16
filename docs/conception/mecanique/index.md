---
layout: default
title: Mécanique
parent: Conception
nav_order: 1
has_children: true
---

# Mécanique

Vue d'ensemble de la conception mécanique : pièces, assemblages, matériaux et procédés de fabrication (découpe laser, impression 3D).

[Modèle Onshape](https://cad.onshape.com/documents/105af3b0f56d46b6999a252b){: .btn .btn-primary .mr-2 }
[Fichiers de CAO]({{ site.gh_edit_repository }}/tree/main/project/mcad){: .btn }

## Sous-ensembles

| Sous-ensemble | Dimensions | Rôle | Procédé | Page |
|---|---|---|---|---|
| Base | Plateau 170 × 170 × 5 mm + plaque centrale 154 × 154 × 3 mm | Support de l'ensemble, posée sur le support à rail | Découpe laser | [Base]({{ '/conception/mecanique/base.html' | relative_url }}) |
| Supports | 2 × (50 × 105 mm) | Maintiennent le canon et définissent l'axe de rotation | Impression 3D | [Supports]({{ '/conception/mecanique/supports.html' | relative_url }}) |
| Canon | 82 × 30 × 150 mm | Reçoit et guide le projectile | Impression 3D | [Canon]({{ '/conception/mecanique/canon.html' | relative_url }}) |
| Intérieur du canon | 23 × 23 × 48 mm | Bloc coulissant avec tige de poussée | Impression 3D | [Intérieur du canon]({{ '/conception/mecanique/interieur-canon.html' | relative_url }}) |
