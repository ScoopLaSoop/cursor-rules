# Guide d'Installation des MCP pour Cursor

Ce guide explique comment installer et configurer les Model Context Protocol (MCP) servers utilisés dans ce projet pour améliorer les capacités de Cursor.

## MCP Servers Utilisés

Ce projet utilise les MCP suivants :

1. **Cursor IDE Browser MCP** - Pour l'automatisation du navigateur et les tests visuels
2. **21st.dev Magic MCP** - Pour la génération de composants UI modernes
3. **BrowserMCP** (optionnel) - Pour automatiser votre navigateur existant avec votre profil
4. **Context7 MCP** - Pour accéder à la documentation à jour des bibliothèques
5. **Supabase MCP** (optionnel) - Pour interagir directement avec Supabase
6. **Vercel MCP** (optionnel) - Pour gérer les déploiements Vercel

## 1. Cursor IDE Browser MCP

Le **Cursor IDE Browser MCP** est intégré par défaut dans Cursor. Il permet :
- Navigation automatique dans le navigateur
- Capture de captures d'écran
- Interaction avec les éléments de page (clics, saisie, etc.)
- Test de différentes tailles de viewport
- Vérification des messages de console
- Analyse du DOM

**Aucune installation requise** - Ce MCP est déjà disponible dans Cursor.

### Outils disponibles :
- `mcp_cursor-ide-browser_browser_navigate` - Naviguer vers une URL
- `mcp_cursor-ide-browser_browser_take_screenshot` - Prendre une capture d'écran
- `mcp_cursor-ide-browser_browser_snapshot` - Obtenir un snapshot du DOM
- `mcp_cursor-ide-browser_browser_click` - Cliquer sur un élément
- `mcp_cursor-ide-browser_browser_type` - Saisir du texte
- `mcp_cursor-ide-browser_browser_resize` - Redimensionner la fenêtre
- `mcp_cursor-ide-browser_browser_console_messages` - Lire les messages de console
- Et bien d'autres...

## 2. 21st.dev Magic MCP

**21st.dev Magic MCP** est un serveur MCP qui génère des composants UI modernes à partir de descriptions en langage naturel.

### Installation

#### Option 1 : Installation Automatique (Recommandé)

1. **Obtenir une clé API 21st.dev** :
   - Visitez [21st.dev Magic Console](https://eliteai.tools/mcp/21st-dev-magic-mcp)
   - Créez un compte et générez une clé API

2. **Installer via CLI** :
   ```bash
   npx @21st-dev/cli@latest install cursor --api-key <VOTRE_CLE_API>
   ```

Cette commande configure automatiquement 21st.dev Magic MCP dans Cursor.

#### Option 2 : Configuration Manuelle

1. **Obtenir une clé API** (voir ci-dessus)

2. **Configurer dans Cursor** :
   - Ouvrez Cursor Settings → `Cursor Settings` → `MCP` → `Add new global MCP server`
   - Ajoutez la configuration suivante :

   ```json
   {
     "mcpServers": {
       "21st-dev-magic": {
         "command": "npx",
         "args": ["-y", "@21st-dev/mcp@latest"],
         "env": {
           "API_KEY": "VOTRE_CLE_API_21ST_DEV"
         }
       }
     }
   }
   ```

3. **Recharger le serveur** :
   - Cliquez sur le bouton de rafraîchissement pour activer la configuration

### Fonctionnalités

- **Génération de composants UI** : Créer des composants React/TypeScript à partir de descriptions
- **Amélioration de composants** : Raffiner et améliorer des composants existants
- **Recherche d'inspiration** : Explorer des patterns de composants
- **Intégration de logos** : Accès à des milliers de logos professionnels via SVGL

### Outils disponibles

- `user-_21st-dev_magic-21st_magic_component_builder` - Générer un nouveau composant
- `user-_21st-dev_magic-21st_magic_component_inspiration` - Chercher l'inspiration
- `user-_21st-dev_magic-21st_magic_component_refiner` - Améliorer un composant
- `user-_21st-dev_magic-logo_search` - Rechercher des logos

### Guide d'utilisation

Consultez `/.cursor/context/21st-dev-usage.md` pour :
- Cas d'usage recommandés pour AuthFM
- Meilleures pratiques de génération
- Exemples de prompts optimisés
- Workflow d'intégration
- Alignement avec les principes de design

### Documentation

Pour plus de détails, consultez :
- [Documentation 21st.dev](https://21st.dev/docs)
- [Guide d'utilisation AuthFM](/.cursor/context/21st-dev-usage.md)

## 3. BrowserMCP (Optionnel)

**BrowserMCP** est un MCP server qui permet d'automatiser votre navigateur Chrome/Edge existant en utilisant votre profil utilisateur. Cela permet :
- ⚡ **Performance** : Automatisation locale, sans latence réseau
- 🔒 **Confidentialité** : Toute l'activité reste sur votre machine
- 👤 **Sessions connectées** : Utilise votre profil navigateur, vous restez connecté à tous vos services
- 🥷 **Stealth** : Évite la détection de bots en utilisant votre empreinte navigateur réelle

### Installation

BrowserMCP nécessite deux composants : l'extension Chrome et le serveur MCP.

#### Étape 1 : Installer l'extension Chrome

1. **Installer l'extension BrowserMCP** :
   - Ouvrez le [Chrome Web Store](https://chrome.google.com/webstore) et recherchez "BrowserMCP"
   - Cliquez sur "Ajouter à Chrome" pour installer l'extension
   - Une fois installée, épinglez l'extension BrowserMCP à votre barre d'outils pour un accès facile

#### Étape 2 : Configurer le serveur MCP dans Cursor

1. **Vérifier Node.js** :
   - Assurez-vous d'avoir Node.js (version 18 ou supérieure) installé sur votre système

2. **Configurer dans Cursor** :
   - Ouvrez Cursor Settings → `Cursor Settings` → `MCP` → `Add new global MCP server`
   - Ajoutez la configuration suivante :

   ```json
   {
     "mcpServers": {
       "browsermcp": {
         "command": "npx",
         "args": ["@browsermcp/mcp@latest"]
       }
     }
   }
   ```

3. **Recharger le serveur** :
   - Cliquez sur le bouton de rafraîchissement à côté du serveur "browsermcp" pour recharger la configuration

#### Étape 3 : Connecter l'extension au serveur

1. **Configurer l'extension** :
   - Cliquez sur l'icône de l'extension BrowserMCP dans votre barre d'outils Chrome
   - Dans les paramètres de l'extension, configurez l'URL du serveur (généralement `http://localhost:3020` si le serveur tourne localement)
   - Cliquez sur "Connect" pour lier l'extension au serveur MCP

### Différences avec Cursor IDE Browser MCP

- **Cursor IDE Browser MCP** : Crée des instances de navigateur isolées, idéal pour les tests
- **BrowserMCP** : Utilise votre navigateur existant avec votre profil, idéal pour l'automatisation avec vos sessions connectées

### Outils disponibles

- `user-browsermcp-browser_navigate` - Naviguer vers une URL
- `user-browsermcp-browser_snapshot` - Obtenir un snapshot du DOM
- `user-browsermcp-browser_click` - Cliquer sur un élément
- `user-browsermcp-browser_type` - Saisir du texte
- `user-browsermcp-browser_wait` - Attendre
- `user-browsermcp-browser_screenshot` - Prendre une capture d'écran
- `user-browsermcp-browser_get_console_logs` - Récupérer les logs console

### Guide d'utilisation

Consultez `/.cursor/context/browsermcp-usage.md` pour :
- Cas d'usage recommandés pour AuthFM
- Meilleures pratiques d'automatisation
- Exemples de tests automatiques
- Différences avec Cursor IDE Browser MCP
- Intégration dans le workflow

### Documentation

Pour plus de détails, consultez :
- [Documentation officielle BrowserMCP](https://docs.browsermcp.io/)
- [Guide d'utilisation AuthFM](/.cursor/context/browsermcp-usage.md)

## 4. Context7 MCP

**Context7 MCP** fournit un accès à la documentation à jour des bibliothèques et frameworks directement dans Cursor.

### Installation

#### Option 1 : Via Smithery (Recommandé)

1. **Obtenir une clé Smithery** :
   - Créez un compte sur [smithery.ai](https://smithery.ai/)
   - Récupérez votre clé API depuis votre compte

2. **Installer via Smithery CLI** :
   ```bash
   npx -y @smithery/cli@latest install @upstash/context7-mcp --client cursor --key <VOTRE_CLE_SMITHERY>
   ```

#### Option 2 : Configuration Manuelle

1. **Obtenir une clé API Context7** (optionnel mais recommandé) :
   - Créez un compte sur [context7.com/dashboard](https://context7.com/dashboard)
   - Obtenez votre clé API pour des limites de taux plus élevées

2. **Configurer dans Cursor** :
   - Ouvrez Cursor Settings → `Cursor Settings` → `MCP` → `Add new global MCP server`
   - Ajoutez la configuration suivante :

   ```json
   {
     "mcpServers": {
       "context7": {
         "command": "npx",
         "args": ["-y", "@upstash/context7-mcp"],
         "env": {
           "CONTEXT7_API_KEY": "VOTRE_CLE_API_CONTEXT7"
         }
       }
     }
   }
   ```

   Remplacez `VOTRE_CLE_API_CONTEXT7` par votre clé API (ou laissez vide pour l'utilisation gratuite).

### Utilisation

Context7 est automatiquement utilisé pour :
- Résoudre les IDs de bibliothèques : `mcp_context7_resolve-library-id`
- Obtenir la documentation : `mcp_context7_get-library-docs`

### Configuration Auto-Invocation (Optionnel)

Pour utiliser automatiquement Context7 lors de la génération de code :

1. Dans Cursor : `Settings` → `Cursor Settings` → `Rules`
2. Ajoutez cette règle :

```
Toujours utiliser context7 quand j'ai besoin de génération de code, de configuration, ou de documentation de bibliothèques/API. Cela signifie que vous devez automatiquement utiliser les outils Context7 MCP pour résoudre les IDs de bibliothèques et obtenir la documentation sans que j'aie à le demander explicitement.
```

## 5. Supabase MCP (Optionnel)

Le **Supabase MCP** permet d'interagir directement avec votre projet Supabase depuis Cursor.

### Installation

1. **Installer via npm** :
   ```bash
   npm install -g @supabase/mcp-server-supabase
   ```

2. **Obtenir vos identifiants Supabase** :
   - Allez sur [supabase.com/dashboard](https://supabase.com/dashboard)
   - Sélectionnez votre projet
   - Récupérez :
     - L'URL du projet (ex: `https://xxxxx.supabase.co`)
     - Votre clé API (Service Role Key ou Anon Key)

3. **Configurer dans Cursor** :
   - Ouvrez Cursor Settings → `MCP` → `Add new global MCP server`
   - Ajoutez :

   ```json
   {
     "mcpServers": {
       "supabase": {
         "command": "npx",
         "args": ["-y", "@supabase/mcp-server-supabase"],
         "env": {
           "SUPABASE_URL": "https://xxxxx.supabase.co",
           "SUPABASE_KEY": "votre_cle_api"
         }
       }
     }
   }
   ```

### Fonctionnalités

- Lister les projets Supabase
- Exécuter des requêtes SQL
- Appliquer des migrations
- Gérer les tables et schémas
- Générer des types TypeScript

## 6. Vercel MCP (Optionnel)

Le **Vercel MCP** permet de gérer vos déploiements Vercel directement depuis Cursor.

### Installation

1. **Obtenir un token Vercel** :
   - Allez sur [vercel.com/account/tokens](https://vercel.com/account/tokens)
   - Créez un nouveau token

2. **Configurer dans Cursor** :
   - Ouvrez Cursor Settings → `MCP` → `Add new global MCP server`
   - Ajoutez :

   ```json
   {
     "mcpServers": {
       "vercel": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-vercel"],
         "env": {
           "VERCEL_TOKEN": "votre_token_vercel"
         }
       }
     }
   }
   ```

### Fonctionnalités

- Lister les projets et déploiements
- Déployer des projets
- Voir les logs de build
- Gérer les domaines

## Vérification de l'Installation

Pour vérifier que les MCP sont correctement installés :

1. Dans Cursor, ouvrez la palette de commandes (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Tapez "MCP" pour voir les outils disponibles
3. Les outils MCP devraient apparaître dans la liste des outils disponibles

## Dépannage

### Les outils MCP n'apparaissent pas

1. Vérifiez que les MCP sont correctement configurés dans les paramètres Cursor
2. Redémarrez Cursor
3. Vérifiez les logs dans `Cursor Settings` → `MCP` → `View Logs`

### Erreurs de connexion

1. Vérifiez que les variables d'environnement sont correctement définies
2. Vérifiez que les clés API sont valides
3. Consultez les logs MCP pour plus de détails

## Guides d'Utilisation Spécifiques à AuthFM

Pour optimiser l'utilisation des MCP dans le contexte AuthFM :

- **21st.dev Magic MCP** : `/.cursor/context/21st-dev-usage.md`
  - Génération de composants UI alignés avec les principes S-Tier
  - Exemples de prompts optimisés
  - Workflow d'intégration avec le design system

- **BrowserMCP** : `/.cursor/context/browsermcp-usage.md`
  - Tests d'authentification et de workflow
  - Automatisation avec sessions persistantes
  - Meilleures pratiques de testing

## Ressources

- [Documentation MCP officielle](https://modelcontextprotocol.io/)
- [21st.dev Documentation](https://21st.dev/docs)
- [21st.dev MCP Installation](https://eliteai.tools/mcp/21st-dev-magic-mcp)
- [BrowserMCP Documentation](https://docs.browsermcp.io/)
- [BrowserMCP GitHub](https://github.com/BrowserMCP/mcp)
- [Context7 Documentation](https://context7.com/docs)
- [Supabase MCP](https://github.com/supabase/mcp-server-supabase)
- [Vercel MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/vercel)












