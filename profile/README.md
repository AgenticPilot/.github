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

### Flux de travail

Le flux ci-dessous montre comment une demande circule entre l'humain, les agents et les services auto-hébergés.

```mermaid
flowchart TD
    HUMAIN[Humain\nrelit, arbitre, valide]

    subgraph DEMANDE[Demande et pilotage]
        TEABLE[Teable\ntickets]
        AIG[Aiguillage\nsynchronisation ticket / tâche]
        PAPERCLIP[Paperclip\ntâches et agents]
    end

    subgraph PRODUCTION[Production par les agents IA]
        CAD[Cadreur\nanalyse et plan]
        DEV[Dev Front / Dev Back\nimplémentation]
        DESIGN[Graphiste / Directeur artistique\nmaquette et identité]
        EXPLO[Explorateur\ncarte du dépôt]
        CTRL[Gardien / Contrôleur visuel\nrelecture et contrôle]
        INT[Intendant\ncoûts et suivi]
    end

    subgraph OUTILS[Services auto-hébergés utilisés]
        FORGEJO[Forgejo\ndépôts Git et PR]
        PENPOT[Penpot\nmaquettes]
        KIMAI[Kimai\ntemps]
        DOLIBARR[Dolibarr\ndevis et factures]
        MAILPIT[Mailpit\ncourriels locaux]
        OBS[Matomo / GlitchTip\nmesure et erreurs]
        PREPROD[Préprod\nvalidation visuelle]
    end

    HUMAIN -->|crée / assigne un ticket| TEABLE
    TEABLE --> AIG
    AIG -->|crée la tâche et le contexte| PAPERCLIP
    PAPERCLIP --> CAD

    CAD --> DEV
    CAD --> DESIGN
    CAD --> EXPLO
    CAD --> INT

    DEV -->|code, commits, PR| FORGEJO
    DESIGN -->|maquettes| PENPOT
    DEV -->|déploiement de test| PREPROD
    EXPLO -->|contexte technique| CAD
    INT -->|suivi des coûts| KIMAI

    DEV --> CTRL
    DESIGN --> CTRL
    CTRL -->|écart à corriger| DEV
    CTRL -->|prêt pour validation| HUMAIN

    HUMAIN -->|valide| TEABLE
    TEABLE -->|temps saisis / runs agents| KIMAI
    KIMAI -->|base de facturation| DOLIBARR
    DOLIBARR -->|devis / facture| HUMAIN

    MAILPIT -.->|notifications locales| PRODUCTION
    OBS -.->|signaux qualité| CTRL
```

Lecture du flux :

1. **Demande** : l'humain crée ou assigne un ticket dans Teable.
2. **Aiguillage** : le ticket est transformé en tâche Paperclip, avec le contexte du dépôt concerné.
3. **Cadrage** : le Cadreur analyse le besoin, lit le code et les référentiels, puis produit un plan.
4. **Réalisation** : les agents spécialisés produisent les livrables (code dans Forgejo, maquettes dans Penpot, analyse, suivi).
5. **Contrôle** : le Gardien vérifie les conventions ; le Contrôleur Visuel compare le rendu à la maquette.
6. **Validation humaine** : l'humain relit, arbitre et valide. Rien n'est considéré comme livré sans cette étape.
7. **Suivi** : les temps remontent dans Kimai, puis servent de base aux devis et factures dans Dolibarr.

### Services auto-hébergés

Tous les services sont auto-hébergés (Docker), exposés de manière contrôlée, avec inscriptions publiques fermées par défaut. Ils forment l'environnement de travail des agents.

| Service | Rôle dans le flux | Ce qu'il apporte |
|---|---|---|
| Teable | Point d'entrée des demandes | Tickets de production, statut, liens vers PR/maquettes/temps |
| Paperclip | Orchestration des agents | Tâches, consignes, mémoire, routines, suivi des runs |
| Forgejo | Production de code | Dépôts Git des projets, forks des modèles, pull requests |
| Penpot | Production visuelle | Maquettes et prototypes, source de vérité pour le contrôle visuel |
| Kimai | Suivi du temps | Temps humain et temps agent (runs convertis en entrées de temps) |
| Dolibarr | Gestion commerciale | Brouillons de devis et factures à partir du cadrage et du temps réel |
| Mailpit | Courriel local | Boîtes mail de test des agents, aucun envoi vers l'extérieur |
| Matomo | Mesure d'audience | Statistiques des sites/preprods quand c'est pertinent |
| GlitchTip | Suivi d'erreurs | Collecte des erreurs applicatives (compatible Sentry) |
| Préprods | Validation | Environnements de test des sites clients, protégés par mot de passe |
| Mattermost | Communication | Messagerie d'équipe et alertes |
| Docmost | Documentation | Wiki et documentation interne |
| n8n | Automatisation | Flux automatisés entre outils |
| Onyx | Recherche interne | Assistant RAG branché sur les sources de l'agence |
| Storybook | UI | Catalogue des composants de `boilerplates-ui` |
| Lighthouse CI | Qualité web | Historique des audits Lighthouse |
| Tolgee | Traduction | Gestion des traductions des sites |
| Documenso | Signature | Signature électronique des devis et contrats |
| Formbricks | Formulaires | Formulaires et enquêtes |
| Open WebUI (`ia-locale`) | IA locale | Interface de discussion avec des modèles locaux |
| Laya | Décision | API de classification/routage de texte |
| code-server | Développement | VS Code dans le navigateur |

Certains services sont permanents (par exemple Forgejo, Mailpit, Paperclip, Teable, surveillance/préprods) car ils portent des minuteurs ou des tâches planifiées. Les autres peuvent être démarrés à la demande et s'arrêter après inactivité.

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

### Principes

- **Humain dans la boucle** : les agents produisent, l'humain valide.
- **Données fictives** : l'agence de démonstration n'embarque pas de données réelles.
- **Secrets hors dépôt** : les secrets restent en local, jamais versionnés.
- **Outils auto-hébergés** : l'environnement est reproductible et maîtrisé.
- **Homogénéité** : les mêmes conventions s'appliquent d'un dépôt à l'autre.
