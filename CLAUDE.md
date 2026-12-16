@AGENTS.md

# Portfolio de Clément Pellat — règles pour Claude

Site statique Next.js (export dans `out/`) publié sur GitHub Pages à chaque push sur `main`.
Le contenu est édité de deux façons, qui doivent rester compatibles :
- **Sveltia CMS** (`/admin`, config dans `public/admin/config.yml`) qui commite directement sur `main` ;
- **à la main / par Claude**, dans les fichiers de `content/`.

## Avant toute modification

1. `git pull` — Sveltia commite sur `main` à tout moment ; partir d'un état à jour évite les conflits.
2. Pour du contenu, ne toucher qu'à `content/` (et `public/` pour les médias). Ne jamais écrire de texte affiché en dur dans `components/` : il doit rester éditable depuis Sveltia.
3. Si un champ nouveau est nécessaire, le changement se fait à trois endroits ensemble : `public/admin/config.yml`, `lib/types.ts` et `lib/content.ts`.

## Où vit le contenu

| Section | Fichiers | Format |
|---|---|---|
| Profil, À propos, expertises | `content/profile.json` + `profile.en.json` | JSON |
| Stack | `content/stack.json` + `stack.en.json` | JSON (`rows[]`) |
| Recommandations | `content/recommendations.json` + `.en.json` | JSON (`items[]`) |
| Projets | `content/projects/<id>.md` + `<id>.en.md` | Markdown, tout dans le frontmatter |
| Expériences (Laboratory) | `content/experiments/<id>.md` + `<id>.en.md` | Markdown, tout dans le frontmatter |
| Liaisons du Laboratory | `content/lab.json` (`edges[]`, sans version EN) | JSON |
| CV, photo, images | `public/` (images de projets : `public/projects/`) | référencés par chemin `/fichier` |

Le schéma de référence de chaque champ est `public/admin/config.yml` ; les types sont dans `lib/types.ts`.

## Règles bilingues (FR / EN)

- Le **français est la source** : fichier sans suffixe. L'anglais est le jumeau suffixé `.en`.
- Toute modification de texte se fait **dans les deux langues, dans le même commit**.
- Les champs structurels (`order`, `status`, `accent`, `x`, `y`, `year`, `tech`, `images`, URL des `links`, `id`/`source`/`name` des recommandations, `email`, `phone`, `resume`, `photo`…) ne sont lus **que dans le fichier français**. Les modifier en FR ; dans le fichier EN, les recopier à l'identique ou les omettre, ne jamais y mettre une valeur différente.
- Listes rapprochées **par rang** (`stack.rows`, `links`) : ajouter, retirer ou réordonner un élément en FR **et** au même rang en EN.
- Un texte EN manquant retombe sur le FR : jamais bloquant, mais à éviter.

## Valeurs autorisées

- `status` projet : `Delivered` | `In development` (une autre chaîne s'affiche en gris).
- `status` expérience : `Prototype` | `Ongoing` | `Paused` | `Abandoned`.
- `accent` : `green` | `cyan` | `yellow` | `red` | `violet`.
- `order` : entier, plus petit = affiché en premier (999 par défaut).
- Nom de fichier d'un projet / d'une expérience = son `id` (slug kebab-case). Les `from`/`to` de `lab.json` référencent ces `id`.
- `x`/`y` des expériences : laisser vide pour le placement automatique.

## Ton et positionnement

- Développeur fullstack TypeScript (React, Node.js / Nest.js) depuis 2020, orienté systèmes intégrant des LLM : agents, RAG, évaluation, coûts, observabilité.
- Cible : missions en remote, freelance ou CDI ; retour en France en février 2027.
- Style : concret et factuel, des résultats et des choix techniques plutôt que des adjectifs. Pas de superlatifs, pas d'emojis. Projets structurés en mission → problème → méthode → résultat.
- Ne jamais inventer un chiffre, un client ou un résultat : demander si l'info manque.

## Vérifier avant de pousser

Le déploiement (`.github/workflows/deploy.yml`) échoue si l'un de ces scripts échoue — les lancer localement :

```bash
npm run typecheck && npm run lint && npm test && npm run build
```

`npm run check:content` liste le contenu encore incomplet (il sort en erreur tant qu'il reste des placeholders, c'est normal) : utile pour savoir quoi remplir, pas bloquant.

Messages de commit courts, en français, préfixés par la zone : `content(projects): …`, `content(profile): …`, `feat: …`, `fix: …`.
