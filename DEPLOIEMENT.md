# 🚀 Guide de Déploiement GitHub Pages

## Étape 1 : Préparer le repository

### 1.1 Créer un nouveau repository sur GitHub

1. Aller sur https://github.com
2. Cliquer sur **"New repository"** (bouton vert)
3. Remplir les informations :
   - **Repository name** : `livret-tms-ergonomie` (ou autre nom)
   - **Description** : "Livret stagiaire : Ergonomie et Prévention des TMS - GRETA GIP-FIPAN"
   - **Visibility** : Public (pour GitHub Pages gratuit)
   - ⚠️ **NE PAS** cocher "Initialize with README" (on a déjà les fichiers)
4. Cliquer sur **"Create repository"**

### 1.2 Initialiser Git localement

```bash
# Se placer dans le dossier contenant les fichiers
cd /chemin/vers/dossier

# Initialiser Git
git init

# Ajouter tous les fichiers
git add .

# Premier commit
git commit -m "Initial commit: Livret TMS Ergonomie GRETA GIP-FIPAN"

# Créer la branche main (si nécessaire)
git branch -M main

# Ajouter le repository distant
git remote add origin https://github.com/VOTRE-USERNAME/livret-tms-ergonomie.git

# Pousser les fichiers
git push -u origin main
```

## Étape 2 : Activer GitHub Pages

1. Sur GitHub, aller dans votre repository
2. Cliquer sur **"Settings"** (⚙️ en haut à droite)
3. Dans le menu latéral gauche, cliquer sur **"Pages"**
4. Dans la section **"Build and deployment"** :
   - **Source** : Sélectionner "Deploy from a branch"
   - **Branch** : Sélectionner "main" + "/ (root)"
   - Cliquer sur **"Save"**

5. ⏱️ **Attendre 1-2 minutes** pour le déploiement

6. ✅ Une fois déployé, l'URL apparaîtra :
   ```
   https://VOTRE-USERNAME.github.io/livret-tms-ergonomie/
   ```

## Étape 3 : Vérifier le déploiement

### 3.1 Accéder au site

Ouvrir l'URL dans votre navigateur :
```
https://VOTRE-USERNAME.github.io/livret-tms-ergonomie/
```

### 3.2 Tester les fonctionnalités

- ✅ La page charge correctement
- ✅ Les styles s'affichent (police Marianne, couleurs)
- ✅ La recherche fonctionne
- ✅ Les liens de navigation fonctionnent
- ✅ Le bouton d'impression fonctionne
- ✅ Les liens externes (INRS, YouTube) s'ouvrent

## Étape 4 : Personnaliser l'URL (optionnel)

### Option A : Domaine personnalisé

Si vous avez un domaine (ex: `formation-tms.fr`) :

1. Dans Settings → Pages
2. Section **"Custom domain"**
3. Entrer votre domaine
4. Cliquer sur "Save"
5. Configurer les DNS chez votre registrar

### Option B : Utiliser un sous-domaine GitHub

L'URL par défaut est :
```
https://VOTRE-USERNAME.github.io/livret-tms-ergonomie/
```

## Étape 5 : Mises à jour futures

Pour mettre à jour le site après des modifications :

```bash
# Modifier les fichiers localement
# Puis :

git add .
git commit -m "Description des modifications"
git push origin main
```

Le site sera automatiquement redéployé en 1-2 minutes.

## 🎯 URL finale pour vos stagiaires

Une fois déployé, partagez cette URL avec vos stagiaires :

```
📚 Livret TMS Ergonomie
https://VOTRE-USERNAME.github.io/livret-tms-ergonomie/
```

## 💡 Conseils

### Pour faciliter l'accès

Vous pouvez créer :
- Un **QR Code** de l'URL (avec qr-code-generator.com)
- Un **lien court** (avec bit.ly ou tinyurl.com)
- Un **marque-page** dans le navigateur

### Pour imprimer

1. Ouvrir le livret en ligne
2. Cliquer sur "🖨️ Imprimer le livret"
3. Choisir "Enregistrer au format PDF"
4. Le PDF est optimisé pour l'impression

## 🔧 Troubleshooting

### Le site ne s'affiche pas

1. Vérifier que GitHub Pages est activé (Settings → Pages)
2. Vérifier que la branche est bien "main"
3. Attendre 2-3 minutes après l'activation
4. Vider le cache du navigateur (Ctrl+F5)

### Les styles ne s'affichent pas

1. Vérifier que le fichier HTML est bien `livret-tms-final.html`
2. Vérifier l'URL : doit finir par `/livret-tms-final.html`
3. Si problème persiste, renommer `livret-tms-final.html` en `index.html`

### Erreur 404

1. Vérifier l'orthographe de l'URL
2. Vérifier que les fichiers sont bien dans la branche `main`
3. Vérifier que GitHub Pages est activé

## 📧 Support

En cas de problème, contacter :
- Benoît Deflandre : benoit.deflandre@ac-nice.fr
- Support GitHub : https://docs.github.com/pages

---

**Bon déploiement ! 🚀**
