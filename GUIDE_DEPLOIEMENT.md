# 🚖 Allo Dakar Drive — Guide de Déploiement Complet
## Solution complète : Supabase (DB) + Vercel (Front)

---

## 📋 RÉCAPITULATIF

| Composant | Service | Coût |
|-----------|---------|------|
| Base de données | Supabase | **Gratuit** (500 Mo) |
| Hébergement web | Vercel | **Gratuit** (100 Go/mois) |
| Code source | GitHub | **Gratuit** |
| Domaine (optionnel) | Namecheap/OVH | ~5 000 F/an |

---

## ÉTAPE 1 — Créer votre base de données Supabase

### 1.1 Créer un compte Supabase
1. Allez sur **https://supabase.com**
2. Cliquez **"Start your project"**
3. Connectez-vous avec Google ou créez un compte email
4. Cliquez **"New project"**
5. Remplissez :
   - **Name** : `allo-dakar-drive`
   - **Database Password** : choisissez un mot de passe fort (notez-le !)
   - **Region** : choisissez `EU West` (le plus proche du Sénégal)
6. Cliquez **"Create new project"** — attendez 2 minutes

### 1.2 Exécuter le schéma SQL
1. Dans votre projet Supabase, cliquez **"SQL Editor"** dans le menu gauche
2. Cliquez **"New query"**
3. Copiez-collez **tout le contenu** du fichier `supabase/migrations/001_schema.sql`
4. Cliquez **"Run"** (bouton vert)
5. ✅ Vous devriez voir "Success. No rows returned"

### 1.3 Récupérer vos clés API
1. Cliquez **"Project Settings"** (icône ⚙️ en bas à gauche)
2. Cliquez **"API"**
3. Copiez et notez ces deux valeurs :
   - **Project URL** → ressemble à `https://abcdefgh.supabase.co`
   - **anon public key** → longue chaîne commençant par `eyJ...`

---

## ÉTAPE 2 — Mettre le code sur GitHub

### 2.1 Créer un compte GitHub (si pas encore fait)
1. Allez sur **https://github.com**
2. Cliquez **"Sign up"** et créez un compte gratuit

### 2.2 Créer un nouveau dépôt
1. Cliquez le **"+"** en haut à droite → **"New repository"**
2. **Repository name** : `allo-dakar-drive`
3. Laissez **"Public"** coché (gratuit)
4. Cliquez **"Create repository"**

### 2.3 Uploader le code
Vous avez deux options :

**Option A — Interface web (plus simple) :**
1. Sur la page de votre dépôt, cliquez **"uploading an existing file"**
2. Glissez-déposez tout le dossier `allo-dakar-drive`
3. Cliquez **"Commit changes"**

**Option B — Terminal (si vous avez Git installé) :**
```bash
cd allo-dakar-drive
git init
git add .
git commit -m "Initial commit — Allo Dakar Drive"
git remote add origin https://github.com/VOTRE_USERNAME/allo-dakar-drive.git
git push -u origin main
```

---

## ÉTAPE 3 — Déployer sur Vercel

### 3.1 Connecter GitHub à Vercel
1. Allez sur **https://vercel.com** (vous avez déjà un compte ✅)
2. Cliquez **"Add New Project"**
3. Sélectionnez **"Import Git Repository"**
4. Cliquez **"Continue with GitHub"** et autorisez l'accès
5. Trouvez `allo-dakar-drive` dans la liste et cliquez **"Import"**

### 3.2 Configurer les variables d'environnement
⚠️ **ÉTAPE CRITIQUE** — sans ça, l'app ne se connecte pas à la base de données

1. Avant de cliquer "Deploy", faites défiler jusqu'à **"Environment Variables"**
2. Ajoutez ces deux variables (cliquez "+ Add" pour chacune) :

| Name | Value |
|------|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | votre Project URL (ex: `https://abcdefgh.supabase.co`) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | votre anon key (ex: `eyJhbGci...`) |

3. Cliquez **"Deploy"**
4. ⏳ Attendez 2-3 minutes
5. ✅ Vercel vous donne une URL du type : `https://allo-dakar-drive.vercel.app`

---

## ÉTAPE 4 — Vérifier le déploiement

### 4.1 Tester l'application
1. Ouvrez votre URL Vercel dans le navigateur
2. Cliquez sur une destination (ex: Thiès)
3. Choisissez un horaire et un mode de paiement
4. Cliquez "Confirmer & Payer"
5. ✅ La réservation doit apparaître dans Supabase

### 4.2 Vérifier dans Supabase
1. Retournez sur **app.supabase.com**
2. Cliquez **"Table Editor"**
3. Cliquez sur la table **"reservations"**
4. ✅ Vous devez voir votre réservation de test

### 4.3 Ouvrir le dashboard admin
- Ajoutez `/dashboard` à votre URL : `https://allo-dakar-drive.vercel.app/dashboard`

---

## ÉTAPE 5 — (Optionnel) Domaine personnalisé

### Connecter votre propre domaine
1. Achetez un domaine sur **OVH** ou **Namecheap** (ex: `allodakardrive.sn`)
2. Dans Vercel → votre projet → **"Settings"** → **"Domains"**
3. Tapez votre domaine et cliquez **"Add"**
4. Suivez les instructions DNS fournies par Vercel
5. ⏳ Propagation DNS : 5 minutes à 48 heures

---

## 🛟 DÉPANNAGE

### L'app affiche "erreur de connexion"
→ Vérifiez que vos variables d'environnement Vercel sont correctes
→ Redéployez depuis Vercel : **"Deployments"** → **"Redeploy"**

### Les réservations n'apparaissent pas dans Supabase
→ Vérifiez que le SQL a bien été exécuté (Étape 1.2)
→ Vérifiez les politiques RLS dans Supabase → Authentication → Policies

### Le build Vercel échoue
→ Vérifiez les logs dans Vercel → **"Deployments"** → cliquez sur le build
→ L'erreur est affichée en rouge avec la ligne problématique

---

## 📞 SUPPORT

Pour toute question technique :
- Documentation Supabase : **https://supabase.com/docs**
- Documentation Vercel : **https://vercel.com/docs**
- Status Supabase : **https://status.supabase.com**

---

*Guide généré pour Allo Dakar Drive — Mars 2026*
