# Smart Residence Parking

Application web de gestion et de contrôle d'accès au parking d'une résidence. Elle répond à une question, à chaque passage : **ce véhicule a-t-il le droit d'entrer maintenant ?**

![Tableau de bord](screenshots/02-interface-generale.png)

> Ce dépôt présente le projet (version 1.0.0, novembre 2026). Il ne contient pas le code source.
> Les captures utilisent une résidence fictive et des données inventées.

## Le problème

Dans une résidence avec des locations saisonnières, les véhicules autorisés changent chaque semaine. Une liste papier ou un tableur devient vite faux, et personne ne pense à retirer les accès après un départ.

## Fonctionnalités

- **Séjours temporaires** : les véhicules sont autorisés de l'arrivée au départ, puis refusés automatiquement.
- **Contrôle d'accès** : le gardien saisit une plaque et voit la décision avec son motif.
- **Registre des véhicules** : les doublons sont bloqués, même si la plaque est saisie différemment (`ab 123 cd` = `AB-123-CD`).
- **Historique et rapports** : chaque tentative d'accès est enregistrée ; exports CSV et PDF.
- **Quatre rôles** : administrateur, gestionnaire, agent d'accueil, lecture seule. Les droits sont vérifiés par le serveur.
- **Sécurité** : blocage du compte après 5 erreurs de mot de passe, journal d'audit, effacement automatique des données anciennes.

## Règle de décision pour un séjour

| Moment du passage (entrée) | Décision |
| --- | --- |
| Avant l'arrivée | Refusé |
| Entre l'arrivée et le départ | Autorisé |
| Après le départ | Refusé |
| Séjour annulé | Refusé |

Une tolérance réglable (60 minutes par défaut) s'applique autour de l'arrivée et du départ, sauf pour un séjour annulé. Les sorties sont toujours autorisées.

## Captures

| Accès autorisé | Accès refusé |
| --- | --- |
| ![Accès autorisé](screenshots/08-acces-autorise.png) | ![Accès refusé, séjour annulé](screenshots/08c-acces-refuse-sejour-annule.png) |

| Séjours temporaires | Lecture de plaque incertaine |
| --- | --- |
| ![Séjours](screenshots/07-sejours.png) | ![Lecture incertaine](screenshots/09b-simulateur-lecture-incertaine.png) |

| Historique des accès | Journal d'audit |
| --- | --- |
| ![Historique](screenshots/10-historique.png) | ![Journal d'audit](screenshots/13-journal-audit.png) |

![Utilisateurs et rôles](screenshots/12-utilisateurs.png)

## Technologies

- Base de données : PostgreSQL
- Environnement de la base : Docker Compose

## Limites actuelles

- La caméra de lecture de plaques et la barrière sont **simulées**. Aucun matériel réel n'est relié.
- L'interface en arabe est en version bêta.
- Un audit de sécurité et des essais sur site sont nécessaires avant une exploitation réelle.
