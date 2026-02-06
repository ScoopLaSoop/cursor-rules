# Guide Rapide MCP AuthFM

## Installation Rapide

### 21st.dev Magic MCP
```bash
npx @21st-dev/cli@latest install cursor --api-key <VOTRE_CLE>
```
[Obtenir une clé API](https://eliteai.tools/mcp/21st-dev-magic-mcp)

### BrowserMCP
1. Installer l'extension Chrome [BrowserMCP](https://chrome.google.com/webstore)
2. Configurer dans Cursor Settings → MCP :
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

## Utilisation Automatique

### 21st.dev - Génération de Composants UI

**Quand** : "crée un composant", "génère un composant", "améliore le design"

**Exemple** :
```
Crée un composant ShiftCard avec :
- Header : nom chatter + badge statut
- Body : horaires + durée
- Footer : actions Edit/Delete
- Design : shadcn/ui style, police Inter, espacement 16px
- Accessibilité : WCAG AA, navigation clavier
```

**Design Tokens à Spécifier** :
- Couleurs : primaire (#3b82f6), succès (#10b981), danger (#ef4444)
- Police : Inter (400, 500, 600)
- Espacements : base 8px (8, 12, 16, 24, 32px)
- Border radius : sm(6px), md(8px), lg(12px)

### BrowserMCP - Tests avec Auth

**Quand** : "teste la connexion", "vérifie le workflow", "test end-to-end"

**Identifiants** :
- URL : http://localhost:8080
- Login : lucas.provenzano9@gmail.com
- Password : 1Infect&9129

**Exemple** :
```
Teste le flux de connexion :
1. Navigue vers http://localhost:8080/login
2. Clique sur le champ email
3. Saisis lucas.provenzano9@gmail.com
4. Clique sur le champ password
5. Saisis 1Infect&0604
6. Clique sur Submit
7. Attends que l'élément [data-testid="dashboard"] soit visible
8. Vérifie que "Lucas" apparaît dans le header
9. Prends une capture d'écran
10. Récupère les logs console
```

### Cursor IDE Browser - Vérifications Visuelles

**Quand** : Après tout changement UI/UX

**Workflow Automatique** :
1. Identifier les pages modifiées
2. Naviguer vers chaque page
3. Vérifier selon design-principles.md
4. Capturer screenshot (1440px)
5. Vérifier console pour erreurs

## Priorisation des MCP

1. **21st.dev** → Création/amélioration UI
2. **Cursor IDE Browser** → Vérifications visuelles rapides
3. **BrowserMCP** → Tests avec sessions/auth
4. **Context7** → Documentation bibliothèques

## Workflows Courants

### Nouveau Composant UI
```
1. 21st.dev → Générer
2. Intégrer dans src/components/
3. Cursor IDE Browser → Vérifier visuellement
4. Ajuster si nécessaire
```

### Test Fonctionnalité Complète
```
1. BrowserMCP → Tester workflow avec auth
2. Cursor IDE Browser → Vérifier rendu
3. BrowserMCP → Logs console
4. Analyser et corriger
```

### Amélioration Composant Existant
```
1. Lire le composant actuel
2. 21st.dev Refiner → Proposer améliorations
3. Appliquer
4. Cursor IDE Browser → Vérifier responsive + a11y
```

## Références Complètes

- Installation : `/.cursor/MCP_INSTALLATION.md`
- Règles automatisation : `/.cursor/context/mcp-automation-rules.md`
- Guide 21st.dev : `/.cursor/context/21st-dev-usage.md`
- Guide BrowserMCP : `/.cursor/context/browsermcp-usage.md`
- Principes design : `/.cursor/context/design-principles.md`

## Support

**MCP non disponible ?**
→ Vérifier installation dans `/.cursor/MCP_INSTALLATION.md`

**Erreur de connexion ?**
→ Cursor Settings → MCP → View Logs

**Questions de design ?**
→ Consulter `/.cursor/context/design-principles.md`













