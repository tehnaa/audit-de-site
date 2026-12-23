# audit-de-site

Un skill pour Claude qui audite un site web à partir de son adresse et liste ce qu'il faut corriger, du plus important au moins important.

Créé avec l'aide de l'IA.

## Ce qu'il vérifie
1. Le message : la promesse et le bouton d'action.
2. La structure de la page.
3. Le texte : clair, sans jargon, avec des faits.
4. Le design, y compris l'aspect "fait par une IA".
5. L'affichage sur téléphone.
6. L'accessibilité : contrastes, images, clavier.
7. Les bases techniques : vitesse, titre de page, liens.

Chaque point vient avec sa preuve, une correction proposée et l'effort estimé. L'audit finit par les 3 premières choses à faire cette semaine.

## Utilisation
1. Télécharge le fichier `SKILL.md` de ce dépôt.
2. Ajoute-le comme skill dans Claude (Claude Code : dossier `.claude/skills/audit-de-site/`, ou import dans les réglages de skills de ton compte).
3. Écris par exemple : « Audite ce site : https://exemple.fr »

## Licence
MIT, voir le fichier `LICENSE`.
