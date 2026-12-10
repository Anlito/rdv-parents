# Rendez-vous parents-professeur principal

> Contexte à lire si besoin (pas plus) : `../../_claude/prof-techno.md`, `../../_claude/regles-code.md`, `../../_claude/verification.md` (avant de finir). Le README est un long historique : n'en lire que la section utile.

Formulaire des parents (`index.html`) + planning du prof (`prof.html`). Les réponses vont dans un Google Sheet via Apps Script (`Code.gs`).

- Dépôt : Anlito/rdv-parents. Réglages de la réunion dans `config.js` (`scriptUrl`, `reunion`, `limite`, `tranches`).
- **La clé n'est jamais écrite dans le dépôt** (elle reste dans le script Google).
- Après une modification de `Code.gs` : Gérer les déploiements > Modifier > Nouvelle version (garde la même adresse).
