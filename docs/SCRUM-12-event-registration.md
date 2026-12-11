# SCRUM-12 : S'inscrire à un événement

## Objectif
Permettre aux étudiants de s'inscrire à un événement disposant de places et bloquer l'inscription dès qu'il n'y a plus de place disponible.

## Règles de fonctionnement
- L'inscription nécessite un événement encore ouvert et au moins une place disponible.
- Chaque inscription valide décrémente le compteur de places restantes.
- Lorsque le nombre de places atteint 0, l'événement passe en statut complet et aucune nouvelle inscription n'est acceptée.
- Un message clair informe l'utilisateur du succès ou du blocage de l'inscription.
- La validité de l'adresse e-mail de l'étudiant est vérifiée avant de confirmer l'inscription.

## Critères d'acceptation vérifiés
- Un bouton « S'inscrire » est visible s'il reste des places disponibles.
- Un message de confirmation s'affiche lors d'une inscription réussie.
- Si l'événement est complet, l'inscription est bloquée avec la mention « Événement complet ».
- Le nombre de places disponibles est mis à jour après chaque inscription.
