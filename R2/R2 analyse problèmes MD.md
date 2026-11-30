# Analyse

## Loi de Hick

Aucun repérage possible, oui on a séparé état et bouton, mais ce qui est le plus important ou plus utilisé est laissé au même plan.

Il pourrait être intéressant de faire plusieurs interface selon ce qu'on veut monitorer ou piloter.

## Loi de Miller

Pas de possibilité de compréhension/rétention de l'information. L'utilisateur à du mal à retenir plus de 7 informations.

Il faudrait faire du **chunking** pour séparer boutons et états selon ce qu'ils permettent de faire, bref regrouper par grande catégorie ou point commun.

## Gestalt

Le principe de similarité et de bonne forme est bien appliqué mais de façon trop conséquante, absolument tous les états et bouttons sont sous la même forme et couleur.

L'interface manque de fond/figure, il faudrait accentuer la différence entre la figure et l'arrière plan.

# Audit critique écran

## Charge cognitive

On retrouve un nombre important d'état en bas et les boutons à droite ne sont pas explicites.

## Loi de la région commune

Les éléments sont perçus comme des groupes s’ils partagent une zone dont les limites sont clairement définies.

Il pourrait alors être intéressant de segmenter dans des sections avec des titre clairs.

# Règle AA

## Mise en page, zoom et responsive

### Redimensionnement du texte (1.4.4)

Le texte doit pouvoir être agrandi jusqu'à 200 % sans perte de contenu ni de fonctionnalité (pas de texte coupé ou superposé).

### Redistribution / Reflow (1.4.10)

Sur une largeur d'écran de 320 px (équivalent à un zoom à 400 % sur un écran standard de 1280 px), le contenu doit s'afficher sans barre de défilement horizontale.

### Espacement du texte (1.4.12)

L'interface ne doit pas casser si l'utilisateur augmente l'interligne (1,5×), l'espacement entre paragraphes (2×), entre lettres (0,12×) ou entre mots (0,16×).

### Orientation de l'écran (1.3.4)

L'affichage ne doit pas être verrouillé uniquement en mode portrait ou paysage (sauf nécessité absolue, comme un simulateur de piano ou un chèque).

**Constat :** Le zoom proposé sur l'interface est supposé pour la caméra du robot, pas de possibilité de zoomer l'interface. Si un zoom était appliqué sur l'interface, des défauts de conceptions pourrait apparaitre. N'a pas été conçu pour zoomer.

## Couleurs et contrastes

### Contraste minimum du texte (1.4.3)

Le rapport de contraste entre le texte et l'arrière-plan doit être d'au moins 4,5:1 pour le texte normal, et 3:1 pour le texte de grande taille (au moins 24 px normal ou 18,66 px gras).

### Contraste des éléments non textuels (1.4.11)

Les composants d'interface (bordures de champs de formulaire, boutons, icônes actives) et les éléments graphiques porteurs d'information (courbes d'un graphique) doivent avoir un contraste d'au moins 3:1 par rapport aux couleurs adjacentes.

**Constat :** Le contraste des boutons et états est d'un bleu un peu plus clair que le fond grâce à la bordure blanche. Mais manque de contraste suffisant.

# Correctifs proposés

- En premier, **segmenter les commandes** : on n'a pas besoin de tout voir. Créer des catégories selon le type de commande, puis afficher les boutons correspondant une fois la catégorie sélectionnée.
- Pour les états, **seuls les états critiques doivent être affichés**. Les autres pourraient être masqués dans un onglet permettant de les activer ou de les désactiver.
- Vérifier la possibilité de **garder un historique ou de logger les états** afin de faciliter leur consultation.
- Mettre en place des **sections clairement identifiées** avec des titres.