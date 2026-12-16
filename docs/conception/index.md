---
layout: default
nav_order: 5
title: Conception
has_children: true
---

# Conception

![Assemblage 3D de la catapulte]({{ '/assets/images/assemblage.png' | relative_url }})

## Architecture globale

La catapulte est découpée en plusieurs sous-ensembles :

```mermaid
graph LR
    Energie["Source d'énergie<br>(élastique / ressort)"] --> Bras["Bras / levier"]
    Bras --> Projectile["Projectile<br>(balle Nerf Rival)"]
    Base["Base<br>170 × 170 mm"] --> Pivot["Axe de rotation"]
    Pivot --> Bras
    Declencheur["Déclenchement<br>corde de 50 cm"] --> Bras
```

- **Base** : planche en bois de 5 mm découpée au laser (170 × 170 mm), avec une marge de 1 cm non modifiable pour la fixation au support à rail.
- **Bras / levier** : pièce qui stocke l'énergie et propulse la balle.
- **Axe de rotation** : axe rigide autour duquel pivote le bras.
- **Déclenchement** : mécanisme qui libère le bras, actionné par une corde de 50 cm.

## Sous-ensembles

- [Mécanique]({{ '/conception/mecanique/' | relative_url }}) : détail de la conception mécanique.
