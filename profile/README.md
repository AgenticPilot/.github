# AgenticPilot

AgenticPilot regroupe des boilerplates et un système d'agence IA pensé pour produire des projets web de façon cohérente, observable et reproductible.

L'idée est simple : partir de bases de code partagées, puis faire travailler des agents IA dans un cadre outillé (tickets, dépôts Git, maquettes, temps, facturation, contrôle qualité), avec un humain qui relit et valide.

## Les boilerplates

L'organisation maintient des boilerplates pour plusieurs stacks, alignés sur les mêmes conventions (scripts, cibles Make, Docker, arborescence, CI, documentation).

| Dépôt | Rôle |
|---|---|
| `boilerplate-next` | Base Next.js |
| `boilerplate-svelte` | Base SvelteKit |
| `boilerplate-nuxt` | Base Nuxt |
| `boilerplate-astro` | Base Astro |
| `boilerplate-hono` | Base API Hono |
| `boilerplate-symfony` / `boilerplate-api-platform` | Base Symfony / API Platform |
| `boilerplate-html` | Base HTML |
| `boilerplate-static` | Base statique |
| `boilerplates-ui` | Bibliothèque de composants UI commune |
| `boilerplates-commun` | Éléments partagés entre boilerplates |

Objectif : éviter les divergences entre projets. Quand un composant, un utilitaire, une règle ou une convention devient réutilisable, il est promu dans le dépôt de référence puis répercuté sur les boilerplates concernés.

## L'agence

Le dépôt `agence` est le cœur opérationnel. C'est une agence fictive complète, mais fonctionnelle : elle fournit l'environnement dans lequel des agents IA travaillent comme une petite équipe de production.

Elle rassemble :

- des **services auto-hébergés** (gestion de tickets, suivi du temps, forge Git, maquettes, facturation, messagerie, observabilité, documentation) ;
- des **commandes** qui donnent aux agents une interface stable vers ces services ;
- des **données de démonstration** fictives ;
- une **organisation Paperclip** (agents, consignes, règles, mémoire, routines) ;
- un outillage de **maquettage** (maquettes décrites en Python et poussées dans Penpot).

### Une équipe d'agents, avec un humain au bout

L'organisation « Agence » s'appuie sur des rôles spécialisés et une chaîne de relecture. L'humain reste responsable de la validation finale.

| Agent | Rôle principal |
|---|---|
| Cadreur | Analyse le ticket, lit le code et la documentation, produit le plan d'exécution |
| Dev Front | Implémente les évolutions front-end |
| Dev Back | Implémente les évolutions back-end |
| Explorateur | Cartographie les dépôts et prépare le contexte |
| Gardien | Vérifie les conventions et relit les livrables |
| Contrôleur Visuel | Compare le rendu à la maquette |
| Directeur Artistique | Porte l'identité et la cohérence visuelle |
| Graphiste | Produit les maquettes Penpot |
| Intendant | Suit les coûts et la rentabilité |

Les décisions techniques s'appuient sur des référentiels officiels (par exemple RGAA, WCAG, ASVS, RGESN, PSR) plutôt que sur des habitudes implicites.

### Le flux de travail

1. **Ticket** : une demande est créée et assignée dans l'outil de tickets.
2. **Aiguillage** : le ticket devient une tâche agent, avec le contexte du dépôt concerné.
3. **Cadrage** : le Cadreur produit une fiche et un plan d'exécution.
4. **Réalisation** : l'agent spécialisé produit le livrable (code, maquette, analyse, contrôle).
5. **Contrôle** : conventions, qualité et cohérence visuelle sont vérifiées.
6. **Validation humaine** : un humain relit, fusionne et valide.
7. **Suivi** : le temps, les coûts et la facturation sont tracés.

Chaque étape laisse une trace (ticket, tâche, commentaires, temps, commit/PR, préprod, facture), ce qui rend le travail des agents observable et auditable.

### Principes

- **Humain dans la boucle** : les agents produisent, l'humain valide.
- **Données fictives** : l'agence de démonstration n'embarque pas de données réelles.
- **Secrets hors dépôt** : les secrets restent en local, jamais versionnés.
- **Outils auto-hébergés** : l'environnement est reproductible et maîtrisé.
- **Homogénéité** : les mêmes conventions s'appliquent d'un dépôt à l'autre.
