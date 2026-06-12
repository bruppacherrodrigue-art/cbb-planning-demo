# CBB — Planning de chantier (démo)

Démo en ligne d'un planning de chantier pour **CBB**, entreprise de BTP au Congo.
Page web autonome (un seul fichier `index.html`), pensée mobile d'abord, à faire
tester directement par le client.

## Ce que c'est

- **Agenda 7 jours / Mois** : rendez-vous de chantier, navigation par période.
- **Fiche du jour** : ajout / modification / suppression de rendez-vous + note libre.
- **À faire** : liste de tâches simple (commandes, locations, devis…).
- **Test WhatsApp** : on écrit un message « comme sur le terrain »
  (ex. *« RDV chantier Moungali lundi 7h, coulage de la dalle »*) et l'IA en
  déduit le rendez-vous daté. C'est l'aperçu de ce que fera le futur numéro
  WhatsApp CBB.

## Comment tester

1. Ouvrir l'URL de la démo (GitHub Pages) sur téléphone ou ordinateur.
2. Ajouter un rendez-vous, recharger la page → il est toujours là.
   Les données restent **sur l'appareil** (stockage local du navigateur), rien
   n'est envoyé sur un serveur, sauf le texte du test WhatsApp envoyé à l'IA.
3. Dans « Test WhatsApp », taper une phrase et lancer l'analyse.

## Notes techniques

- **Stockage** : `localStorage` du navigateur (clés `cbb:events`, `cbb:notes`,
  `cbb:tasks`). Effacer les données du site remet la démo à zéro.
- **IA** : le bouton « Analyser » appelle un proxy n8n qui interroge le modèle ;
  si le proxy est indisponible, une analyse locale de secours prend le relais,
  donc la démo ne casse jamais.
- Aucun secret n'est présent dans ce dépôt.

## Statut

🟡 **Démo** — version de test client, pas l'application finale. Les données
peuvent être réinitialisées à tout moment.
