---
layout: default
nav_order: 5
title: Conception
has_children: true
---

# Conception

![Assemblage 3D de la catapulte]({{ '/assets/images/assemblage.png' | relative_url }})

## Architecture globale

La catapulte est découpée en quatre sous-ensembles :

```mermaid
graph LR
    Base["Base<br>170 × 170 mm"] --> Supports["Supports (×2)"]
    Supports --> Axe["Axe de rotation"]
    Axe --> Canon["Canon"]
    Canon --> Mecanisme["Intérieur du canon<br>bloc coulissant + tige"]
    Energie["Énergie<br>ressort / élastique"] --> Mecanisme
    Corde["Corde de 50 cm"] --> Mecanisme
    Mecanisme --> Projectile["Projectile<br>balle Nerf Rival"]
    Projectile --> Supports
```

- **Base** : plateau en bois de 5 mm découpé au laser (170 × 170 mm) et plaque centrale de 3 mm (154 × 154 mm).
- **Supports** : deux pièces verticales (50 × 105 mm) fixées sur la base, qui maintiennent le canon et portent l'axe de rotation.
- **Canon** : pièce principale (82 × 30 × 150 mm) qui reçoit la balle et le mécanisme intérieur.
- **Intérieur du canon** : bloc coulissant (23 × 23 × 48 mm) avec tige de poussée, qui comprime l'élément élastique et pousse le projectile.

## Sous-ensembles

- [Mécanique]({{ '/conception/mecanique/' | relative_url }}) : détail de chaque pièce, modèles 3D et procédés de fabrication.
