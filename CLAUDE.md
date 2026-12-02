# Site électricien Givors

Site statique Astro, SEO local : Givors et 30 km autour. L'architecture est décrite dans `README.md`, les règles de rédaction dans `CONTENT_GUIDE.md` : à lire avant toute modification.

## Commandes

```bash
npm install
npm run dev     # http://localhost:4321
npm run build   # doit passer sans erreur ni avertissement nouveau avant chaque push
```

## Règles du projet

- Aucun tiret cadratin ni demi-cadratin dans les textes du site. Contrôle : `LC_ALL=C.UTF-8 grep -rn "[—–]" src`.
- Aucun prix, délai, statistique, qualification, label ou avis client inventé (détail dans `CONTENT_GUIDE.md`).
- Rien de lié à Helios : aucun lien, aucune mention.
- Pages villes : la règle qui décide ce que Google voit est dans `src/lib/regles.mjs` et sert aussi au sitemap (`astro.config.mjs`). Ne pas rendre indexables des pages sans contenu propre.
- Photos : seulement des photos libres de droit, déclarées dans `src/data/photos.json` (auteur, source, licence). Jamais présentées comme un chantier réalisé.
- Le site reste statique et léger : pas de framework JavaScript côté client sans vraie raison. Lighthouse doit rester à 100 en performance, accessibilité, bonnes pratiques et SEO.
- Pas d'adresse email personnelle dans le code ni dans les commits.

## Ajouter un module

| Besoin | Où |
|---|---|
| Composant réutilisable | `src/components/` |
| Nouvelle page | `src/pages/` |
| Nouveau type de contenu | `src/content/<nom>/` et son schéma dans `src/content.config.ts` |
| Réglage (téléphone, domaine, mentions légales) | `src/config.ts` |
| Styles | `src/styles/global.css`, variables de couleur en tête de fichier |
| En-tête, pied de page, balises SEO, données structurées | `src/layouts/Base.astro` |

Une nouvelle page publique a un titre de 60 caractères maximum, une description de 140 à 160 caractères, un seul titre H1, et au moins un lien depuis une page existante.

## Mise en production

`main` est la version en ligne : chaque push sur `main` est publié. Pour un module, travailler sur une branche et ouvrir une pull request. GitHub vérifie que le site se construit, Netlify (une fois branché) donne une adresse d'aperçu, et la fusion dans `main` met en ligne.
