# Audit Interface r4

## Compréhension

**Inexistante :** Que représente le graphique ainsi que le quadrillage ?

- En haut à gauche on retrouve les coordonnées, mais pourquoi y a t'il plusieurs x et y différents en valeur ?
- Que représente les cubes bleu en bas à gauche ?

## Problèmes d'interface

Les paramètres présent dans la barre lattérale semble recenser tous les paramètres et les affichent tous. En résulte une longue liste que l'on peut défiler, il faudrait premièrement segmenter les paramètres selon ce qu'ils sont ainsi qu'avoir la possibilité d'activer ou désactiver. Peut être faire du chunking ?

### Titre

Le titre n'est pas très claire et pourrait prendre un espace plus important sur cet longue bande blanche.

### Contraste

Les paramètres et le titre sont en blanc tandis que le graphique est lui d'un bleu foncé.

On a un contrast light mode/dark mode. Il pourrait être intéressant de plus uniformiser.

## WCAG 2.1 AA

### Loi Miller

Trop d’informations affichées simultanément. Une personne moyenne ne peut conserver que 7 (plus ou moins 2) éléments dans sa mémoire de travail.

- Pourquoi afficher tous les paramètres simultanément ? Personellement je créerais sur la barre lattérale droite des sections titrés représentant la catégorie du paramètre. Puis dans cet section on y retrouverait les différents paramètres concernés. Là aussi pas besoin d'afficher forcément tous les paramètres, afficher d'abord paramètre critique.

### Loi de Fitts

Le temps nécessaire pour atteindre une cible est dépendant de distance et de la taille de cette cible. Ce qui peut être appliqué au contraste.

- Problème de contraste entre graphique et paramètes + titre, actuellement on a l'impression d'avoir pour le graph un dark mode tandis que le titre et paramètres sont en light mode.

### Loi de la région commune

Les éléments ont tendance à être perçus comme des groupes s’ils partagent une zone dont les limites sont clairement définies.

- En revient donc à la segmentation des paramètres en zone claire