<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/jarvis.png" />
    <img src="https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/jarvis-clair.png" alt="Jarvis" width="120" />
  </picture>
</p>

<h1 align="center">Jarvis</h1>

<p align="center">
  <strong>Le bot Discord du serveur O3G3</strong><br/>
  La musique du vocal, les meilleures répliques des copains à rejouer d'une touche, une voix qui imite la vôtre, et vos parties de League of Legends racontées en direct.
</p>

<p align="center">
  <a href="https://o3g3.codecrafted.fr">Site des membres</a>
</p>

---

## Le projet

Jarvis vit dans le salon vocal d'un serveur Discord entre amis. Il joue la musique, enregistre et rejoue les moments marquants, parle avec la voix de chacun, et suit les parties de League of Legends du groupe.

### Fonctionnalités

- **Musique** — Catalogue Deezer, playlists, file d'attente commune, lecteur dans la discussion du salon vocal
- **Soundboard** — Enregistrer la voix d'un ami en maintenant un bouton, rattraper ses dix dernières secondes d'un appui bref, couper, nommer et rejouer les samples, depuis un Stream Deck ou le site
- **Voix de Jarvis** — Synthèse vocale qui reprend la voix des membres, chacun enregistrant la sienne en lisant quelques phrases au micro
- **Commandes vocales** — Mot d'activation et commandes parlées dans le salon
- **League of Legends** — Comptes Riot reliés, parties d'ARAM du chaos retrouvées sans l'historique de Riot, classement des défis ARAM entre amis, annonces de fin de partie
- **Administration** — Back-office : régie, samples, voix, joueurs, auto-modération, réglages du serveur, comptes, journal, statistiques

---

## Architecture

Jarvis est un **monorepo de sous-modules Git**, tout en **TypeScript** sauf le service vocal, en Python.

| Service | Rôle |
|---------|------|
| **Jarvis-Bot** | Le bot Discord, et l'API du back-office et du site des membres |
| **Jarvis-Backoffice** | Administration, connexion par Authentik |
| **Jarvis-Site** | Site des membres du serveur, connexion par Discord |
| **Jarvis-TTS** | Synthèse vocale aux voix clonées, sur processeur |
| **Jarvis-Deck** | Jarvis Deck, le plugin Stream Deck des membres |

---

## Santé du projet

Chaque service publie l'issue de sa dernière CI sur `main`.

| Service | CI |
|---------|:---:|
| **Jarvis-Bot** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-bot.json) |
| **Jarvis-Backoffice** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-backoffice.json) |
| **Jarvis-Site** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-site.json) |
| **Jarvis-TTS** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-tts.json) |
| **Jarvis-Deck** | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-deck.json) |

---

## Stack technique

| Domaine | Outils |
|---------|--------|
| Bot | Node.js 26, discord.js 14, @discordjs/voice, Express 5, MongoDB (Mongoose 9) |
| Interfaces | Vue 3, Vuetify 4, Vite 8, Nuxt 4, Pinia, ECharts |
| Voix | Python 3.11, FastAPI, Pocket TTS, XTTS v2 |
| Plugin | SDK Stream Deck d'Elgato |
| Hébergement | Docker Swarm, Traefik, Cloudflare |
| Qualité | Vitest, ESLint, SonarQube, GitHub Actions sur runners auto-hébergés |
