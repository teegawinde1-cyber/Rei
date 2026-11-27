# Rei AI Companion

Application Android de compagnon virtuel autour du modèle VRM original de Rei.

## Objectifs
- Afficher le modèle VRM original sans retoucher son apparence.
- Prévoir deux modes distincts : fond d'écran animé Android et personnage flottant.
- Ajouter ensuite conversation multilingue (français, japonais, anglais), voix, mémoire persistante contrôlable et initiatives configurables.

## Architecture
- Application Android native Kotlin pour les fonctions système (WebView, futur service de fond d'écran et fenêtre flottante).
- Three.js + three-vrm pour le rendu 3D dans WebView.
- Services IA côté serveur pour ne jamais exposer les clés API dans l'application.
- Mémoire locale privée, avec contrôles d'affichage, export et suppression.

## État
Prototype initial : coque Android et scène 3D préparée. Le modèle VRM sera ajouté ultérieurement dans `app/src/main/assets/models/rei.vrm`.

## Compilation
Le workflow GitHub Actions utilise Gradle et Android SDK dans le cloud. Ouvrir l'onglet **Actions** puis lancer **Android build**.

> Ne jamais committer de clé API, mot de passe, données privées ou fichier de mémoire utilisateur.
