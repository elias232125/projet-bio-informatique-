# projet-bio-informatique-

Le but du programme est de traiter un fichier CSV qui contient les résultats d'une expérience sur des souris : un groupe a reçu un traitement antibiotique et l'autre un placebo. Le programme filtre les données, enregistre les données filtrées dans 3 fichiers CSV et trace 3 graphiques :

- la quantité de bactéries vivantes dans les fèces au cours de l'expérience (zone entre  minimum et  maximum de chaque groupe, avec la courbe de la moyenne) ;
- la quantité de bactéries vivantes dans le caecum (diagramme en boîte avec chaque souris représentée par un point) ;
- la quantité de bactéries vivantes dans l'iléon (même type de graphique).

Le groupe antibiotique est toujours en rouge et le groupe placebo en bleu.

## Contenu du dépôt

- `main.py` : le programme
- `input/` : le fichier CSV à traiter (`data_real.csv`)
- `output/` : les fichiers CSV créés par le programme (`fecal_data.csv`, `cecal_data.csv`, `ileal_data.csv`)
- `images/` : les graphiques créés par le programme (`fecal_live_bacteria.png`, `cecal_live_bacteria.png`, `ileal_live_bacteria.png`)

## Lancer le programme

1. Mettre le fichier CSV à traiter dans le dossier `input`.
2. Ouvrir `main.py` dans Spyder et le lancer 
3. Le programme demande le nom du fichier : taper son nom exact, par exemple `data_real.csv`, puis appuyer sur Entrée.
4. Les 3 fichiers CSV sont enregistrés dans `output` et les 3 graphiques dans `images`. Dans Spyder, les graphiques s'affichent aussi dans l'onglet Plots.

## Fichiers créés

- `fecal_data.csv` : identifiant de la souris, traitement, jour de l'expérience et quantité de bactéries (uniquement les prélèvements du côlon)
- `cecal_data.csv` : traitement et quantité de bactéries (prélèvements du caecum, souris de 21 jours)
- `ileal_data.csv` : traitement et quantité de bactéries (prélèvements de l'iléon, souris de 21 jours)

Les fichiers utilisent le point-virgule comme séparateur. La quantité de bactéries est écrite en log10, comme sur les graphiques.

## Limitations

- Le programme doit être lancé depuis le dossier du projet, et les dossiers `input`, `output` et `images` doivent exister avant le lancement.
- Si le nom du fichier tapé n'existe pas dans `input`, le programme s'arrête avec une erreur.
- Le fichier CSV doit avoir la même structure que les fichiers fournis : les mêmes 11 colonnes dans le même ordre, le point-virgule comme séparateur et des nombres écrits avec un point.
- Les traitements doivent s'appeler `Antibiotic` et `Placebo`, et les sites de prélèvement `Colon`, `Caecum` et `Ileum`.
