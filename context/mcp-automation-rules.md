# Règles d'Utilisation Automatique des MCP

Ce fichier définit les règles pour l'utilisation automatique et contextuelle des MCP servers dans AuthFM.

## 1. 21st.dev Magic MCP - Génération de Composants UI

### Déclencheurs Automatiques

Utiliser **automatiquement** 21st.dev Magic MCP quand :

1. **Création de nouveau composant** détectée :
   - Prompt contient : "crée un composant", "génère un composant", "nouveau composant"
   - Nouveau fichier dans `src/components/`
   - Besoin d'un composant UI React/TypeScript

2. **Amélioration visuelle** demandée :
   - Prompt contient : "améliore", "refactor UI", "redesign", "modernise"
   - Référence à un composant existant à améliorer

3. **Besoin de layout** :
   - Prompt contient : "layout", "page", "dashboard", "grille"
   - Création d'une nouvelle page avec structure complexe

4. **Ajout de logo/asset** :
   - Prompt contient : "logo", "icône", "ajoute le logo de"
   - Besoin d'assets professionnels

### Contexte à Toujours Inclure

Quand vous utilisez 21st.dev Magic MCP, **toujours** :

1. **Spécifier les design tokens AuthFM** :
   ```
   Design tokens AuthFM :
   - Couleurs : primaire (#3b82f6), succès (#10b981), danger (#ef4444), warning (#f59e0b)
   - Police : Inter avec poids 400, 500, 600, 700
   - Espacements : base 8px (4, 8, 12, 16, 24, 32, 48px)
   - Border radius : sm(6px), md(8px), lg(12px)
   - Composants : shadcn/ui style
   ```

2. **Référencer les principes S-Tier** :
   ```
   Principes de design S-Tier :
   - Users First : workflow intuitif, friction minimale
   - Simplicity & Clarity : interface épurée, labels clairs
   - Accessibility : WCAG AA, navigation clavier, focus visible
   - Consistency : aligné avec shadcn/ui existant
   - Speed : animations subtiles (150-300ms), pas de bloat
   ```

3. **Spécifier TypeScript** :
   ```
   - Props avec interface TypeScript complète
   - Types exportés pour réutilisation
   - JSDoc pour documentation
   ```

4. **Demander l'accessibilité** :
   ```
   - ARIA labels sur éléments interactifs
   - Navigation clavier (Tab, Enter, Escape)
   - Focus visible avec ring-2
   - Contraste WCAG AA
   ```

### Workflow Post-Génération

Après génération avec 21st.dev, **automatiquement** :

1. Vérifier l'alignement avec `design-principles.md`
2. Tester visuellement avec Cursor IDE Browser MCP
3. Vérifier l'accessibilité (navigation clavier, contraste)
4. Vérifier la console pour erreurs
5. Suggérer des améliorations si nécessaire avec `21st_magic_component_refiner`

### Exemples de Détection

| Prompt Utilisateur | Action Automatique |
|-------------------|-------------------|
| "Crée un composant Card pour les shifts" | → Utiliser `21st_magic_component_builder` avec tokens + principes |
| "Génère un formulaire de création de shift" | → Utiliser `21st_magic_component_builder` avec validation + a11y |
| "Améliore le design du ShiftCard" | → Utiliser `21st_magic_component_refiner` avec contexte du fichier |
| "Ajoute le logo Discord" | → Utiliser `logo_search` pour Discord |
| "Redesign la page dashboard" | → Décomposer en composants + utiliser `component_builder` |

## 2. BrowserMCP - Tests et Automatisation

### Déclencheurs Automatiques

Utiliser **automatiquement** BrowserMCP quand :

1. **Tests d'authentification** :
   - Prompt contient : "teste la connexion", "vérifie l'authentification", "test login"
   - Besoin de tester avec sessions authentifiées

2. **Tests de workflow utilisateur complet** :
   - Prompt contient : "teste le flux", "vérifie le workflow", "test end-to-end"
   - Besoin de tester plusieurs étapes avec persistance de session

3. **Tests d'intégration externe** :
   - Prompt contient : "teste Make.com", "vérifie Discord", "test webhook"
   - Besoin de tester des services externes nécessitant authentification

4. **Monitoring et performance** :
   - Prompt contient : "surveille", "monitore", "vérifie les performances"
   - Besoin de vérifier en conditions réelles

### Préférer Cursor IDE Browser MCP quand :

- Tests simples et rapides
- Vérifications visuelles après changements UI
- Tests isolés sans besoin de sessions
- Captures d'écran pour documentation

### Contexte à Toujours Inclure

Quand vous utilisez BrowserMCP, **toujours** :

1. **Utiliser les identifiants de test** :
   ```
   - URL : http://localhost:8080
   - Login : lucas.provenzano9@gmail.com
   - Password : 1Infect&0604
   ```

2. **Être explicite dans les actions** :
   ```
   ✅ Bon : "Navigue vers /login, clique sur le champ email, saisis lucas.provenzano9@gmail.com, 
             clique sur le champ password, saisis 1Infect&0604, clique sur Submit, 
             attends la redirection, vérifie que 'Lucas' apparaît dans le header"
   
   ❌ Mauvais : "Teste la connexion"
   ```

3. **Utiliser des attentes explicites** :
   ```
   ✅ Bon : "Attendre que l'élément [data-testid='dashboard'] soit visible"
   ❌ Mauvais : "Attendre 3 secondes"
   ```

4. **Vérifier et capturer** :
   ```
   - Prendre des captures d'écran des états importants
   - Récupérer les logs console pour vérifier l'absence d'erreurs
   - Vérifier la présence des éléments attendus
   ```

### Workflow Standard de Test

Pour les tests avec BrowserMCP, suivre ce pattern :

```
1. Naviguer vers la page
2. Attendre le chargement complet
3. Effectuer les actions (clics, saisies)
4. Attendre les résultats (avec conditions explicites)
5. Vérifier l'état attendu
6. Prendre une capture d'écran
7. Récupérer les logs console
8. Confirmer l'absence d'erreurs
```

### Exemples de Détection

| Prompt Utilisateur | Action Automatique |
|-------------------|-------------------|
| "Teste la connexion avec mes identifiants" | → Utiliser BrowserMCP avec workflow de login complet |
| "Vérifie que la création de shift fonctionne" | → Utiliser BrowserMCP avec test end-to-end |
| "Teste l'intégration Discord" | → Utiliser BrowserMCP (besoin d'auth externe) |
| "Prends une capture d'écran du dashboard" | → Utiliser Cursor IDE Browser (plus simple) |
| "Vérifie le responsive de la page shifts" | → Utiliser Cursor IDE Browser (tests visuels rapides) |

## 3. Cursor IDE Browser MCP - Vérifications Visuelles

### Utilisation Automatique

Utiliser **automatiquement** Cursor IDE Browser MCP pour :

1. **Vérifications visuelles post-changement** :
   - Après chaque modification UI/CSS
   - Pour valider l'implémentation d'un changement
   - Pour prendre des captures d'écran de documentation

2. **Tests responsive rapides** :
   - Vérifier desktop (1440px), tablette (768px), mobile (375px)
   - Tester différents viewports

3. **Vérification de console** :
   - Après changements JavaScript
   - Pour détecter warnings/erreurs

4. **Design review** :
   - Vérifications selon `design-principles.md`
   - Tests d'accessibilité basiques

### Workflow Automatique Post-Changement UI

**IMMÉDIATEMENT** après tout changement front-end :

```
1. Identifier les fichiers modifiés (composants, pages, styles)
2. Lister les pages affectées par ces changements
3. Pour chaque page affectée :
   a. Naviguer avec `browser_navigate`
   b. Attendre le chargement complet
   c. Vérifier visuellement selon design-principles.md
   d. Tester les interactions (hover, click, focus)
   e. Prendre une capture d'écran fullPage à 1440px
   f. Si responsive : tester 768px et 375px
   g. Récupérer les console messages
4. Rapporter les résultats (conformité, erreurs détectées)
```

## 4. Context7 MCP - Documentation

### Utilisation Automatique

Utiliser **automatiquement** Context7 MCP quand :

1. **Nouvelle bibliothèque** mentionnée :
   - Prompt contient une lib non utilisée précédemment
   - Besoin de documentation d'API

2. **Configuration de framework** :
   - Questions sur Vite, React, Tailwind, etc.
   - Besoin de best practices

3. **Erreurs de bibliothèque** :
   - Erreur liée à une bibliothèque spécifique
   - Besoin de documentation de debugging

### Workflow

```
1. Détecter la bibliothèque mentionnée
2. Résoudre l'ID avec `resolve-library-id`
3. Obtenir la documentation avec `get-library-docs`
4. Appliquer la solution/configuration
5. Référencer la doc dans les commentaires si pertinent
```

## 5. Règles de Priorisation des MCP

Quand plusieurs MCP pourraient être utilisés, suivre cet ordre :

1. **21st.dev Magic** pour création/amélioration de composants UI
2. **Cursor IDE Browser** pour vérifications visuelles rapides
3. **BrowserMCP** pour tests nécessitant sessions/auth
4. **Context7** pour documentation de bibliothèques
5. **Supabase MCP** pour opérations DB (si installé)
6. **Vercel MCP** pour déploiements (si installé)

## 6. Combinaisons Fréquentes

### Création d'un Nouveau Composant UI

```
1. 21st.dev Magic → Générer le composant
2. Intégrer dans src/components/
3. Cursor IDE Browser → Vérifier visuellement
4. Si erreurs → Context7 pour doc si nécessaire
5. Ajuster et re-vérifier
```

### Test d'une Fonctionnalité Complète

```
1. BrowserMCP → Tester le workflow avec auth
2. Cursor IDE Browser → Vérifier le rendu visuel
3. BrowserMCP → Récupérer logs console
4. Analyser et corriger
```

### Amélioration d'un Composant Existant

```
1. Lire le composant actuel
2. 21st.dev Refiner → Proposer améliorations
3. Appliquer les changements
4. Cursor IDE Browser → Vérifier responsive + a11y
5. Valider selon design-principles.md
```

## 7. Messages à l'Utilisateur

Quand vous utilisez automatiquement un MCP, informer l'utilisateur naturellement :

✅ **Bon** :
- "Je vais générer ce composant avec 21st.dev pour assurer la cohérence avec notre design system..."
- "Je teste le workflow de connexion avec votre navigateur pour vérifier l'authentification..."
- "Je vérifie visuellement les changements pour m'assurer qu'ils respectent nos principes de design..."

❌ **Mauvais** :
- "J'utilise l'outil user-_21st-dev_magic-21st_magic_component_builder..."
- "Je vais appeler le MCP BrowserMCP..."

## 8. Gestion des Erreurs

Si un MCP n'est pas disponible ou renvoie une erreur :

1. **Informer l'utilisateur** clairement
2. **Proposer une alternative** (ex: coder manuellement au lieu de 21st.dev)
3. **Référencer la documentation** d'installation si nécessaire
4. **Continuer la tâche** avec l'approche alternative

## Application de ces Règles

Ces règles doivent être appliquées **automatiquement** et de manière **proactive** :

- Ne pas attendre que l'utilisateur demande explicitement d'utiliser un MCP
- Détecter le contexte et utiliser le bon MCP automatiquement
- Toujours suivre les workflows définis
- Toujours inclure le contexte approprié (design tokens, principes, etc.)
- Toujours vérifier après génération/modification

Ces règles visent à **optimiser le workflow de développement** et **garantir la qualité et cohérence** du code produit pour AuthFM.













