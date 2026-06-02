# ✊ SYNDICAM — Application de Gestion Syndicale

**Application web moderne pour les syndicats au Cameroun et en Afrique francophone.**

> © 2025 **Raphaël TOMI NGATCHOU** · Tous droits réservés

---

## 🚀 Démarrage rapide

### Prérequis
- Node.js 18+ installé → [nodejs.org](https://nodejs.org)
- Un compte [Anthropic](https://console.anthropic.com) pour la clé API (assistant IA)

### Installation locale (PC)

```bash
# 1. Cloner le dépôt
git clone https://github.com/VOTRE_USERNAME/syndicam.git
cd syndicam

# 2. Installer les dépendances
npm install

# 3. Configurer les variables d'environnement
cp .env.local.example .env.local
# Ouvrez .env.local et renseignez votre clé API Anthropic

# 4. Lancer en développement
npm run dev
```

L'application sera disponible sur → **http://localhost:3000**

Pour accès réseau local (autres appareils sur le même Wi-Fi) :
```bash
npm run dev -- --hostname 0.0.0.0
```
Accédez depuis Android : `http://VOTRE_IP_LOCALE:3000`

---

## 📦 Déploiement sur Vercel (recommandé)

```bash
# 1. Build de production
npm run build

# 2. Déployer sur Vercel
npx vercel --prod
```

Ou via l'interface Vercel :
1. Poussez ce code sur GitHub
2. Importez le dépôt sur [vercel.com](https://vercel.com)
3. Ajoutez la variable `NEXT_PUBLIC_ANTHROPIC_API_KEY` dans les paramètres Vercel
4. Cliquez **Deploy** ✅

---

## 📱 Installation sur Android (PWA)

1. Ouvrez l'URL déployée dans **Chrome sur Android**
2. Menu **⋮** → **"Ajouter à l'écran d'accueil"**
3. L'application s'installe comme une vraie appli native 🎉

---

## 🗂️ Structure du projet

```
syndicam/
├── app/
│   ├── layout.jsx          # Layout Next.js (métadonnées, PWA)
│   ├── page.jsx            # Page principale
│   └── globals.css         # Styles globaux
├── components/
│   ├── SYNDICAM.jsx        # Composant principal (sidebar + routing)
│   ├── constants.js        # Couleurs, données, constantes
│   ├── UI.jsx              # Composants réutilisables (Avatar, Badge, etc.)
│   ├── Dashboard.jsx       # Tableau de bord
│   ├── Members.jsx         # Gestion des adhérents
│   ├── Cotisations.jsx     # Suivi des cotisations
│   ├── Communication.jsx   # Communication interne
│   ├── Reunions.jsx        # Gestion des réunions
│   ├── Conflits.jsx        # Conflits & litiges
│   ├── Juridique.jsx       # Bibliothèque juridique
│   ├── Finance.jsx         # Gestion financière
│   ├── Greves.jsx          # Grèves & mobilisation
│   ├── Archives.jsx        # Archivage numérique
│   └── AIAssistant.jsx     # Assistant IA (Claude)
├── public/
│   └── manifest.json       # PWA manifest (Android)
├── .env.local.example      # Template variables d'environnement
├── .gitignore
├── next.config.js
├── package.json
└── README.md
```

---

## ⚙️ Variables d'environnement

Créez un fichier `.env.local` à la racine :

```env
# Obligatoire — Clé API Anthropic (assistant IA)
NEXT_PUBLIC_ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxx

# Optionnel — Base de données Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxxxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxxxxxxxxxxxxxxxxxxxxxxx
```

---

## 📋 Modules inclus

| Module | Description |
|--------|-------------|
| 📊 Tableau de bord | Stats, alertes, graphiques financiers |
| 👥 Adhérents | Fiches membres, carte syndicale QR, recherche |
| 💰 Cotisations | MTN MoMo, Orange Money, reçus PDF |
| 📢 Communication | WhatsApp massif, SMS, notifications |
| 📅 Réunions | Planification, convocations, présences QR |
| ⚖️ Conflits | Suivi dossiers, priorités, juristes |
| 📋 Juridique | Code du Travail, modèles de lettres, IA juridique |
| 📊 Finances | Journal comptable, graphiques, export Excel |
| ✊ Grèves | Alerte massive, planification, revendications |
| 🗂️ Archives | Documents PDF, recherche, stockage cloud |
| 🤖 Assistant IA | Rédaction automatique, conseils juridiques |

---

## 🛠️ Technologies

- **Frontend** : Next.js 14, React 18
- **Styles** : CSS-in-JS (inline styles, zéro dépendance)
- **IA** : Claude (Anthropic API)
- **PWA** : Web App Manifest pour Android
- **Déploiement** : Vercel

---

## 📞 Contact

**Raphaël TOMI NGATCHOU**  
Développeur de SYNDICAM  
Application dédiée aux syndicats d'Afrique francophone 🌍
