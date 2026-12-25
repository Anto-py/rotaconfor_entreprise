# RoTaConFor en entreprise

Trois jeux de navigateur pour découvrir un modèle de prompting en quatre briques : **Ro**le, **Ta**che, **Con**texte, **For**mat. Les situations viennent du travail administratif : facture impayée, compte rendu de réunion, réclamation, recrutement, devis à comparer.

**Jouer** : <https://anto-py.github.io/rotaconfor_entreprise/>

## Les trois jeux

| Jeu | Verbe | Principe |
|---|---|---|
| Le chaînon manquant | Reconnaître | Deux réponses d'IA : l'une vient d'un prompt complet, l'autre du même prompt privé d'une brique. Trouver la brique absente, puis l'extrait qui la trahit. |
| Le détective | Reconstituer | À partir d'une seule réponse d'IA, reconstituer les quatre briques du prompt, puis se corriger soi-même en le comparant à l'original. |
| Le saboteur | Juger | Trois prompts, dont un saboté. Le désigner, puis cocher ses briques fautives (données personnelles, information inventée, décision confiée à l'IA…). |

Chaque exercice a son lien direct (`#saboteur/S3`, par exemple), pratique pour une correction projetée. Un mémo des quatre briques reste accessible pendant les jeux.

Les personnes, entreprises et chiffres cités sont fictifs.

## Bon à savoir

- **Aucune IA n'est appelée pendant le jeu.** Les réponses d'IA sont rédigées à l'avance, pour illustrer chaque cas, et figées dans les données.
- **Les réponses des joueurs restent dans le navigateur.** La progression est gardée dans le stockage local de l'appareil et s'efface après 12 heures d'inactivité. Le bouton « Nouveau joueur » l'efface tout de suite.

## Lancer en local

Aucune dépendance, aucune compilation. Les modules JavaScript exigent un serveur :

```bash
python3 -m http.server 8000
```

puis ouvrir <http://localhost:8000>. Les tests : `node --test`.

## Modifier le contenu

Tout le contenu vit dans `donnees/administratif.json`. Il est validé au chargement : un fichier non conforme affiche la contrainte manquée au lieu d'une page blanche.

## Origine

Dérivé de [RoTaConFor](https://github.com/Anto-py/rotaconfor), la version pour futurs éducateurs.

## Licence

Antonin Bareau, avec l'aide d'un ou plusieurs LLM. [Creative Commons CC-BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
