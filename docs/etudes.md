---
layout: default
nav_order: 4
title: Études et choix techniques
---

# Études et choix techniques

Cette page explique *comment* et *pourquoi* nous avons conçu la catapulte : ce qui existe déjà, les essais de faisabilité et les choix retenus.

## Recherche de l'existant

Nous avons regardé les projets du Medieval Challenge des années précédentes (catalogue des [projets étudiants du MakerSpace](https://makerspace-amiens.fr/makerspace-projects/)) ainsi que les grandes familles de catapultes.

| Solution étudiée | Source | Avantages | Inconvénients | Ce qu'on retient |
|---|---|---|---|---|
| Canon à ressort (projectile guidé dans un canon) | [Spring Catapult](https://www.printables.com/model/1548091-spring-catapult-medieval-challenge) (Medieval Challenge 2025-26) | Projectile guidé, bonne répétabilité, encombrement réduit, énergie stockée dans un ressort ou un élastique | Demande un mécanisme de déclenchement fiable et un guidage précis | **Solution retenue** : canon posé sur deux supports avec un bloc coulissant poussé par l'élément élastique |
| Catapulte à élastique (bras à tension) | [Ribbed Barrel Catapult](https://www.printables.com/model/1542804-ribbed-barrel-catapult) | Très simple, peu de pièces | Énergie moins contrôlable, bras qui se déplace dans le vide | Écartée : moins guidée et moins répétable qu'un canon |
| Trébuchet à contrepoids | [Rotary Trebuchet System](https://www.printables.com/model/1502758-rotary-trebuchet-system) | Énergie gravitaire, pas de ressort à armer | Encombrement plus important (bras long), réglage plus complexe | Écarté : risqué pour la contrainte des 200 × 200 × 200 mm |
| Baliste / arbalète à ressort | [Adjustable Ballista](https://www.printables.com/model/1481261-adjustable-ballista) | Bonne puissance, projectile guidé | Mécanisme de détente et de tension plus complexe à concevoir | Écartée : trop de pièces mécaniques pour le temps disponible |

## Pré-étude de faisabilité

Avant la fabrication, nous avons relevé les dimensions du modèle CAO pour vérifier les contraintes du cahier des charges :

| Élément | Dimensions sur le modèle CAO | Contrainte du cahier des charges |
|---|---|---|
| Base — plateau (partie 1) | 170 × 170 × 5 mm | 170 × 170 mm, épaisseur 5 mm |
| Base — plaque centrale (partie 2) | 154 × 154 × 3 mm | située dans la zone centrale du plateau |
| Supports (×2) | 50 × 105 mm (hauteur 105 mm) | maintiennent le canon |
| Canon | 82 × 30 × 150 mm | doit tenir, avec le reste, dans le cube de 200 mm |
| Intérieur du canon | 23 × 23 × 48 mm | coulisse dans le canon |

L'encombrement final, en position chargée, est vérifié dans la page [Tests et résultats]({{ '/tests.html' | relative_url }}).

## Choix techniques

Un diagramme **FAST** pour passer des fonctions du cahier des charges aux solutions possibles :

```mermaid
graph LR
    A["FP1 : lancer la balle Nerf Rival"] --> B["Stocker de l'énergie"]
    A --> C["Guider le projectile"]
    A --> D["Déclencher le tir"]
    A --> E["Tenir dans 200 × 200 × 200 mm"]
    B --> B1["Ressort / élastique"]
    B --> B2["Gravité"]
    C --> C1["Canon avec logement du projectile"]
    D --> D1["Corde de 50 cm"]
    E --> E1["Base 170 × 170 mm + supports + canon"]
```

### Choix 1 : canon pivotant sur deux supports

**Contexte :** il faut guider la balle Nerf Rival, stocker l'énergie d'un ressort ou d'un élastique et rester dans un cube de 200 mm.

**Options envisagées :** bras de catapulte classique, trébuchet à contrepoids, canon monté sur pivot.

**Choix retenu et pourquoi :** un canon posé entre deux supports verticaux, relié par un axe de rotation. Le projectile est guidé dans le canon, ce qui améliore la répétabilité, et l'ensemble reste compact.

**Compromis acceptés :** le canon est fixe en translation (seule la rotation autour de l'axe est possible) ; l'orientation se règle avant le tir.

### Choix 2 : base en deux plaques

**Contexte :** la base doit suivre le plan standard (170 × 170 mm, 5 mm) et rester compatible avec le support à rail.

**Options envisagées :** une seule planche de 5 mm, ou un plateau de 5 mm avec une plaque centrale de 3 mm.

**Choix retenu et pourquoi :** un plateau de 170 × 170 × 5 mm découpé au laser, sur lequel est posée une plaque centrale de 154 × 154 × 3 mm qui sert de surface d'appui au centre du plateau.

**Compromis acceptés :** la plaque centrale laisse un bord libre de 8 mm sur le pourtour du plateau (la marge réservée du plan standard est de 1 cm).

### Choix 3 : deux supports et un axe rigide

**Contexte :** le mécanisme doit pivoter autour d'un axe défini et rigide, sans jeu excessif.

**Options envisagées :** un seul support central, deux supports latéraux, un axe imprimé intégré au canon.

**Choix retenu et pourquoi :** deux supports verticaux (50 × 105 mm) avec un pied vissé sur la base, et un axe cylindrique qui traverse les supports et le canon. Le canon est ainsi maintenu des deux côtés.

**Compromis acceptés :** le canon ne peut pas être retiré sans démonter l'axe.

### Choix 4 : mécanisme intérieur coulissant

**Contexte :** il faut stocker l'énergie, pousser la balle et déclencher le tir avec une corde de 50 cm.

**Options envisagées :** bras rotatif à élastique, piston coulissant dans un canon, ressort comprimé directement dans le canon.

**Choix retenu et pourquoi :** un bloc coulissant (23 × 23 × 48 mm) avec une tige de poussée, logé dans le canon. Il comprime l'élément élastique (ressort ou élastique fourni) puis est libéré au moment du tir.

**Compromis acceptés :** la course du bloc est limitée par la longueur du canon (150 mm), ce qui limite la quantité d'énergie stockable.
