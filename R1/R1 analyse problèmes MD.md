# Analyse UX/UI (R1)

## Texte « Reset » illisible (gris #e6e7ec sur blanc)

**Constat :** Le texte du bouton « Reset » est gris très clair (#e6e7ec) sur fond blanc : contraste de 1,23, très loin du minimum requis de 4.5 pour AA WCAG.

**Correctif :** Texte foncé ( ex noir ) sur le bouton blanc (ou texte blanc sur fond foncé) pour atteindre un contraste d'au moins 4,5. Reset reste une action secondaire : il doit être lisible, pas mis en avant. Donc la couleur blanche est un bon choix.

**Loi / règle :** WCAG AA 4.5 (Contraste minimum).

## Bouton STOP collé à « Reset »

**Constat :** Le bouton STOP est petit et collé au bouton « Reset ». Il est dangereux de placer STOP et Reset côte à côte : risque d'appuyer sur l'un à la place de l'autre.

**Correctif :** Bouton STOP bien séparé du reste, avec un texte explicite (« ARRÊT »).

**Loi / règle :** Loi de Fitts (taille et emplacement des boutons), loi de von Restorff en complément (le rouge isolé se repère immédiatement).

## Contraste insuffisant des cartes de jog

**Constat :** Manque de contraste entre le bleu nuit #11172a et le bleu gris #20293b : 1,22.
Les textes J1 à J6 et les boutons - / + sont peu visibles.

**Correctif :** Renforcer les boutons (au moins 4,5).

**Loi / règle :** WCAG AA 4.5 (Contraste minimum).

## Bouton « Lancer le programme »

**Constat :** Action principale en bleu électrique sur fond bleu foncé : sa couleur n'évoque pas le démarrage et un seul clic suffit à lancer le robot.

**Correctif :** Bouton vert (Green 600) avec texte blanc et demande de confirmation avant le lancement.

**Loi / règle :** Convention de couleurs (vert = démarrage), loi de von Restorff.

## Boutons + et − trop petits

**Constat :** Les boutons - et + du jog sont trop petit.

**Correctif :** Agrandir les boutons - et + (au moins 44 px).

**Loi / règle :** WCAG AA 44 px (Taille de la cible).

## Mise en page déséquilibrée

**Constat :** Le panneau de gauche est beaucoup trop vide, et le bouton principal est placé à droite plutôt qu'au centre alors qu'il s'agit de l'action.

**Correctif :** Utiliser l'espace libre du panneau de gauche pour mettre le bouton principal en dessous.

**Loi / règle :** Équilibre et hiérarchie visuelle de la mise en page, loi de Fitts (cibles plus grandes).

## Vitesse et mode peu visibles

**Constat :** « Vitesse override 60 % · Mode T1 » est écrit en petit texte gris, placé après l'action principale : l'utilisateur risque de lancer le programme sans voir ces réglages.

**Correctif :** Afficher la vitesse et le mode en grand, dans l'en-tête ou juste au-dessus du bouton « Lancer le programme ».

**Loi / règle :** Équilibre et hiérarchie visuelle de la mise en page, loi de Fitts (cibles plus grandes).

## Pas de bouton Pause

**Constat :** On peut lancer le programme, mais seul STOP permet de l'interrompre : impossible de mettre en pause.

**Correctif :** Ajouter un bouton Pause.

**Loi / règle :** Contrôle et liberté de l'utilisateur.

## Pas de barre de progression pour « cycle 12/40 »

**Constat :** L'avancement du programme n'est indiqué que par un petit texte « cycle 12/40 ».

**Correctif :** Ajouter une barre de progression avec le temps restant estimé.

**Loi / règle :** Visibilité de l'action en cours.