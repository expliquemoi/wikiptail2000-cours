# wikiptail2000-cours

Mises à jour des cours d'informatique pour **WikiPortail 2000** (Made by Attempt).

## Adresse du manifeste

À saisir dans WikiPortail 2000 > Cours > « Source en ligne » :

```
https://raw.githubusercontent.com/expliquemoi/wikiptail2000-cours/main/manifest.json
```

C'est aussi la source par défaut du lanceur (quand `mise a jour/source.txt` n'existe pas).

## Publier une nouvelle version (exemple : 1.3)

1. Modifier `manifest.json` : augmenter `version` ("1.3"), `date`, et écrire `notes`.
2. Ajouter les nouveaux fichiers `.txt` sous `cours/`, avec la même arborescence que le
dossier « apprentissage pour nes » (ex. `cours/python/theorie/05-boucles-avancees.txt`).
3. Ajouter une ligne dans `files` :
   `{ "path": "python/theorie/05-boucles-avancees.txt", "url": "cours/python/theorie/05-boucles-avancees.txt" }`
   (ou bien `{ "path": "...", "content": "texte du cours" }` pour un petit fichier).
4. Committer sur `main` (bouton « Commit changes » sur GitHub).

Dans WikiPortail 2000 > Cours : « Vérifier les mises à jour », puis « Installer la mise à jour
disponible ». Les fichiers arrivent dans le dossier « apprentissage pour nes » de l'élève.

## Version en cours : 1.2 (2026-12-26)

- `wifii/theorie/03-wifi-6e.txt` — Wi-Fi 6E et Wi-Fi 7
- `python/pratique/03-mini-projet.txt` — carnet de notes de classe
- `theorie/bases/03-couleurs-hexadecimales.txt` — couleurs et hexadécimal

## Format du manifeste

```json
{
  "version": "1.3",
  "date": "2027-01-15",
  "notes": "Texte affiché pendant la vérification",
  "files": [
    { "path": "dossier/sous-dossier/fichier.txt", "url": "cours/dossier/sous-dossier/fichier.txt" },
    { "path": "autre/fichier.txt", "content": "Texte direct" }
  ]
}
```

- `path` : chemin depuis « apprentissage pour nes » (avec des `/`, jamais de `..`).
- `url` : relative au manifeste, ou absolue (https).
- `version` doit être plus grande que la version installée (1.0, 1.1, 1.2, 1.3...).
- Les fichiers sont écrits uniquement dans le dossier des cours, et chaque opération
est notée dans `mise a jour/journal.txt` côté élève.

## Sécurité

Dépôt **public** : tout le monde peut lire ces cours. N'y mettez pas d'informations
personnelles. Le contenu du dossier des cours reste la propriété de son auteur.
