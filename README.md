# 🍔 StadEat — Robot Food Delivery Stadium App
## CNR 2026 · MecaWorld Cup 2030

---

## 📁 Structure du projet

```
stadeat/
├── client/
│   └── index.html        ← Application mobile supporter
├── admin/
│   └── index.html        ← Dashboard admin restaurant
└── README.md             ← Ce fichier
```

---

## 🚀 Comment lancer le projet sur ton PC

### Option 1 — Ultra simple (sans installation)

Double-clique sur les fichiers HTML directement dans ton explorateur.
- `client/index.html` → App mobile
- `admin/index.html` → Dashboard admin

**Attention :** Google Fonts ne chargera pas en offline.
Pour un rendu parfait, utilise l'Option 2.

---

### Option 2 — Serveur local (recommandé)

#### Si tu as Python installé (Windows/Mac/Linux) :

```bash
# Va dans le dossier stadeat
cd stadeat

# Lance le serveur
python -m http.server 8080
```

Ouvre ensuite dans ton navigateur :
- **App client :** http://localhost:8080/client/
- **Admin :** http://localhost:8080/admin/

#### Si tu as Node.js installé :

```bash
# Installe le serveur simple
npm install -g live-server

# Lance depuis le dossier stadeat
cd stadeat
live-server --port=8080
```

---

## 📱 Comment montrer à ton équipe

### Option A — Même réseau Wi-Fi (idéal pour les démos)

1. Lance le serveur Python/Node sur ton PC
2. Trouve l'IP de ton PC :
   - Windows : `ipconfig` → cherche "Adresse IPv4"
   - Mac/Linux : `ifconfig` → cherche "inet"
3. Donne l'adresse à ton équipe sur leurs téléphones :
   - `http://192.168.1.XX:8080/client/` (remplace XX par ton IP)
4. Ils ouvrent l'URL dans leur navigateur mobile → app installable !

### Option B — Ngrok (partage internet, sans même réseau)

```bash
# Installe ngrok : https://ngrok.com/download
ngrok http 8080
```
Ngrok te donne une URL publique type `https://abc123.ngrok.io`
Partage cette URL à ton équipe — accessible de n'importe où !

### Option C — Déploiement gratuit sur Netlify (5 minutes)

1. Va sur https://netlify.com
2. Crée un compte gratuit
3. Glisse le dossier `stadeat` sur la page Netlify
4. Tu obtiens une URL permanente type `https://stadeat.netlify.app`
5. Partage l'URL — accessible partout, sur mobile et desktop

---

## 🔧 Comment personnaliser

### Changer le menu
Dans `client/index.html`, cherche `const MENU=[` et modifie les articles :
```javascript
{id:1, name:"Ton plat", desc:"Description", price:35, emoji:"🍕", cat:"repas", tags:["halal"], restau:"Ton Restaurant"},
```

### Ajouter un restaurant
Dans le HTML client, cherche `class="restau-scroll"` et ajoute une carte.

### Changer les couleurs
En haut de chaque fichier, dans `:root { }`, modifie :
```css
--red: #E50011;     /* Rouge Maroc */
--green: #17A376;   /* Vert Maroc */
--gold: #D29D63;    /* Or */
```

---

## 📲 Convertir en app Android (Java)

Pour transformer le client en vraie app Android :

### 1. Avec WebView (le plus simple — 1 heure)
```java
// MainActivity.java
WebView webView = findViewById(R.id.webview);
webView.getSettings().setJavaScriptEnabled(true);
webView.getSettings().setGeolocationEnabled(true);
webView.loadUrl("file:///android_asset/index.html");
```
Place `client/index.html` dans `app/src/main/assets/`

### 2. Avec React Native (optionnel)
```bash
npx create-expo-app StadEat
cd StadEat
npx expo start
```

---

## 🌐 Pages disponibles

| URL | Description |
|-----|-------------|
| `/client/` | App mobile supporter (commander, payer, suivre) |
| `/admin/` | Dashboard restaurant (gérer commandes, robots, menu) |

---

## ✨ Fonctionnalités démontrables

### App Client (mobile)
- ✅ Navigation entre 4 restaurants
- ✅ Filtre menu par catégorie
- ✅ Ajout/suppression articles au panier
- ✅ Saisie du siège GPS
- ✅ 4 modes de paiement sélectionnables
- ✅ Récapitulatif commande avec TVA
- ✅ Suivi commande en temps réel (simulé)
- ✅ Compte à rebours livraison
- ✅ Code de déverrouillage de la box
- ✅ Profil utilisateur + historique

### Admin Dashboard
- ✅ KPI en temps réel (commandes, revenus, temps livraison)
- ✅ Tableau commandes avec statuts
- ✅ Actions : accepter, assigner robot, marquer livré
- ✅ Simuler une nouvelle commande (bouton test)
- ✅ Statut 5 robots en temps réel (batterie qui descend en live!)
- ✅ Gestion menu (activer/désactiver articles)
- ✅ Statistiques avec graphiques
- ✅ Centre de notifications

---

## 👥 Équipe CNR 2026

Projet : **StadEat — Robot Food Delivery**
Compétition : CNR 2026 · 14e édition
Thème : MecaWorld Cup 2030 · Smart & Sustainable Innovation
Lieu finale : ENSA Tétouan · 25-26 Avril 2026

Contact : clubmecatroniqueensate@gmail.com
