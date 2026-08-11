# Pitch Room

Version PWA prête à héberger.

## Installation sur iPhone
1. Héberge le dossier sur un service HTTPS.
2. Ouvre `index.html` via son adresse HTTPS dans Safari.
3. Partager → Ajouter à l’écran d’accueil.
4. Lance Pitch Room depuis l’icône.

## Micro
Le navigateur doit être en HTTPS pour autoriser le micro. Au premier clic sur « Activer le micro », accepte l'autorisation.

## Audio
Cette version conserve Tone.js et les samples Salamander depuis Internet. Le service worker met en cache l'application, mais les ressources audio externes ne sont pas entièrement embarquées localement.

Pour une version 100 % hors ligne, il faudra aussi télécharger/localiser Tone.js et les samples audio, puis modifier leurs chemins.
