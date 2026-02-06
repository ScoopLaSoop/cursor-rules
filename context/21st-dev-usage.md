# Guide d'Utilisation de 21st.dev Magic MCP

## Vue d'ensemble

21st.dev Magic MCP est un serveur MCP qui permet de générer des composants UI modernes à partir de descriptions en langage naturel. Il s'intègre parfaitement avec les principes de design S-Tier déjà établis dans AuthFM.

## Avantages

- 🎨 **Génération UI intelligente** : Composants modernes basés sur des descriptions
- 🔧 **TypeScript natif** : Support complet avec types sûrs
- 🎯 **Alignement design system** : S'adapte à vos tokens de design
- 📦 **Bibliothèque riche** : Accès à des milliers de composants UI
- 🎭 **Assets professionnels** : Logos et icônes via SVGL

## Cas d'Usage Recommandés pour AuthFM

### 1. Création de Nouveaux Composants UI

Utilisez 21st.dev pour créer rapidement des composants qui respectent les principes de design :

```
Crée un composant Card pour afficher un shift avec :
- Header avec le nom du chatter et son statut (badge coloré)
- Body avec les horaires de début/fin
- Footer avec les actions Modifier/Supprimer
- Design cohérent avec notre système (shadcn/ui style)
- Responsive mobile
- Accessibilité WCAG AA
```

### 2. Génération de Layouts Complexes

```
Génère un layout Dashboard avec :
- Sidebar gauche avec navigation principale
- Header top avec recherche et profil utilisateur
- Zone de contenu principale avec grille responsive
- Cards de statistiques (KPIs)
- Style moderne, épuré, inspiré de Linear
```

### 3. Composants de Formulaire Avancés

```
Crée un formulaire multi-étapes pour la création de shift :
Étape 1: Informations de base (nom, date)
Étape 2: Assignation du chatter (select avec recherche)
Étape 3: Configuration (type, objectifs)
- Validation inline
- Progress indicator
- Boutons Précédent/Suivant
- Style cohérent avec notre design system
```

### 4. Composants de Modération de Média

```
Génère une grille de modération de médias avec :
- Thumbnails des images/vidéos
- Overlay avec actions rapides (Approuver/Rejeter)
- Badges de statut
- Vue détaillée en modal
- Actions en masse (sélection multiple)
- Responsive pour desktop et tablette
```

### 5. Tableaux de Données Avancés

```
Crée un tableau de contacts avec :
- Colonnes triables (nom, email, statut, dernière activité)
- Filtres par colonne
- Recherche globale
- Pagination
- Actions par ligne (edit, delete, view)
- Sélection multiple pour actions en masse
- Export CSV
- Style moderne, police Inter, espacement généreux
```

## Meilleures Pratiques

### 1. Décomposer les UIs Complexes

❌ **Mauvais** : "Crée toute la page de dashboard"
✅ **Bon** : 
1. "Crée le composant StatsCard pour les KPIs"
2. "Crée le composant ShiftsList pour afficher les shifts"
3. "Crée le layout DashboardGrid qui combine les composants"

### 2. Spécifier les Design Tokens

Toujours référencer nos tokens de design existants :

```
Utilise nos design tokens :
- Couleurs : primaire (#3b82f6), succès (#10b981), danger (#ef4444)
- Police : Inter avec poids 400, 500, 600
- Espacements : base 8px (xs:8px, sm:12px, md:16px, lg:24px, xl:32px)
- Border radius : sm:6px, md:8px, lg:12px
- Ombres : sm, md (selon shadcn/ui)
```

### 3. Intégrer les Principes de Design S-Tier

Toujours rappeler les principes dans vos prompts :

```
Respecte nos principes S-Tier :
- Users First : Workflow intuitif, minimal friction
- Simplicity : Interface épurée, pas de clutter
- Accessibility : WCAG AA, navigation clavier, focus visible
- Consistency : Aligné avec nos composants shadcn/ui existants
- Speed : Optimisé, pas d'animations lourdes
```

### 4. Structure de Projet Cohérente

Organisez les composants générés selon notre structure :

```
src/
├── components/
│   ├── ui/              # Composants de base (buttons, inputs)
│   ├── shifts/          # Composants spécifiques aux shifts
│   ├── media/           # Composants de modération média
│   └── common/          # Composants partagés (layouts, cards)
├── types/               # Types TypeScript
└── lib/                 # Utilitaires
```

### 5. TypeScript et Types

Toujours demander la génération avec types complets :

```
Génère le composant ShiftCard avec :
- Interface TypeScript complète pour les props
- Types pour les actions (callbacks)
- JSDoc pour la documentation
- Types d'export pour réutilisation
```

### 6. Assets et Logos

Utilisez SVGL pour les logos professionnels :

```
Ajoute les logos des intégrations :
- Discord logo (via SVGL)
- Notion logo (via SVGL)
- Make.com logo (via SVGL)
Avec taille consistante (24x24px) et couleurs adaptatives
```

## Outils 21st.dev Disponibles

- `user-_21st-dev_magic-21st_magic_component_builder` - Générer un nouveau composant UI
- `user-_21st-dev_magic-21st_magic_component_inspiration` - Chercher l'inspiration de composants
- `user-_21st-dev_magic-21st_magic_component_refiner` - Améliorer un composant existant
- `user-_21st-dev_magic-logo_search` - Rechercher et intégrer des logos

## Workflow d'Intégration

### 1. Création d'un Nouveau Composant

```
Étapes :
1. Définir les exigences (props, comportement, style)
2. Utiliser 21st_magic_component_builder avec prompt détaillé
3. Recevoir le code généré
4. Intégrer dans src/components/[module]/
5. Importer et utiliser dans la page
6. Tester visuellement avec Cursor IDE Browser
7. Ajuster si nécessaire avec 21st_magic_component_refiner
```

### 2. Amélioration d'un Composant Existant

```
Étapes :
1. Identifier le composant à améliorer
2. Lire le code actuel
3. Utiliser 21st_magic_component_refiner avec contexte
4. Spécifier les améliorations (responsivité, accessibilité, style)
5. Appliquer les modifications
6. Vérifier visuellement
7. Valider l'accessibilité
```

### 3. Recherche d'Inspiration

```
Étapes :
1. Utiliser 21st_magic_component_inspiration pour explorer
2. Analyser les patterns et approches
3. Adapter au contexte AuthFM
4. Générer avec component_builder
5. Intégrer et tester
```

## Exemples de Prompts Optimisés

### Composant de Card de Shift
```
Crée un composant ShiftCard React avec TypeScript pour AuthFM :

Props :
- shift: { id: string, chatter: string, startTime: Date, endTime: Date, status: 'scheduled' | 'active' | 'completed', revenue?: number }
- onEdit: (id: string) => void
- onDelete: (id: string) => void

Design :
- Card shadcn/ui avec border subtle
- Header : nom chatter + badge de statut (vert=active, bleu=scheduled, gris=completed)
- Body : horaires formatés (HH:MM) + durée calculée + revenu si disponible
- Footer : actions Edit/Delete avec icons lucide-react
- Hover state avec shadow-md
- Responsive : stack vertical sur mobile

Accessibilité :
- ARIA labels sur les boutons
- Focus visible avec ring-2
- Navigation clavier

Style :
- Police Inter
- Espacements : p-4 (card), gap-3 (sections)
- Colors : utiliser les semantic tokens de shadcn
- Border radius : rounded-lg
```

### Layout de Dashboard
```
Crée un layout DashboardLayout React avec TypeScript :

Structure :
- Sidebar gauche (240px fixe desktop, drawer mobile)
- Header top (60px) avec breadcrumb + actions utilisateur
- Main content area avec padding responsive
- Footer optionnel

Props :
- children: ReactNode (contenu principal)
- sidebarItems: { label: string, icon: LucideIcon, href: string, active?: boolean }[]
- user: { name: string, email: string, avatar?: string }

Features :
- Sidebar collapsible sur desktop (toggle)
- Mobile: hamburger menu ouvre drawer
- Active link indicator dans sidebar
- User dropdown dans header (profil, settings, logout)
- Responsive breakpoints : mobile (<768px), tablet (768-1024px), desktop (>1024px)

Design moderne :
- Sidebar : bg-neutral-50 dark:bg-neutral-900
- Header : border-b avec shadow-sm
- Icons : lucide-react, size 20px
- Transitions smooth sur collapse/expand
- Sticky header et sidebar
```

### Formulaire Multi-étapes
```
Crée un composant MultiStepForm React avec TypeScript pour création de shift :

Étapes :
1. Informations de base (nom, date)
2. Assignation chatter (select avec recherche)
3. Configuration (type, objectifs, notes)

Features :
- Progress indicator en haut (1/3, 2/3, 3/3)
- Validation Zod par étape
- Erreurs inline
- Boutons Précédent/Suivant/Soumettre
- Sauvegarde locale temporaire (localStorage)
- Animations de transition entre étapes

Props :
- onSubmit: (data: ShiftFormData) => Promise<void>
- initialData?: Partial<ShiftFormData>
- chatters: { id: string, name: string, avatar?: string }[]

Design :
- shadcn/ui Form components
- Input, Select, Textarea, DatePicker
- Card container avec max-width 600px centré
- Labels clairs, helper text sous les champs
- Boutons : primary (suivant/soumettre), secondary (précédent), ghost (annuler)

Accessibilité :
- Labels explicites
- Error announcements (aria-live)
- Focus management entre étapes
- Keyboard navigation (Tab, Enter pour soumettre)
```

## Intégration avec les Principes de Design

### Vérification Post-Génération

Après chaque génération de composant :

1. **Vérifier l'alignement avec design-principles.md** :
   - Tokens de couleurs respectés ?
   - Typographie cohérente (Inter, tailles définies) ?
   - Espacements selon scale (multiples de 8px) ?
   - Border radius cohérent ?

2. **Tester visuellement** avec Cursor IDE Browser :
   - Naviguer vers la page contenant le composant
   - Tester tous les états (default, hover, active, disabled)
   - Vérifier la responsivité (desktop, tablet, mobile)
   - Prendre des captures d'écran

3. **Valider l'accessibilité** :
   - Navigation clavier (Tab, Enter, Escape)
   - Focus visible sur tous les éléments interactifs
   - ARIA labels présents
   - Contraste suffisant (WCAG AA)

4. **Vérifier la console** :
   - Aucune erreur JavaScript
   - Aucun warning React
   - Performance acceptable

## Quand Utiliser 21st.dev vs Coder Manuellement

| Situation | 21st.dev | Code Manuel |
|-----------|----------|-------------|
| Nouveau composant standard | ✅ Idéal | ⏱️ Plus long |
| Composant complexe/spécifique | ⚠️ Base puis ajuster | ✅ Recommandé |
| Amélioration design existant | ✅ Parfait (refiner) | ⏱️ Plus long |
| Micro-ajustements CSS | ❌ Over-kill | ✅ Plus rapide |
| Exploration de patterns | ✅ Inspiration | ❌ Moins efficace |
| Composants réutilisables | ✅ Base solide | ✅ Finalisation manuelle |

## Intégration Continue

### Automatisation dans les Règles Cursor

Les règles Cursor peuvent automatiquement suggérer l'utilisation de 21st.dev quand :

1. **Création de nouveau composant** détectée (nouveau fichier dans `src/components/`)
2. **Demande explicite de composant UI** dans le prompt
3. **Amélioration visuelle** d'un composant existant
4. **Besoin de logo/asset** professionnel

### Workflow Automatisé

```
Si prompt contient "crée un composant" ou "génère un composant" :
  → Utiliser 21st_magic_component_builder
  → Spécifier automatiquement les design tokens AuthFM
  → Référencer les principes S-Tier
  → Intégrer le composant dans la structure appropriée
  → Tester visuellement avec Cursor IDE Browser
  → Valider l'accessibilité
```

## Ressources

- [Documentation 21st.dev](https://21st.dev/docs)
- [Exemples de composants](https://21st.dev/components)
- [SVGL - Logos](https://svgl.app/)
- [Design Principles AuthFM](/.cursor/context/design-principles.md)
- [Style Guide AuthFM](/.cursor/context/design-review-claude-md-snippet.md)

## Support

Pour toute question :
- Consultez la documentation 21st.dev
- Référez-vous aux design-principles.md pour l'alignement
- Utilisez l'inspiration tool pour explorer les patterns
- Engagez-vous avec la communauté Discord 21st.dev













