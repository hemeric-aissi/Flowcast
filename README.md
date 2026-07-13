# Flowcast

Application de streaming personnelle (client IPTV) développée en React Native / Expo.
Usage strictement personnel et privé — non distribuée publiquement.

## ⚠️ Avertissement

Cette application est un client développé à des fins personnelles et éducatives.
Elle ne fournit, n'héberge ni ne distribue aucun contenu. Elle se connecte
uniquement à des sources IPTV pour lesquelles l'utilisateur dispose des
droits d'accès légitimes.

## Stack technique

- React Native (Expo, TypeScript)
- react-native-video (lecture HLS/M3U8)
- Zustand (state management)
- EAS Build (compilation cloud iOS/Android)

## Prérequis

- Node.js 18+
- Compte Expo (gratuit)
- Compte Apple ID (pour déploiement iOS via EAS)

## Installation

\`\`\`bash
npm install
npx expo start
\`\`\`

## Build iOS (via EAS, sans Mac)

\`\`\`bash
npm install -g eas-cli
eas login
eas build:configure
eas build --platform ios --profile development
\`\`\`

## Structure du projet

Voir `/app` pour les écrans, `/src` pour la logique métier.

## Roadmap

- [ ] Authentification multi-comptes
- [ ] Catalogue Live / VOD / Séries
- [ ] Lecteur vidéo avec contrôles custom
- [ ] Téléchargement offline
- [ ] Favoris et historique

## Licence

Usage personnel uniquement — voir LICENSE.
