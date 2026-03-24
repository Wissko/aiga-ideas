# 🎙️ AIGA Ideas — Voice Recorder

Mobile web app pour capturer des idées vocalement.

## Utilisation
1. Ouvrir https://wissko.github.io/aiga-ideas sur ton téléphone
2. Ajouter à l'écran d'accueil
3. Appuyer sur 🎙️, parler, sauvegarder

## Setup n8n
- Importer `ideas-workflow.json` dans n8n
- Configurer `OPENAI_API_KEY` dans les variables d'environnement
- Remplacer `WEBHOOK_URL` dans `index.html` par l'URL de ton webhook n8n
