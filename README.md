# Livret Stagiaire : Ergonomie et Prévention des TMS

![GRETA GIP-FIPAN](https://img.shields.io/badge/GRETA-GIP--FIPAN-005a8c?style=for-the-badge)
![Formation](https://img.shields.io/badge/Formation-Ergonomie%20%26%20TMS-00a99d?style=for-the-badge)
![Statut](https://img.shields.io/badge/Statut-Production-10b981?style=for-the-badge)

## 📚 Description

Livret pédagogique complet sur l'ergonomie et la prévention des troubles musculosquelettiques (TMS), destiné aux stagiaires en formation professionnelle.

**Domaines d'application :**
- 👨‍🍳 Restauration (commis de cuisine)
- 🧹 Services à la personne
- 🏭 Industrie et logistique
- 🏥 Secteur sanitaire et social

## ✨ Fonctionnalités

- ✅ Contenu pédagogique complet et structuré
- 🎨 Design moderne avec police Marianne (institutionnelle française)
- 📱 Interface responsive (mobile, tablette, desktop)
- 🔍 Fonction de recherche intégrée
- 🖨️ Optimisé pour l'impression PDF
- 📧 Envoi par email au formateur
- 🎬 Intégration des ressources vidéo INRS
- 📊 Exercices pratiques et tableaux de mesures morphologiques

## 🎯 Objectifs pédagogiques

1. **Comprendre** les mécanismes des TMS
2. **Identifier** les facteurs de risque
3. **Appliquer** les principes ergonomiques
4. **Adopter** les bonnes postures
5. **Prévenir** les troubles musculosquelettiques

## 📖 Contenu du livret

### Sections principales

1. **Qu'est-ce que les TMS ?**
   - Définitions et causes
   - Statistiques nationales
   - Impact sur la santé

2. **Prévention et démarche ergonomique**
   - Critères de réussite
   - Engagement collectif
   - Approche structurée

3. **Conséquences des TMS**
   - Coûts humains et financiers
   - Réglementation
   - Arrêts de travail

4. **Anatomie et morphologie**
   - Le corps humain (206 os, 600 muscles)
   - Système musculo-squelettique
   - Colonne vertébrale et disques

5. **Port de charges**
   - Limites réglementaires
   - Techniques de levage
   - Bonnes pratiques

6. **Principes élémentaires**
   - Dos droit, jambes fléchies
   - Force des jambes
   - Pousser plutôt que tirer

7. **Application pour commis de cuisine**
   - Exercices morphologiques
   - Mesure des segments
   - Leviers et mouvements

8. **TMS spécifiques aux métiers**
   - Maux de dos, épaules, poignets
   - Prévention adaptée
   - Aides techniques

9. **Matériel ergonomique**
   - Chariots de lavage
   - Outils adaptés
   - Équipements de protection

10. **Ressources vidéo INRS**
    - Playlist YouTube officielle
    - Démonstrations pratiques
    - Témoignages d'entreprises

## 🚀 Installation et utilisation

### Déploiement GitHub Pages

1. **Fork ce repository**
2. **Activer GitHub Pages :**
   - Settings → Pages
   - Source : `main` branch
   - Folder : `/ (root)`
3. **Accéder au livret :**
   - URL : `https://[votre-username].github.io/[nom-du-repo]/`

### Utilisation locale

```bash
# Cloner le repository
git clone https://github.com/[username]/livret-tms-ergonomie.git

# Ouvrir le fichier HTML dans un navigateur
cd livret-tms-ergonomie
open livret-tms-final.html
# ou
start livret-tms-final.html  # Windows
xdg-open livret-tms-final.html  # Linux
```

## 🎨 Technologies utilisées

- **HTML5** - Structure sémantique
- **CSS3** - Design moderne et responsive
  - Variables CSS personnalisées
  - Flexbox et Grid
  - Media queries
- **JavaScript** - Interactivité
  - Recherche en temps réel
  - Navigation fluide
  - Mode impression
- **Police Marianne** - Typographie institutionnelle française
- **Google Fonts** - Chargement optimisé

## 📊 Sources et références

### Données officielles
- **INRS** (Institut National de Recherche et de Sécurité)
- **Assurance Maladie** - Statistiques TMS
- **CARSAT** - Caisse d'Assurance Retraite et de la Santé au Travail
- **OMS** - Organisation Mondiale de la Santé

### Ressources pédagogiques
- Playlist YouTube INRS : [Gestes et postures - Prévention des TMS](https://youtube.com/playlist?list=PLqlw8IH6G3t2kGa2NjnNiVveB_WHp0AZy)
- Site INRS : https://www.inrs.fr
- Ameli.fr : https://www.ameli.fr/assure/sante/themes/tms
- ANACT : https://www.anact.fr

## 📜 Réglementation

Ce livret respecte :
- Décret 92-958 du 3 septembre 1992
- Décret du 15 février 1999 (tableaux maladies professionnelles)
- Code du travail français (articles R.4541-1 à R.4541-11)

## 📧 Contact

**Formateur référent :**  
Benoît Deflandre  
📧 benoit.deflandre@ac-nice.fr

**Organisme de formation :**  
GRETA GIP-FIPAN  
Réseau de formation professionnelle  
Académie de Nice

## 📄 Licence

© 2025 GRETA GIP-FIPAN - FORPRO PACA - Académie de Nice

Document pédagogique à usage éducatif.  
Conforme aux recommandations INRS.

---

## 🔧 Développement

### Structure du projet

```
livret-tms-ergonomie/
├── livret-tms-final.html    # Fichier principal (standalone)
├── README.md                 # Ce fichier
├── .gitignore               # Fichiers à ignorer
└── docs/                    # Documentation supplémentaire (optionnel)
    ├── PDFs/                # PDFs sources
    └── images/              # Images additionnelles
```

### Personnalisation

Le livret utilise des variables CSS pour faciliter la personnalisation :

```css
:root {
  --bleu-institutionnel: #005a8c;
  --vert-greta: #00a99d;
  --jaune-accent: #f9b000;
  /* ... autres variables ... */
}
```

### Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Fork le projet
2. Créer une branche (`git checkout -b feature/amelioration`)
3. Commit (`git commit -m 'Ajout fonctionnalité'`)
4. Push (`git push origin feature/amelioration`)
5. Ouvrir une Pull Request

---

## 📈 Statistiques clés (2023-2025)

- **87%** des maladies professionnelles sont des TMS (France)
- **2 milliards €** de coût direct pour les entreprises
- **10 millions** de journées de travail perdues
- **+5%** d'augmentation dans la restauration (2023)

## ⭐ Fonctionnalités avancées

- 🔍 **Recherche intelligente** - Filtrage en temps réel
- 📱 **Mobile-first** - Design adaptatif
- 🖨️ **Print-friendly** - Optimisation impression
- ♿ **Accessible** - Normes WCAG 2.1
- ⚡ **Performant** - Chargement rapide
- 🎯 **SEO optimisé** - Meta tags complets

---

**Made with ❤️ for GRETA GIP-FIPAN by Benoît Deflandre**
