## TD_interface_conception - par Hugo | Ewan | Sébastien
TD en lien avec le cours de conception d'interface.

## Lien Figma 

https://www.figma.com/design/M4ZFhoyDELbmDPllV75y3u/Ecran-R1-to-R4?node-id=5-5&t=ZLiUwKa3pRCHhSjF-1

# Cadrage_MD

## Persona
Prénom : Jean-Luc
| Poste : Informaticien sénior, spécialisé Robotique
| Age : 40 ans
- Utilise des interfaces quotidiennement de manière intuitive.
- Ne s'embête pas avec la Documentation expliquant les interfaces.
- Préfère aller droit au but et sans détours.
- Philosophie de vie : "moins je clique, mieux je vis"

# Interface R1
(par Ewan)

# Interface R2
(par Hugo)

# Interface R3
## Parcours Utilisateur — FleetWatch (Supervision AGV — Entrepôt B)

### 1. Arrivée et Vue d'ensemble (Écran actif : Flotte)
- **Contexte :** L'opérateur accède à l'interface **FleetWatch** dédiée à la **Supervision AGV — Entrepôt B**.
- **Navigation :** Le menu latéral gauche affiche 4 rubriques principales :
  - **Flotte** (sélectionnée par défaut)
  - **Missions**
  - **Cartographie**
  - **Alertes**
- **État global :** La zone principale présente la liste des modules de l'entrepôt sous forme de cartes individuelles.

### 2. Diagnostic rapide de l'état de la flotte
L'utilisateur identifie immédiatement le statut opérationnel de chaque module grâce aux indicateurs visuels (pastilles de couleur en haut à droite de chaque carte) :
- **AGV-100 (Pastille verte) :** Opérationnel / En service normal.
- **AGV-104 (Pastille rouge) :** Erreur critique / Arrêt d'urgence / Panne nécessitant une intervention prioritaire.
- **AGV-108 (Pastille jaune/orange) :** Avertissement / Maintenance préventive / Batterie faible ou attente.

### 3. Actions contextuelles sur un module
- **Interactions :**
  - Action_1 : L'opérateur clique sur la carte la carte d'un AGV (ex. : sur **AGV-XXX** pour investiguer le détails du module).
  - Action_2 : L'opérateur clique sur (`...`) situé en bas à droite de la carte la carte d'un AGV pour choisir de : Changer le Statut (si non automatique) | Renommer | Modifier | Supprimer/Découpler
- **Résultat attendu :**
  - Action_1 : Ouverture d'un menu contextuel ou d'un panneau de détails permettant de consulter les journaux d'erreurs, de réinitialiser le véhicule, de lui assigner une nouvelle tâche ou de le mettre en maintenance.
  - Action_2 : Ouverture d'un petit panneau présentant les actions puis les permettant suite à un clic sur l'action selectionnée.

### 4. Navigation transversale (Suite du parcours)
Selon le diagnostic effectué sur l'onglet **Flotte**, l'utilisateur poursuit son parcours via le menu latéral gauche :
- **Vers `Alertes` :** Pour consulter le détail des incidents (notamment l'erreur signalée sur les différents AGV-XXX) et acquitter les notifications.
- **Vers `Cartographie` :** Pour localiser physiquement les AGV sur le plan de l'Entrepôt B et vérifier d'éventuels blocages de circulation. Peut aussi indiquer le statut des modules.
- **Vers `Missions` :** Pour réaffecter les tâches d'un AGV, ou consulter les Missions en cours.

# Interface R4
(par Ewan ou Hugo)

# Critères de succès
## *Critère 1*
Chaque bouton ou interaction doit être visible, l'utilisateur sait directement sur quoi il peut cliquer et sur quoi il ne peut pas.
## *Critère 2* 
Chaque texte est lisible de près comme de loin, présente et conserve également une cohérence avec ce qu'il indique (Titre, descriptif, bouton, etc.).
## *Critère 3* 
Dans le code, il doit y avoir un balisage parfait. Cela permet d'avoir une meilleure navigation pour les utilisateurs présentant des handicapes ou l'absence d'une souris (navigation avec Tabulation facilité).
## *Critère 4* 
Les couleurs doivent respecter une cohérence, mais surtout permettre un contraste sur les éléments présentés. Cela permet de conserver la lisibilité de chaque élément affiché, et peut aussi mieux souligner *le critère 1*.
