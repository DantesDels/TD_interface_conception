# Audit interface – R3

## Frictions liées à l’interface R3

- Explorateur de fichiers / dossiers trop vague, pas d’informations ni de court descriptif.
- Noms de fichiers / dossiers ne sont pas assez explicites. La seule information utile serait « Entrepôt B ».
- L’explorateur offre une vision d’ensemble sur le contenu, ce qui peut être bien dans certains cas. Cependant dans ce cas d’usage, le contenu est plus présenté dans un fourre tout, que dans une fenêtre rangée. Il manque des options de tri, ainsi qu’une possible barre de recherche, qui pourrait ainsi faciliter la recherche d’élément.

## Risques AA liées à l’interface R3 - Source : <https://lawsofux.com/fr/>

- **Loi de Fitts** : Le temps nécessaire pour atteindre une cible est dépendant de distance et de la taille de cette cible. Ce qui peut être appliqué au contraste.

  - Problème de contraste sur l’indicateur en haut à droite : « 40 unités », présenté avec une police gris clair sur un fond blanc, rendant le texte presque illisible.

    - <https://lawsofux.com/fr/loi-de-fitts/>

- **Loi de Hick & Effet de graduation de but : **Le temps nécessaire pour prendre une décision augmente avec le nombre et la complexité des choix. La tendance à s’approcher d’un objectif augmente avec la proximité de l’objectif. Plus les utilisateurs sont proches de l’accomplissement de la tâche, plus ils s’y emploient rapidement.

  - Manque d’informations sur le balisage présenté (point de couleur : rouge, orange, vert). On ne sait pas à quoi cela peut correspondre, et peut mener à une mauvaise interprétation des balises. Les utilisateurs ne savent donc pas par quoi commencer, rendant le choix des priorités impossible.

    - <https://lawsofux.com/fr/loi-de-hick/>
    - <https://lawsofux.com/fr/effet-de-gradation-du-but/>

- **Loi Miller : **Trop d’informations affichées simultanément. Une personne moyenne ne peut conserver que 7 (plus ou moins 2) éléments dans sa mémoire de travail.

  - Pour le peu d’informations présentés dans les tuiles comprenant les informations des fichiers / dossiers, ces dernières sont relativement larges, prenant ainsi de la place pour rien. Réduire leur taille permettrait d’afficher un nombre d’éléments plus important dans le même champ de vision.

    - <https://lawsofux.com/fr/loi-de-miller/>

## Restitution flash

| Loi    | Problème                      | Correctif                                              | Source   |
|--------|-------------------------------|--------------------------------------------------------|----------|
| Fitts  | Compteur d'unités peu visible | Foncer la couleur du texte, police plus lisible        | [Fitts]  |
| Hick   | Indicateurs couleur flous     | Ajouter un libellé (en cours, en progrès, à traiter)   | [Hick]   |
| Miller | Trop d'éléments affichés      | Recherche, tri, onglets de catégorie, tri par priorité | [Miller] |

[Fitts]: https://lawsofux.com/fr/loi-de-fitts/
[Hick]: https://lawsofux.com/fr/loi-de-hick/
[Miller]: https://lawsofux.com/fr/loi-de-miller/
