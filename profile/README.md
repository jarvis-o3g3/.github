<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/bannieres/jarvis-sombre.png">
    <img alt="Jarvis, le bot Discord du serveur O3G3" src="https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/bannieres/jarvis-clair.png" width="100%">
  </picture>
</p>

<p align="center">
  <strong>La musique du vocal, des vidéos à regarder ensemble, les meilleures répliques des copains à rejouer d'une touche, une voix qui imite la vôtre, et vos parties de League of Legends racontées en direct.</strong>
</p>

<p align="center">
  <a href="https://o3g3.codecrafted.fr"><img alt="Ouvrir le site des membres" src="https://img.shields.io/badge/Ouvrir_le_site_des_membres-FF8D63?style=for-the-badge"></a>
</p>

Jarvis vit dans le salon vocal d'un serveur Discord entre amis. On lui parle, on le pilote depuis Discord, un site ou un Stream Deck, et tout le monde voit la même chose au même moment.

## Ce qu'il sait faire

| Musique | Cinéma |
| :---: | :---: |
| ![Le morceau en cours, la file d'attente et les playlists](https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/captures/musique.webp) | ![Une vidéo regardée ensemble, avec le chat à côté](https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/captures/cinema.webp) |
| Le catalogue Deezer, des playlists à plusieurs et une file d'attente commune | Une vidéo au même endroit pour tous, avec un chat et sans les passages sponsorisés |
| **Soundboard** | **Voix** |
| ![Les membres du salon à enregistrer, et les samples à rejouer](https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/captures/soundboard.webp) | ![Un texte à faire dire, avec le choix de la voix](https://raw.githubusercontent.com/jarvis-o3g3/.github/main/assets/captures/tts.webp) |
| Rattraper les dix dernières secondes d'un ami, les couper, les ranger, les rejouer | Faire dire un texte à Jarvis, avec sa voix ou celle d'un membre qui a créé la sienne |

<sub>Captures faites avec des données de démonstration.</sub>

- **Assistant vocal** : « Jarvis, mets du Daft Punk », « Jarvis, qui a gagné hier soir ? ». Il comprend, agit et répond à voix haute.
- **League of Legends** : parties retrouvées et annoncées, défis ARAM comparés entre amis, palmarès de la soirée.
- **Stream Deck** : tout cela au bout des doigts, dans un profil qui se met à jour seul.
- **Administration** : régie, auto-modération, rôles et permissions, journal et statistiques.

## Comment c'est fait

```mermaid
flowchart LR
    site["<b>Site des membres</b>"] --> bot
    admin["<b>Back-office</b>"] --> bot
    deck["<b>Stream Deck</b>"] --> bot
    bot["<b>Bot</b><br/>il décide de tout"] <--> discord(["Discord"])
    bot --> tts["<b>Service vocal</b>"]
```

| Service | Rôle | Outils | Production |
| --- | --- | --- | :---: |
| **Jarvis-Bot** | Le bot Discord, et l'API de tous les autres | Node.js 26, discord.js 14, Express 5, MongoDB, Claude | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-bot.json) |
| **Jarvis-Site** | Le site des membres, connexion par Discord | Nuxt 4, Vuetify 4, Pinia | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-site.json) |
| **Jarvis-Backoffice** | L'administration, connexion par Authentik | Vue 3, Vuetify 4, Vite 8, ECharts | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-backoffice.json) |
| **Jarvis-TTS** | Les voix clonées, sur processeur, et l'écoute de « Jarvis » | Python 3.11, FastAPI, Pocket TTS | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-tts.json) |
| **Jarvis-Deck** | Le plugin Stream Deck des membres | SDK Stream Deck, TypeScript | ![production](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjarvis-o3g3%2F.github%2Fmain%2Fbadges%2Fjarvis-deck.json) |

L'ensemble tourne avec Docker Swarm, derrière Traefik et Cloudflare. Chaque push est vérifié par GitHub Actions et SonarQube. Les dépôts sont privés.
