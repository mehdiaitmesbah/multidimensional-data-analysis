# Analyse de données multidimensionnelles sous Python

**Amine Fellah, Mehdi Aït-Mesbah et Esteban Riquelme** · Master 1 Économie appliquée, Université Paris Cité · 2024–2025

Quelles villes françaises présentent des profils de température proches ? Quelles caractéristiques des dossiers de crédit tendent à apparaître ensemble ? Ce projet explore deux jeux de données à l’aide de méthodes factorielles et de classification non supervisée.

[Lire le rapport](rapport.pdf) · [Consulter le notebook](analyse.ipynb)

| Étude | Données | Méthodes |
|---|---|---|
| Températures | 15 villes françaises et leurs températures mensuelles | Standardisation, analyse en composantes principales (ACP), classification ascendante hiérarchique avec trois méthodes de liaison (Ward, moyenne et centroïde) |
| Crédit bancaire | 66 dossiers décrits par des caractéristiques du ménage et du crédit | Analyse des correspondances multiples (ACM), contributions des modalités et qualité de représentation sur les axes |

## Exécuter le notebook

Depuis la racine du dépôt, installer les dépendances puis lancer JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab analyse.ipynb
```

Les deux fichiers de données utilisés par le notebook se trouvent dans le dossier `data/`.
