# 🍽️ Dark Kitchen MVP - Version de Lancement

## 📌 Description du Projet

Application web permettant aux clients de commander en ligne auprès d'une dark kitchen nocturne à Bruxelles (22h-4h) avec paiement à la livraison en espèces. Interface d'administration simplifiée pour le gestionnaire qui supervise toute la chaîne.

**Objectif MVP** : Valider le concept avec une version fonctionnelle minimale mais complète.

---

## 🎯 Concept Unique

### 🌙 Dark Kitchen Nocturne
- **Horaires** : 22h à 4h du matin
- **Cible** : Noctambules, fêtards, travailleurs de nuit, étudiants
- **Zone** : Bruxelles uniquement
- **Paiement** : Espèces à la livraison

### 🚀 Philosophie MVP
- **Simplicité** : Fonctionnalités essentielles uniquement
- **Rapidité** : Mise en ligne rapide pour tester le marché
- **Évolutivité** : Base solide pour ajouts futurs

---

## 👥 Rôles Utilisateurs (MVP)

### 🛍️ Client
**Permissions :** Consultation et commande
- Consulter le menu complet avec prix et disponibilité
- Ajouter des produits au panier
- Passer commande avec adresse de livraison
- Suivre l'état de sa commande en temps réel
- Recevoir les notifications de progression

### 👨‍💼 Gestionnaire (Multi-casquettes)
**Permissions :** Gestion complète
- Dashboard avec vue d'ensemble des opérations
- Gestion du catalogue (produits, prix, stocks)
- Réception et traitement des commandes
- Mise à jour manuelle des statuts de commande
- Préparation des commandes (rôle cuisinier)
- Gestion des livraisons (rôle livreur)

---

## 🏗️ Architecture Technique

```
┌─────────────────┐    HTTP/WebSocket    ┌─────────────────┐    JPA/Hibernate    ┌─────────────────┐
│   React Frontend │ ◄─────────────────► │ Spring Boot API │ ◄─────────────────► │   PostgreSQL    │
│   (Port 3000)   │                     │   (Port 8080)   │                     │   (Port 5432)   │
└─────────────────┘                     └─────────────────┘                     └─────────────────┘
```

### Communication
- **REST API** : CRUD operations pour menu, commandes, stocks
- **WebSocket** : Mise à jour temps réel des commandes
- **JWT Authentication** : Sécurisation simple

---

## 🛠️ Stack Technique (MVP)

### Frontend (React)
- **React.js 18+** : Framework UI
- **Material-UI (MUI) 5+** : Composants prêts à l'emploi
- **React Router 6+** : Navigation client/admin
- **Axios** : Requêtes HTTP
- **SockJS + STOMP** : WebSocket pour temps réel
- **React Hook Form** : Gestion des formulaires

### Backend (Spring Boot)
- **Spring Boot 3.2+** : Framework backend
- **Spring Data JPA** : Couche de persistance
- **Spring Security + JWT** : Authentification basique
- **Spring WebSocket** : Communication temps réel
- **PostgreSQL** : Base de données
- **Lombok** : Réduction du boilerplate

---

## 📱 Fonctionnalités MVP

### 🛍️ Interface Client

#### 📋 Consultation Menu
- **Catalogue simple** avec catégories (Entrées, Plats, Desserts, Boissons)
- **Affichage produits** :
  - Photo, nom, description
  - Prix clairement affiché
  - Stock disponible ou "Rupture"
  - Bouton "Ajouter au panier" (désactivé si rupture)

#### 🛒 Commande
- **Panier** avec récapitulatif et modification des quantités
- **Formulaire simple** :
  - Nom, téléphone
  - Adresse complète à Bruxelles
  - Validation côté client
- **Confirmation** avec numéro de commande unique

#### 📦 Suivi Simple
- **Page de suivi** avec numéro de commande
- **4 statuts** :
  - 🔄 **PENDING** : Commande reçue
  - 👨‍🍳 **PREPARING** : En préparation
  - 🚚 **OUT_FOR_DELIVERY** : En livraison
  - ✅ **DELIVERED** : Livrée
- **Notifications** dans l'application uniquement

### 👨‍💼 Interface Gestionnaire

#### 📊 Dashboard Simplifié
- **Commandes du jour** avec statuts
- **Liste temps réel** des commandes actives
- **Actions rapides** : changer statut, voir détails
- **Métriques basiques** : nombre de commandes, CA du jour

#### 🍕 Gestion Produits
- **CRUD simple** : ajouter, modifier, supprimer produits
- **Upload d'image** basique
- **Gestion stock** manuelle avec alertes visuelles
- **Activation/désactivation** rapide des produits

#### 🛍️ Gestion Commandes
- **Vue chronologique** de toutes les commandes
- **Détails complets** : client, produits, adresse
- **Changement de statut** manuel avec notification client
- **Informations livraison** : adresse, téléphone

---

## 🗄️ Modèle de Données (MVP)

### Tables Essentielles

#### Users
- **id**, username, email, password_hash
- **role** (CLIENT/MANAGER)
- first_name, last_name, phone
- timestamps

#### Categories
- **id**, name, description
- display_order, is_active

#### Products
- **id**, name, description, price
- image_url, stock_quantity
- category_id (FK), is_available
- timestamps

#### Orders
- **id**, order_number (unique)
- client_name, client_phone, client_address
- status, total_amount
- created_at, updated_at

#### Order_Items
- **id**, order_id (FK), product_id (FK)
- product_name, product_price (snapshot)
- quantity, total_price

---

## 🔌 API Endpoints (MVP)

### Publiques
- `GET /api/products` - Menu complet
- `GET /api/categories` - Catégories
- `POST /api/orders` - Passer commande
- `GET /api/orders/{orderNumber}` - Suivi commande

### Authentification
- `POST /api/auth/login` - Connexion gestionnaire
- `GET /api/auth/me` - Profil

### Gestionnaire
- `GET /api/admin/orders` - Toutes les commandes
- `PUT /api/admin/orders/{id}/status` - Changer statut
- `GET /api/admin/products` - Gestion produits
- `POST /api/admin/products` - Créer produit
- `PUT /api/admin/products/{id}` - Modifier produit
- `PATCH /api/admin/products/{id}/stock` - Ajuster stock
- `GET /api/admin/dashboard` - Métriques basiques

### WebSocket
- `/ws/orders` - Notifications commandes temps réel

---

## 🔐 Sécurité (MVP)

### Authentification Simplifiée
- **JWT tokens** pour le gestionnaire uniquement
- **Sessions anonymes** pour les clients
- **Pas d'inscription** client (commande directe)

### Protection
- **Endpoints publics** : menu, commande, suivi
- **Endpoints admin** : gestion produits et commandes
- **Validation** : côté client et serveur
- **CORS** configuré pour production

---

## 🚀 Déploiement (MVP)

### Configuration Simple
- **Frontend** : Build React servi par Nginx
- **Backend** : JAR Spring Boot avec Tomcat embarqué
- **Database** : PostgreSQL local ou cloud
- **Single server** : tout sur une machine

### Variables d'Environnement
```
# Backend
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/dark_kitchen_mvp
JWT_SECRET=your-secret-key
CORS_ALLOWED_ORIGINS=https://yourdomain.com

# Frontend
REACT_APP_API_URL=https://api.yourdomain.com
```

---

## 🧪 Tests (MVP)

### Tests Essentiels
- **Backend** : Tests unitaires des services critiques
- **Frontend** : Tests des composants principaux
- **Intégration** : Tests API complets
- **Manuel** : Parcours utilisateur complet

### Validation MVP
- [ ] Client peut consulter le menu
- [ ] Client peut passer commande
- [ ] Client reçoit un numéro de suivi
- [ ] Gestionnaire voit les commandes
- [ ] Gestionnaire peut changer les statuts
- [ ] WebSocket fonctionne en temps réel
- [ ] Stock se met à jour automatiquement

---

## 📊 Métriques MVP

### KPIs de Validation
- **Commandes par nuit** (objectif : 5-10 pour commencer)
- **Panier moyen** en euros
- **Temps moyen** commande → livraison
- **Taux d'abandon** de panier
- **Satisfaction client** (retours directs)

### Analytics Simples
- **Google Analytics** basique
- **Logs applicatifs** pour debugging
- **Monitoring** serveur basique

---

## 🔄 Migration vers Version Complète

### Prêt pour Évolution
- **Architecture scalable** : ajout facile de nouveaux rôles
- **Base de données extensible** : nouvelles tables sans impact
- **API RESTful** : nouveaux endpoints sans breaking changes
- **Frontend modulaire** : nouvelles interfaces par rôle

### Signaux pour Évoluer
- **Volume** : +20 commandes/nuit régulièrement
- **Complexité** : gestionnaire débordé par les tâches multiples
- **Demandes clients** : fonctionnalités avancées récurrentes
- **Croissance** : besoin d'une équipe dédiée

---

## 💰 Budget MVP (Estimation)

### Développement
- **Frontend React** : 15-20 jours
- **Backend Spring** : 15-20 jours
- **Tests & Debug** : 5-8 jours
- **Total** : ~40-50 jours de développement

### Hébergement (Mensuel)
- **Serveur VPS** : 20-50€
- **Domaine** : 10€/an
- **SSL** : Gratuit (Let's Encrypt)
- **Total** : ~30-60€/mois

---

## 🎯 Checklist Lancement MVP

### Avant Développement
- [ ] Finaliser le design des interfaces principales
- [ ] Choisir le nom de domaine
- [ ] Préparer les photos de produits
- [ ] Définir le menu initial

### Avant Mise en Production
- [ ] Tests complets sur environnement de staging
- [ ] Configuration du serveur de production
- [ ] Mise en place du monitoring basique
- [ ] Plan de communication (réseaux sociaux, etc.)

### Post-Lancement
- [ ] Suivi quotidien des métriques
- [ ] Collecte des retours clients
- [ ] Optimisations basées sur l'usage réel
- [ ] Planification version complète

---

**Cette version MVP te permet de valider ton concept rapidement avec un investissement minimal, tout en gardant une base solide pour évoluer vers la version complète ! 🚀**
