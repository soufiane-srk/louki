# 🍽️ Dark Kitchen - Vision Complète (Roadmap Long Terme)

## 📌 Description du Projet

Application web full-stack permettant aux clients de consulter le menu d'une dark kitchen, passer commande en ligne et suivre l'état de leur commande en temps réel. Les administrateurs disposent d'un tableau de bord complet pour gérer le menu, surveiller les commandes et suivre les stocks.

**Objectif principal** : Digitaliser complètement l'expérience de commande d'une dark kitchen avec gestion automatisée des stocks et communication temps réel.

---

## 👥 Rôles et Utilisateurs

### 🛍️ Client
**Permissions :** Consultation et commande
- Consulter le menu et les produits disponibles
- Ajouter des produits au panier
- Passer commande avec informations de livraison
- Suivre l'état de ses commandes en temps réel
- Consulter l'historique de ses commandes
- Recevoir des notifications sur l'avancement

### 👨‍🍳 Cuisinier
**Permissions :** Gestion de la production
- Voir les commandes à préparer en temps réel
- Marquer les commandes comme "En préparation"
- Signaler quand une commande est "Prête"
- Consulter les temps de préparation estimés
- Signaler les ruptures de stock pendant la préparation
- Accéder à la liste des allergènes par commande

### 🚚 Livreur
**Permissions :** Gestion des livraisons
- Voir les commandes prêtes à livrer
- Récupérer les informations de livraison (adresse, téléphone)
- Marquer les commandes comme "En livraison"
- Confirmer la livraison avec statut "Livrée"
- Signaler les problèmes de livraison
- Consulter l'historique de ses livraisons

### 👨‍💼 Gestionnaire
**Permissions :** Administration complète
- Dashboard avec vue d'ensemble de toutes les opérations
- Gestion complète du catalogue (produits, catégories, prix)
- Surveillance et ajustement des stocks
- Suivi de toutes les commandes et modification des statuts
- Gestion des utilisateurs et attribution des rôles
- Accès aux statistiques et analytics complètes
- Configuration des paramètres de l'application

---

## 🎯 Objectifs Fonctionnels

### Interface Multi-Rôles
- **Authentification centralisée** avec redirection selon le rôle
- **Tableaux de bord spécialisés** pour chaque type d'utilisateur
- **Notifications ciblées** selon les responsabilités
- **Workflow optimisé** pour chaque étape de la chaîne

### Collaboration et Efficacité
- **Synchronisation temps réel** entre tous les rôles
- **Traçabilité complète** de chaque commande
- **Alertes automatiques** pour optimiser les processus
- **Reporting adapté** aux besoins de chaque utilisateur

---

## 🏗️ Architecture Technique

```
┌─────────────────┐    HTTP/WebSocket    ┌─────────────────┐    JPA/Hibernate    ┌─────────────────┐
│   React Frontend │ ◄─────────────────► │ Spring Boot API │ ◄─────────────────► │   PostgreSQL    │
│   (Port 3000)   │                     │   (Port 8080)   │                     │   (Port 5432)   │
└─────────────────┘                     └─────────────────┘                     └─────────────────┘
```

### Flux de Communication
1. **REST API** : Communication classique HTTP pour CRUD
2. **WebSocket** : Mise à jour temps réel (commandes, stocks)
3. **JWT Authentication** : Sécurisation des endpoints

---

## 🛠️ Stack Technique

### Frontend (React)
- **React.js 18+** : Framework UI avec hooks
- **Material-UI (MUI) 5+** : Bibliothèque de composants modernes
- **React Router 6+** : Navigation côté client
- **Axios** : Requêtes HTTP vers l'API
- **SockJS + STOMP** : Communication WebSocket temps réel
- **React Query** : Gestion du cache et des états de requêtes
- **React Hook Form** : Gestion optimisée des formulaires
- **React Hot Toast** : Notifications utilisateur

### Backend (Spring Boot)
- **Spring Boot 3.2+** : Framework backend Java
- **Spring Data JPA** : Couche de persistance avec Hibernate
- **Spring Security + JWT** : Authentification et autorisation
- **Spring WebSocket + STOMP** : Communication temps réel
- **PostgreSQL** : Base de données relationnelle
- **Lombok** : Réduction du code boilerplate
- **Maven** : Gestionnaire de dépendances

---

## 📱 Fonctionnalités par Rôle

### 🛍️ Interface Client

#### 🏠 Page d'Accueil
- Hero section avec présentation de la dark kitchen
- Aperçu des catégories populaires
- Bouton d'accès rapide au menu

#### 📋 Menu & Catalogue
- **Filtrage par catégories** : Entrées, Plats, Desserts, Boissons
- **Recherche textuelle** avec auto-complétion
- **Cards produits** avec :
  - Photo haute qualité
  - Nom et description
  - Prix affiché clairement
  - Badge "Stock restant : X" ou "Rupture"
  - Bouton "Ajouter au panier" (désactivé si stock épuisé)

#### 🛒 Panier & Commande
- Récapitulatif avec possibilité de modifier les quantités
- Calcul automatique du total avec taxes
- Formulaire de livraison complet avec validation
- Paiement simulé (pour demo)

#### 📦 Suivi de Commande
- Page dédiée avec numéro de commande
- Statuts en temps réel avec timeline visuelle
- Notifications push pour chaque changement de statut

### 👨‍🍳 Interface Cuisinier

#### 🍳 Tableau de Bord Cuisine
- **File d'attente des commandes** à préparer
- **Minuteurs intégrés** pour chaque plat
- **Vue détaillée** par commande avec :
  - Liste des produits et quantités
  - Allergènes et instructions spéciales
  - Temps de préparation estimé
  - Priorité selon l'heure de commande

#### ⏱️ Gestion de la Production
- **Marquer le début** de préparation d'une commande
- **Signaler les commandes prêtes** pour livraison
- **Alerter sur les ruptures** de stock en cours de service
- **Consulter les recettes** et temps de préparation standard

### 🚚 Interface Livreur

#### 📋 Tableau de Bord Livraison
- **Liste des commandes prêtes** à livrer
- **Informations de livraison** complètes :
  - Adresse avec géolocalisation
  - Numéro de téléphone client
  - Instructions de livraison spéciales
  - Montant à encaisser (si paiement à la livraison)

#### 🗺️ Gestion des Tournées
- **Optimisation d'itinéraire** pour multiple livraisons
- **Statut en temps réel** : "En livraison" / "Livrée"
- **Signalement de problèmes** de livraison
- **Historique** des livraisons effectuées

### 👨‍💼 Interface Gestionnaire

#### 📊 Dashboard Complet
- **Vue d'ensemble opérationnelle** :
  - Commandes en cours par statut
  - Performance de l'équipe (cuisine, livraison)
  - Chiffre d'affaires temps réel
  - Alertes importantes
- **Métriques business** :
  - Commandes du jour / semaine / mois
  - Panier moyen et taux de conversion
  - Produits les plus vendus
  - Temps moyen de traitement

#### 🍕 Gestion du Catalogue
- **CRUD complet des produits** avec upload d'images
- **Gestion des catégories** et organisation du menu
- **Contrôle des prix** et promotions
- **Activation/désactivation** de produits

#### 📦 Supervision des Stocks
- **Vue d'ensemble** avec alertes de rupture
- **Ajustement manuel** des quantités
- **Configuration des seuils** d'alerte par produit
- **Historique complet** des mouvements de stock
- **Prévisions** et suggestions de réapprovisionnement

#### 🛍️ Suivi des Commandes
- **Monitoring global** de toutes les commandes
- **Intervention manuelle** sur les statuts si nécessaire
- **Gestion des problèmes** et réclamations
- **Statistiques détaillées** par période

#### 👥 Gestion des Utilisateurs
- **Création et gestion** des comptes équipe
- **Attribution des rôles** et permissions
- **Suivi de l'activité** des utilisateurs
- **Configuration** des paramètres de l'application

---

## 🗄️ Modèle de Données

### Tables Principales

#### Users (Utilisateurs)
- **id**, username, email, password_hash
- **role** (CLIENT/COOK/DELIVERY/MANAGER), is_active
- first_name, last_name, phone
- Timestamps de création et mise à jour

#### Categories (Catégories de produits)
- **id**, name, description, image_url
- display_order, is_active
- Gestion de l'ordre d'affichage

#### Products (Produits)
- **id**, name, description, price
- image_url, stock_quantity, stock_alert_threshold
- category_id (FK), is_available
- preparation_time (estimation en minutes)
- allergens (liste des allergènes)

#### Orders (Commandes)
- **id**, order_number (unique)
- client_name, client_phone, client_email, client_address
- status (PENDING/PREPARING/READY/OUT_FOR_DELIVERY/DELIVERED)
- total_amount, estimated_delivery_time
- assigned_cook_id (FK), assigned_delivery_id (FK)
- Timestamps complets (création, mise à jour, livraison)

#### Order_Items (Articles de commande)
- **id**, order_id (FK), product_id (FK)
- product_name, product_price (snapshot au moment de commande)
- quantity, total_price
- special_instructions (instructions spéciales)

#### Stock_Movements (Historique des stocks)
- **id**, product_id (FK), movement_type
- quantity_change, previous_stock, new_stock
- reason, created_by (FK users)

#### Order_Status_History (Historique des statuts)
- **id**, order_id (FK), status
- changed_by (FK users), changed_at
- notes (commentaires optionnels)

---

## 🔌 API REST Endpoints

### Authentification
- `POST /api/auth/register` - Inscription client
- `POST /api/auth/login` - Connexion (tous rôles)
- `POST /api/auth/refresh` - Renouvellement token
- `GET /api/auth/me` - Profil utilisateur

### Produits (Public)
- `GET /api/products` - Liste des produits disponibles
- `GET /api/products/{id}` - Détail d'un produit
- `GET /api/categories` - Liste des catégories
- `GET /api/categories/{id}/products` - Produits par catégorie

### Commandes

#### Client
- `POST /api/orders` - Créer une commande
- `GET /api/orders/{orderNumber}` - Suivre une commande
- `GET /api/orders/my-orders` - Mes commandes

#### Cuisinier
- `GET /api/cook/orders/pending` - Commandes à préparer
- `PUT /api/cook/orders/{id}/start` - Commencer la préparation
- `PUT /api/cook/orders/{id}/ready` - Marquer comme prête
- `POST /api/cook/stock-alert` - Signaler rupture de stock

#### Livreur
- `GET /api/delivery/orders/ready` - Commandes prêtes à livrer
- `PUT /api/delivery/orders/{id}/pickup` - Récupérer commande
- `PUT /api/delivery/orders/{id}/deliver` - Confirmer livraison
- `GET /api/delivery/my-deliveries` - Historique des livraisons

#### Gestionnaire (Admin complet)
- `GET /api/admin/orders` - Toutes les commandes
- `PUT /api/admin/orders/{id}/status` - Changer le statut
- `PUT /api/admin/orders/{id}/assign` - Assigner cuisinier/livreur
- `GET /api/admin/orders/stats` - Statistiques détaillées

### Gestion des Utilisateurs (Gestionnaire)
- `GET /api/admin/users` - Liste des utilisateurs
- `POST /api/admin/users` - Créer un utilisateur
- `PUT /api/admin/users/{id}` - Modifier un utilisateur
- `PUT /api/admin/users/{id}/role` - Changer le rôle
- `DELETE /api/admin/users/{id}` - Désactiver un utilisateur

### Gestion des Produits (Gestionnaire)
- `GET /api/admin/products` - Tous les produits
- `POST /api/admin/products` - Créer un produit
- `PUT /api/admin/products/{id}` - Modifier un produit
- `DELETE /api/admin/products/{id}` - Supprimer un produit
- `PATCH /api/admin/products/{id}/stock` - Ajuster le stock

### Dashboard (Gestionnaire)
- `GET /api/admin/dashboard` - Métriques générales
- `GET /api/admin/dashboard/charts` - Données pour graphiques
- `GET /api/admin/dashboard/team-performance` - Performance équipe

### WebSocket Endpoints
- `/ws/orders` - Mise à jour des commandes
- `/ws/stock` - Mise à jour des stocks
- `/ws/notifications` - Notifications générales

---

## 🔐 Sécurité & Authentification

### JWT Token
- Structure : sub, username, role, iat, exp
- Durée de vie configurable (24h par défaut)
- Refresh token pour renouvellement automatique

### Protection des Routes
#### Frontend
- **Routes publiques** : menu, login, suivi commande
- **Routes client** : panier, commande, historique
- **Routes cuisinier** : tableau de bord cuisine, commandes à préparer
- **Routes livreur** : commandes à livrer, historique livraisons
- **Routes gestionnaire** : administration complète
- Redirection automatique selon le rôle après connexion

#### Backend
- **Endpoints publics** : auth, products, categories
- **Endpoints client** : commandes personnelles uniquement
- **Endpoints cuisinier** : gestion production et statuts cuisine
- **Endpoints livreur** : gestion livraisons assignées
- **Endpoints gestionnaire** : accès complet administration
- **Middleware de rôles** : vérification automatique des permissions

### Validation des Données
- Validation côté client (React Hook Form)
- Validation côté serveur (Bean Validation)
- Sanitisation des entrées utilisateur
- Protection contre injection SQL

---

## 📡 Communication Temps Réel

### WebSocket Implementation
- **SockJS** pour compatibilité navigateurs
- **STOMP** pour protocole de messaging
- **Topics** par type de mise à jour
- Reconnexion automatique en cas de déconnexion

### Événements Temps Réel
- **Commandes** : nouveau statut, nouvelle commande
- **Stocks** : mise à jour quantité, alerte rupture
- **Notifications** : messages système, alertes admin

---

## 🚀 Installation & Configuration

### Prérequis Système
- **Node.js** 18+ et npm
- **Java** 17+ (OpenJDK recommandé)
- **PostgreSQL** 14+
- **Maven** 3.8+

### Configuration Base de Données
- Création de la base `dark_kitchen`
- Utilisateur dédié avec privilèges complets
- Configuration des variables d'environnement

### Variables d'Environnement
#### Backend
- Configuration datasource PostgreSQL
- Clé secrète JWT
- Configuration CORS pour frontend

#### Frontend
- URL de l'API backend
- URL WebSocket
- URL pour upload d'images

### Scripts de Lancement
- Backend : `mvn spring-boot:run`
- Frontend : `npm start`
- Database : via PostgreSQL service

---

## 🧪 Tests & Qualité

### Stratégie de Tests
#### Backend
- **Tests unitaires** : JUnit 5 + Mockito
- **Tests d'intégration** : TestContainers pour PostgreSQL
- **Tests de sécurité** : MockMvc avec authentification

#### Frontend
- **Tests unitaires** : Jest + React Testing Library
- **Tests de composants** : Rendu et interactions
- **Tests E2E** : Cypress (optionnel)

### Outils de Qualité
- **ESLint + Prettier** : Frontend
- **SonarQube** : Analyse qualité code
- **Checkstyle** : Style Java
- **Coverage** : Couverture de code

---

## 🐳 Déploiement

### Docker Configuration
- **Multi-stage build** pour optimisation
- **Docker Compose** pour orchestration complète
- **Volumes persistants** pour données PostgreSQL
- **Networks** pour isolation des services

### Environnements
- **Development** : Docker Compose local
- **Staging** : Déploiement cloud avec CI/CD
- **Production** : Clustering et load balancing

### CI/CD Pipeline
- **Build** : Tests + compilation
- **Security Scan** : Analyse vulnérabilités
- **Deploy** : Déploiement automatisé
- **Monitoring** : Alertes et métriques

---

## 📈 Monitoring & Analytics

### Métriques Backend
- **Spring Actuator** : Health checks et métriques
- **Micrometer** : Intégration avec Prometheus
- **Logs structurés** : JSON avec ELK Stack

### Analytics Frontend
- **Google Analytics** : Comportement utilisateur
- **Error Tracking** : Sentry pour monitoring erreurs
- **Performance** : Web Vitals et métriques personnalisées

### KPIs Business
- Nombre de commandes par jour/semaine
- Panier moyen et taux de conversion
- Produits les plus vendus
- Temps moyen de préparation

---

## 🔄 Évolutions Futures

### Phase 2 - Court terme (3-6 mois)
- **Notifications push** avec Firebase Cloud Messaging
- **Programme de fidélité** avec système de points
- **Codes promo et réductions** automatisées
- **Interface mobile native** avec React Native
- **Paiement en ligne** intégré (Stripe/PayPal)

### Phase 3 - Moyen terme (6-12 mois)
- **Multi-restaurants** : Support de plusieurs dark kitchens
- **Recommandations personnalisées** basées sur l'historique
- **Système de reviews et notes** clients
- **Planification de commandes** à l'avance
- **API pour partenaires** (Uber Eats, Deliveroo)

### Phase 4 - Long terme (12+ mois)
- **Intelligence artificielle** pour prédiction des stocks
- **Optimisation des livraisons** avec algorithmes de routage
- **Blockchain** pour traçabilité des ingrédients
- **IoT Integration** avec équipements de cuisine connectés
- **Analytics avancées** avec machine learning

---

## 📚 Structure des Projets

### Structure des Projets

### Frontend (React)
```
src/
├── components/          # Composants réutilisables
│   ├── common/         # Composants génériques
│   ├── client/         # Composants spécifiques client
│   ├── cook/           # Composants spécifiques cuisinier
│   ├── delivery/       # Composants spécifiques livreur
│   └── admin/          # Composants spécifiques gestionnaire
├── pages/              # Pages par rôle
│   ├── client/         # Interface client
│   ├── cook/           # Interface cuisinier
│   ├── delivery/       # Interface livreur
│   └── admin/          # Interface gestionnaire
├── hooks/              # Custom hooks React
├── services/           # Services API par rôle
├── context/            # Context API pour état global
├── utils/              # Fonctions utilitaires
└── styles/             # Styles globaux et thèmes
```

### Backend (Spring Boot)
```
src/main/java/com/darkkitchen/
├── controller/         # Contrôleurs REST par rôle
│   ├── client/         # Endpoints client
│   ├── cook/           # Endpoints cuisinier
│   ├── delivery/       # Endpoints livreur
│   └── admin/          # Endpoints gestionnaire
├── service/            # Logique métier
├── repository/         # Couche d'accès aux données
├── entity/             # Entités JPA
├── dto/                # Data Transfer Objects par rôle
├── config/             # Configuration Spring
├── security/           # Configuration sécurité et rôles
└── websocket/          # Handlers WebSocket par canal
```

---

## 🎨 Design System

### Charte Graphique
- **Couleurs principales** :
  - Primary: #FF6B35 (Orange food)
  - Secondary: #2E7D32 (Vert naturel)
  - Error: #D32F2F
  - Success: #388E3C
- **Typography** : Roboto (Material Design)
- **Espacement** : Multiple de 8px (Material Design)
- **Border radius** : 8px pour cohérence visuelle

### Guidelines UI/UX
- **Mobile-first** : Design responsive prioritaire
- **Accessibilité** : Contraste et navigation clavier
- **Performance** : Lazy loading et optimisations
- **Cohérence** : Design system Material-UI personnalisé

---

Cette documentation complète fournit tous les éléments nécessaires pour développer, déployer et maintenir l'application Dark Kitchen avec une approche professionnelle et scalable.
