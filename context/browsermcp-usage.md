# Guide d'Utilisation de BrowserMCP

## Vue d'ensemble

BrowserMCP est un serveur MCP qui permet d'automatiser votre navigateur Chrome/Edge existant en utilisant votre profil utilisateur. Contrairement au Cursor IDE Browser MCP intégré, BrowserMCP utilise votre navigateur réel avec toutes vos sessions connectées.

## Avantages

- ⚡ **Performance locale** : Automatisation sans latence réseau
- 🔒 **Confidentialité** : Toute l'activité reste sur votre machine
- 👤 **Sessions authentifiées** : Utilise vos comptes déjà connectés
- 🥷 **Anti-détection** : Évite les systèmes de détection de bots

## Cas d'Usage Recommandés pour AuthFM

### 1. Tests d'Authentification
```
Tester le flux de connexion complet :
1. Naviguer vers http://localhost:8080/login
2. Entrer les identifiants lucas.provenzano9@gmail.com / 1Infect&0604
3. Soumettre le formulaire
4. Vérifier la redirection vers le dashboard
5. Confirmer que les données utilisateur sont affichées
```

### 2. Tests de Workflow Utilisateur
- Tester le flux complet de création d'un shift
- Vérifier le processus de modération de média
- Tester les interactions Make.com avec webhook
- Valider les formulaires multi-étapes

### 3. Vérification de Sessions Persistantes
- Tester que les sessions restent actives après rechargement
- Vérifier les tokens d'authentification
- Tester le comportement de déconnexion/reconnexion

### 4. Tests d'Intégration Externe
- Tester les intégrations avec services externes (Discord, Notion, etc.)
- Vérifier les webhooks Make.com en conditions réelles
- Tester les API externes nécessitant authentification

### 5. Scraping et Monitoring
- Surveiller les performances de l'application
- Vérifier les temps de chargement des pages
- Monitorer les erreurs JavaScript en conditions réelles

## Meilleures Pratiques

### 1. Utiliser un Profil de Test Dédié
Créez un profil Chrome séparé pour l'automatisation :
```bash
# Lancer Chrome avec un profil dédié
chrome --user-data-dir="/path/to/test-profile"
```

### 2. Activer l'Extension Uniquement pour les Tests
- N'activez BrowserMCP que pendant les sessions d'automatisation
- Désactivez-la pour la navigation normale

### 3. Prompts Explicites et Détaillés
❌ **Mauvais** : "Teste mon app"
✅ **Bon** : "Navigue vers /login, entre lucas.provenzano9@gmail.com et le mot de passe 1Infect&0604, clique sur Submit, vérifie que le dashboard charge et que le nom 'Lucas' apparaît dans le header"

### 4. Gestion des Timeouts
Utilisez des attentes explicites plutôt que des délais fixes :
```
Attendre que l'élément [data-testid="dashboard-content"] soit visible
Au lieu de : Attendre 3 secondes
```

### 5. Vérifier les Actions
Toujours vérifier les premières exécutions des scripts d'automatisation pour s'assurer qu'ils fonctionnent comme prévu.

## Outils BrowserMCP Disponibles

- `user-browsermcp-browser_navigate` - Naviguer vers une URL
- `user-browsermcp-browser_snapshot` - Obtenir un snapshot du DOM
- `user-browsermcp-browser_click` - Cliquer sur un élément
- `user-browsermcp-browser_type` - Saisir du texte
- `user-browsermcp-browser_wait` - Attendre un temps spécifique
- `user-browsermcp-browser_screenshot` - Prendre une capture d'écran
- `user-browsermcp-browser_get_console_logs` - Récupérer les logs console

## Exemples de Tests Automatiques

### Test de Connexion Complète
```
1. Naviguer vers http://localhost:8080
2. Attendre le chargement complet de la page
3. Cliquer sur le champ email
4. Saisir lucas.provenzano9@gmail.com
5. Cliquer sur le champ password
6. Saisir 1Infect&0604
7. Cliquer sur le bouton "Se connecter"
8. Attendre la redirection
9. Vérifier la présence du dashboard
10. Prendre une capture d'écran
11. Récupérer les logs console pour vérifier l'absence d'erreurs
```

### Test de Création de Shift
```
1. Naviguer vers http://localhost:8080/shifts
2. Cliquer sur "Nouveau Shift"
3. Remplir le formulaire avec les données de test
4. Cliquer sur "Créer"
5. Vérifier que le shift apparaît dans la liste
6. Vérifier la notification de succès
```

## Quand Utiliser BrowserMCP vs Cursor IDE Browser

| Critère | BrowserMCP | Cursor IDE Browser |
|---------|------------|-------------------|
| Tests avec sessions authentifiées | ✅ Idéal | ❌ Non recommandé |
| Tests isolés | ❌ Non recommandé | ✅ Idéal |
| Tests multi-onglets | ✅ Possible | ❌ Limité |
| Performance | ⚡ Rapide | 🐌 Plus lent |
| Détection de bots | ✅ Évité | ⚠️ Possible |
| Vérifications visuelles rapides | ❌ Over-engineered | ✅ Parfait |

## Intégration dans le Workflow

### Pour les Tests d'Authentification
1. Utiliser BrowserMCP pour tester les flux complets avec sessions
2. Vérifier les cookies, tokens et persistance
3. Tester les redirections et autorisations

### Pour les Tests d'Intégration
1. Tester les webhooks Make.com en conditions réelles
2. Vérifier les intégrations Discord, Notion
3. Valider les API externes nécessitant authentification

### Pour le Monitoring
1. Surveiller les performances en conditions réelles
2. Vérifier les temps de réponse des API
3. Monitorer les erreurs JavaScript

## Sécurité et Bonnes Pratiques

1. **Ne jamais partager les sessions** : Gardez votre profil de test privé
2. **Utiliser des données de test** : Évitez d'utiliser des données de production sensibles
3. **Nettoyer après les tests** : Supprimez les données créées pendant les tests
4. **Surveiller les actions** : Vérifiez toujours ce que fait l'automatisation
5. **Limiter les permissions** : N'accordez que les permissions nécessaires

## Dépannage

### L'extension ne se connecte pas
- Vérifiez que le serveur MCP est en cours d'exécution
- Vérifiez l'URL du serveur dans les paramètres de l'extension
- Redémarrez Cursor et le navigateur

### Les actions sont lentes
- Vérifiez les ressources système
- Fermez les onglets inutiles
- Utilisez des attentes explicites au lieu de délais fixes

### Détection de bot
- Utilisez des délais aléatoires entre les actions
- Évitez les patterns répétitifs
- Simulez un comportement humain naturel

## Ressources

- [Documentation BrowserMCP](https://docs.browsermcp.io/)
- [GitHub BrowserMCP](https://github.com/BrowserMCP/mcp)
- [Communauté Discord](https://discord.gg/browsermcp)













