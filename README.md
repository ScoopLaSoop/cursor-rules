# Cursor Rules

Collection de règles, agents et commandes pour **Cursor** — à copier dans le dossier `.cursor/` de vos projets.

## Qu'est-ce que c'est ?

Ce dépôt contient des fichiers de configuration qui indiquent à **Cursor** comment se comporter et quoi prendre en compte lorsqu'il travaille sur un projet. Cursor lit automatiquement le contenu du dossier `.cursor/` présent à la racine d'un projet et s'en sert comme contexte persistant.

## But du projet

**Fournir des règles au projet quand le dossier `.cursor/` est présent dans ce projet.**

En plaçant ces fichiers dans `.cursor/` d'un projet, vous donnez à Cursor :

- des **règles de code** (conventions, structure, bonnes pratiques)
- des **agents spécialisés** (ex. revue de design)
- des **commandes personnalisées** (ex. `/design-review`)
- des **fichiers de contexte** (principes de design, guides MCP)

L'IA s'appuie sur ces éléments pour répondre et coder de façon cohérente avec le projet.

## Utilisation

1. Copiez le contenu de ce dépôt dans le dossier `.cursor/` de votre projet :

   ```bash
   # Depuis la racine de votre projet
   mkdir -p .cursor
   cp -r /chemin/vers/cursor-rules/* .cursor/
   ```

   Ou clonez directement dans `.cursor/` :

   ```bash
   git clone https://github.com/ScoopLaSoop/cursor-rules.git .cursor
   ```

2. Adaptez les fichiers à votre projet (règles spécifiques, contexte métier, etc.).

3. Cursor chargera automatiquement les règles au prochain chargement du projet.

## Structure

```
.cursor/
├── agents/              # Agents spécialisés
│   └── design-review-agent.md
├── commands/            # Commandes slash personnalisées
│   └── design-review.md
├── context/             # Fichiers de contexte et principes
│   ├── design-principles.md
│   ├── 21st-dev-usage.md
│   ├── browsermcp-usage.md
│   └── ...
├── CURSOR.md            # Documentation principale
├── MCP_INSTALLATION.md  # Installation des MCP
├── QUICK_MCP_GUIDE.md   # Guide rapide MCP
└── rules_implementation # Règles de code du projet (à personnaliser)
```

| Élément | Rôle |
|--------|------|
| **rules_implementation** | Règles de code et conventions du projet (structure, tracking, patterns) |
| **agents/** | Agents dédiés à des tâches précises (ex. revue design) |
| **commands/** | Commandes personnalisées invoquables via `/commande` |
| **context/** | Principes, guides et contexte partagés avec l’IA |
| **MCP_*.md** | Configuration et guides pour les serveurs MCP |

## Personnalisation

Les fichiers sont pensés pour être adaptés à chaque projet :

- **rules_implementation** : conventions de code, nommage, structure
- **CURSOR.md** : documentation et workflow spécifiques au projet
- **context/** : principes de design et contexte métier

Vous pouvez conserver, modifier ou supprimer les éléments en fonction de vos besoins.

## Contenu inclus

- Règles de code (TypeScript, structure, tracking produit)
- Agent de revue de design (UI/UX, accessibilité, responsive)
- Commande `/design-review` pour une revue structurée
- Principes de design (inspirés Stripe, Airbnb, Linear)
- Configuration et guides pour les MCP (21st.dev, BrowserMCP, Supabase, Vercel, etc.)

## Licence

Libre d'utilisation et de modification selon vos projets.
