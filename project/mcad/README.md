# Conception mécanique

- **Document Onshape :** [Assemblage catapulte B1](https://cad.onshape.com/documents/105af3b0f56d46b6999a252b)
- **Dernier export :** 2026-12-16 (GLB des pièces)

## Contenu

| Fichier / dossier | Contenu |
|---|---|
| [`3d-print/`](3d-print/) | Fichiers pour l'impression 3D (supports, canon, intérieur du canon) |
| [`laser-cutting/`](laser-cutting/) | Fichiers pour la découpe laser (plateau et plaque centrale de la base) |
| `projet.step` | Export STEP de l'assemblage complet (à exporter depuis Onshape) |

Le modèle 3D affiché sur le site (`.glb`) va dans `docs/assets/models/`.

## Exporter depuis Onshape

- **Assemblage complet (GLB pour le site) :** clic droit sur l'onglet de l'assemblage > Exporter l'assemblage > format GLB, à enregistrer dans `docs/assets/models/`.
- **STEP :** même menu, format STEP, à enregistrer ici sous `projet.step`.
- **DXF (pour la découpe laser) :** clic droit sur la pièce ou l'esquisse > Exporter > DXF, à enregistrer dans `laser-cutting/`.
- **STL (pour l'impression 3D) :** clic droit sur la pièce > Exporter > STL, à enregistrer dans `3d-print/`.

Réexportez à chaque version importante : Onshape garde l'historique, mais le repo doit contenir une version utilisable sans compte Onshape.
