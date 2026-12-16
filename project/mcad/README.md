# Conception mécanique

- **Document Onshape :** à compléter (lien de partage)
- **Dernier export :** à compléter (AAAA-MM-JJ)

## Contenu

| Fichier / dossier | Contenu |
|---|---|
| `projet.step` | Export STEP de l'assemblage complet (à ajouter) |
| [`3d-print/`](3d-print/) | Fichiers pour l'impression 3D |
| [`laser-cutting/`](laser-cutting/) | Fichiers pour la découpe laser |

Le modèle 3D affiché sur le site (`.glb`) ne va pas ici mais dans `docs/assets/models/`.

## Exporter depuis Onshape

- **STEP :** clic droit sur l'onglet de l'assemblage > Exporter > format STEP, à enregistrer ici sous `projet.step`.
- **GLB (pour le site) :** même menu, format GLB, à enregistrer dans `docs/assets/models/`.
- **DXF (pour la découpe laser) :** clic droit sur la pièce ou l'esquisse > Exporter > DXF, à enregistrer dans `laser-cutting/`.
- **STL (pour l'impression 3D) :** clic droit sur la pièce > Exporter > STL, à enregistrer dans `3d-print/`.

Réexportez à chaque version importante : Onshape garde l'historique, mais le repo doit contenir une version utilisable sans compte Onshape.
