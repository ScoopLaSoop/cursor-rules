# Configuration Cursor pour AuthFM

Ce document décrit la configuration Cursor pour le projet AuthFM, incluant les agents, commandes et contextes disponibles.

## Structure du Dossier `.cursor/`

```
.cursor/
├── agents/              # Agents spécialisés
│   └── design-review-agent.md
├── commands/            # Commandes personnalisées
│   └── design-review.md
├── context/             # Fichiers de contexte et principes
│   ├── design-principles.md
│   ├── design-review-claude-md-snippet.md
│   └── design-review-slash-command.md
├── CURSOR.md           # Ce fichier
└── MCP_INSTALLATION.md # Guide d'installation des MCP
```

## Agents Disponibles

### Design Review Agent

**Fichier** : `/.cursor/agents/design-review-agent.md`

**Description** : Agent spécialisé dans la revue de design pour les changements UI/UX. Effectue des revues complètes suivant les standards des meilleures entreprises tech (Stripe, Airbnb, Linear).

**Quand l'utiliser** :
- Lorsqu'une PR modifie des composants UI, styles ou fonctionnalités utilisateur
- Pour vérifier la cohérence visuelle et la conformité d'accessibilité
- Pour tester le design responsive sur différents viewports
- Pour s'assurer que les changements UI respectent les standards de qualité

**Méthodologie** :
1. Préparation - Analyse des changements et configuration de l'environnement
2. Interaction et flux utilisateur - Test de tous les états interactifs
3. Tests de responsivité - Desktop, tablette, mobile
4. Finition visuelle - Layout, typographie, couleurs
5. Accessibilité (WCAG 2.1 AA) - Navigation clavier, focus, contraste
6. Tests de robustesse - Cas limites, validation, états d'erreur
7. Santé du code - Réutilisation de composants, design tokens
8. Contenu et console - Vérification du texte et des erreurs

## Commandes Disponibles

### Design Review

**Fichier** : `/.cursor/commands/design-review.md`

**Description** : Commande pour effectuer une revue de design complète des changements UI.

**Utilisation** :
- Invoke la commande `design-review` dans Cursor
- La commande démarre automatiquement le serveur de développement si nécessaire
- Utilise les outils MCP pour tester l'interface dans le navigateur
- Génère un rapport structuré avec les problèmes catégorisés

## Contexte et Principes

### Design Principles

**Fichier** : `/.cursor/context/design-principles.md`

**Description** : Checklist complète de design inspirée des meilleures pratiques SaaS (Stripe, Airbnb, Linear). Couvre :
- Philosophie et stratégie de design
- Système de design (tokens, composants)
- Layout et hiérarchie visuelle
- Design d'interaction et animations
- Tactiques spécifiques par module
- Architecture CSS
- Bonnes pratiques générales

### Design Review Snippet

**Fichier** : `/.cursor/context/design-review-claude-md-snippet.md`

**Description** : Guide rapide pour les vérifications visuelles après chaque changement front-end. Inclut :
- Checklist rapide de vérification visuelle
- Instructions pour utiliser les outils MCP
- Quand utiliser la revue de design complète

## MCP Servers Requis

Ce projet utilise plusieurs MCP servers pour améliorer les capacités de Cursor :

1. **Cursor IDE Browser MCP** - Déjà intégré, pour l'automatisation du navigateur et vérifications visuelles rapides
2. **21st.dev Magic MCP** - Pour la génération intelligente de composants UI modernes
3. **BrowserMCP** (optionnel) - Pour l'automatisation avec votre navigateur et sessions authentifiées
4. **Context7 MCP** - Pour la documentation à jour des bibliothèques
5. **Supabase MCP** (optionnel) - Pour interagir avec Supabase
6. **Vercel MCP** (optionnel) - Pour gérer les déploiements

Voir `/.cursor/MCP_INSTALLATION.md` pour les instructions d'installation détaillées.

### Guides d'Utilisation des MCP

- **21st.dev Magic** : `/.cursor/context/21st-dev-usage.md` - Génération de composants UI
- **BrowserMCP** : `/.cursor/context/browsermcp-usage.md` - Tests et automatisation avancés

## Workflow Recommandé

### Pour les Changements UI/UX

1. **Implémentation** : Faire les changements dans le code
   - **Option A (Recommandé)** : Utiliser 21st.dev Magic MCP pour générer les composants
     - Décrire le composant souhaité avec design tokens et principes S-Tier
     - Générer avec `21st_magic_component_builder`
     - Intégrer dans la structure appropriée
   - **Option B** : Coder manuellement le composant
2. **Vérification Rapide** : Suivre le guide dans `design-review-claude-md-snippet.md`
   - Naviguer vers les pages modifiées avec Cursor IDE Browser
   - Prendre des captures d'écran
   - Vérifier la console pour les erreurs
3. **Revue Complète** (si nécessaire) : Utiliser la commande `design-review` pour une analyse approfondie

### Pour les Tests d'Authentification et Workflows Utilisateur

1. **Tests Simples** : Utiliser Cursor IDE Browser MCP
   - Navigation rapide et vérifications visuelles
   - Tests isolés sans sessions

2. **Tests avec Sessions** : Utiliser BrowserMCP
   - Tests nécessitant des comptes authentifiés
   - Vérification de workflows complets utilisateur
   - Tests d'intégrations externes
   - Voir `/.cursor/context/browsermcp-usage.md`

### Pour les PRs avec Changements Visuels

1. Analyser les fichiers modifiés avec `git diff`
2. Utiliser la commande `design-review` pour une revue complète
3. Corriger les problèmes identifiés (priorité : Blockers → High → Medium)
4. Relancer la revue si nécessaire

### Pour la Génération de Composants UI

1. **Définir les exigences** : Props, comportement, design
2. **Générer avec 21st.dev** :
   - Utiliser `21st_magic_component_builder` avec prompt détaillé
   - Spécifier les design tokens AuthFM
   - Référencer les principes S-Tier
3. **Intégrer** : Placer dans `src/components/[module]/`
4. **Vérifier visuellement** : Tester avec Cursor IDE Browser
5. **Raffiner si nécessaire** : Utiliser `21st_magic_component_refiner`
6. **Valider l'accessibilité** : Navigation clavier, contraste, ARIA

Voir `/.cursor/context/21st-dev-usage.md` pour des exemples détaillés.

## Bonnes Pratiques

1. **Toujours vérifier visuellement** après chaque changement UI
2. **Utiliser 21st.dev Magic MCP** pour générer des composants UI modernes et cohérents
3. **Utiliser les design tokens** plutôt que des valeurs magiques
4. **Tester sur plusieurs viewports** avant de finaliser
5. **Vérifier l'accessibilité** avec la navigation clavier
6. **Consulter les principes de design** avant de créer de nouveaux composants
7. **Utiliser BrowserMCP** pour les tests nécessitant des sessions authentifiées

## Support

Pour toute question ou problème :
- Consultez `MCP_INSTALLATION.md` pour les problèmes d'installation MCP
- Vérifiez les logs MCP dans Cursor Settings si les outils ne fonctionnent pas
- Référez-vous à `design-principles.md` pour les questions de design













