# AgenticPilot

AgenticPilot regroupe des boilerplates et un système d'agence IA pour produire des projets web de façon cohérente, observable et reproductible.

Le principe : des agents IA réalisent le travail dans un cadre outillé, et un humain garde la main sur les décisions importantes.

## 1. Rôle de l'humain

L'humain est le point de décision de l'agence. Les agents produisent, proposent et tracent leur travail, mais ils ne valident pas seuls.

- **Définir le besoin** : créer le ticket, préciser le contexte, fixer les priorités.
- **Arbitrer** : trancher les choix métier, design ou techniques quand il y a plusieurs options.
- **Relire** : vérifier le code, les maquettes et les livrables avant intégration.
- **Valider** : décider quand un travail est terminé, livrable ou facturable.
- **Garder la responsabilité** : les accès sensibles, les décisions finales et la relation client restent côté humain.

## 2. Les agents IA

Les agents sont organisés comme une petite équipe de production. Chaque agent a un rôle précis, des consignes, et rend compte à un responsable (un autre agent ou l'humain).

| Agent | Rôle | Rend compte à |
|---|---|---|
| Cadreur | Analyse le ticket, lit le code et la documentation, produit le plan d'exécution | Humain |
| Dev Front | Implémente les évolutions front-end | Cadreur |
| Dev Back | Implémente les évolutions back-end | Cadreur |
| Explorateur | Cartographie les dépôts et prépare le contexte technique | Cadreur |
| Graphiste | Produit les maquettes | Directeur artistique / Cadreur |
| Directeur artistique | Porte l'identité visuelle et la cohérence graphique | Cadreur |
| Gardien | Vérifie les conventions et relit les livrables | Cadreur |
| Contrôleur visuel | Compare le rendu réel à la maquette | Gardien |
| Intendant | Suit les coûts, les temps et la rentabilité | Cadreur |

Les décisions techniques s'appuient sur des référentiels officiels (par exemple RGAA, WCAG, ASVS, RGESN, PSR) plutôt que sur des habitudes implicites.

## 3. Les services auto-hébergés

Les services sont des applications auto-hébergées (Docker), avec inscriptions publiques fermées par défaut. Ils fournissent aux agents un environnement de travail concret et traçable.

| Service | Rôle | Utilisé pour |
|---|---|---|
| Teable | Tickets | Créer, suivre et qualifier les demandes |
| Paperclip | Orchestration | Porter les tâches, consignes, mémoire et runs des agents |
| Forgejo | Forge Git | Héberger les dépôts, branches et pull requests |
| Penpot | Maquettage | Produire et consulter les maquettes |
| Kimai | Temps | Suivre le temps humain et le temps des agents |
| Dolibarr | Gestion commerciale | Produire les devis et factures |
| Mailpit | Courriel local | Tester les emails sans envoi réel vers l'extérieur |
| GlitchTip | Erreurs | Remonter les erreurs applicatives |
| Matomo | Audience | Mesurer l'audience des sites/preprods |
| Préprod | Validation | Tester un site avant mise en production |
| Mattermost | Messagerie | Échanger et recevoir des alertes |
| Docmost | Documentation | Centraliser la documentation |
| n8n | Automatisation | Relier des outils par des flux automatisés |
| Onyx | Recherche interne | Interroger les sources de l'agence (RAG) |
| Storybook | Composants UI | Consulter la bibliothèque de composants |
| Lighthouse CI | Qualité web | Suivre les audits Lighthouse |
| Tolgee | Traduction | Gérer les traductions |
| Documenso | Signature | Signer devis et contrats |
| Formbricks | Formulaires | Créer des formulaires et enquêtes |
| Open WebUI (`ia-locale`) | IA locale | Discuter avec des modèles locaux |
| code-server | IDE web | Ouvrir VS Code dans le navigateur |

## 4. Flux de travail (graphique)

```mermaid
flowchart TB
    H[Humain\nCrée le besoin, arbitre, relit, valide]

    T[Teable\nTicket de demande]
    P[Paperclip\nTâche agent]
    C[Cadreur\nAnalyse le besoin et fait le plan]

    subgraph REALISATION[Agents de réalisation]
        D[Dev Front / Dev Back\nCode et PR]
        G[Graphiste / DA\nMaquette]
        E[Explorateur\nContexte dépôt]
    end

    subgraph CONTROLE[Agents de contrôle]
        Q[Gardien / Contrôleur visuel\nVérifie qualité et conformité]
    end

    subgraph SERVICES[Services utilisés pendant le travail]
        F[Forgejo\nDépôt Git]
        M[Penpot\nMaquette]
        K[Kimai\nTemps]
        B[Dolibarr\nDevis / facture]
        O[GlitchTip / Matomo / Préprod\nQualité et validation]
    end

    H -->|1. Crée et assigne| T
    T -->|2. Aiguillage| P
    P -->|3. Prise en charge| C
    C --> D
    C --> G
    C --> E
    D --> F
    G --> M
    D --> Q
    G --> Q
    Q -->|4. Corrections si besoin| D
    Q -->|5. Prêt pour validation| H
    H -->|6. Valide| K
    K --> B
    B -->|7. Devis / facture| H
    O -. signaux qualité .-> Q
```

Résumé du flux :

1. L'humain crée et assigne une demande.
2. Le ticket devient une tâche agent avec son contexte.
3. Le Cadreur analyse et répartit le travail.
4. Les agents réalisent (code, maquette, analyse).
5. Les agents de contrôle vérifient le résultat.
6. L'humain valide.
7. Le temps et la facturation sont tracés.

## 5. Boilerplates et outils

### Boilerplates

Les boilerplates sont les bases de code utilisées pour démarrer les projets. Ils partagent les mêmes conventions pour éviter les divergences.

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

### Outils de l'agence

Les agents n'utilisent pas les services "à la main" : ils passent par des commandes stables, versionnées dans le dépôt `agence`.

| Commande | Rôle |
|---|---|
| `ticket` | Lire et mettre à jour les tickets |
| `temps` | Démarrer/arrêter le suivi du temps |
| `aiguillage` | Transformer un ticket en tâche agent et synchroniser les états |
| `maquette` | Gérer les maquettes liées à un ticket |
| `referentiel` | Citer une règle officielle (RGAA, WCAG, ASVS, RGESN, PSR, etc.) |
| `carte-depot` | Résumer la structure d'un dépôt avant intervention |
| `audit-auto` | Lancer les contrôles automatiques d'un dépôt |
| `capture-ecarts` | Comparer un rendu écran à la maquette |
| `devis` / `facture` | Produire les brouillons commerciaux à partir du réel |
| `client` / `preprod` | Préparer un client et ses environnements de préproduction |

### Principes

- **Humain dans la boucle** : les agents produisent, l'humain valide.
- **Traçabilité** : ticket, tâche, code, temps et facturation restent liés.
- **Données fictives** : l'agence de démonstration n'embarque pas de données réelles.
- **Secrets hors dépôt** : les secrets restent en local, jamais versionnés.
- **Auto-hébergement** : l'environnement est reproductible et maîtrisé.
