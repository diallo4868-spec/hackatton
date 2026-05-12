PLANNING PROFESSIONNEL — RÉALISATION DU BACKEND
Projet : AgroLink Labé
Durée estimée : 1h30 à 2h maximum
Stack :
Node.js
Express.js
JSON local (rapide pour hackathon)
OBJECTIF DU BACKEND

Le backend doit permettre :

✅ Ajouter un produit
✅ Récupérer tous les produits
✅ Filtrer les produits
✅ Préparer une architecture professionnelle
✅ Fournir une API propre au frontend React

ARCHITECTURE BACKEND
backend/
│
├── src/
│   ├── controllers/
│   │    └── productController.js
│   │
│   ├── routes/
│   │    └── productRoutes.js
│   │
│   ├── services/
│   │    └── productService.js
│   │
│   ├── data/
│   │    └── products.json
│   │
│   ├── utils/
│   │    └── generateId.js
│   │
│   └── app.js
│
├── package.json
└── server.js
STRUCTURE PROFESSIONNELLE

Même pour un hackathon, une bonne architecture impressionne le jury.

RÔLES DES DOSSIERS
Dossier	Rôle
controllers	logique des requêtes
routes	routes API
services	gestion des données
data	stockage JSON
utils	fonctions utilitaires
PHASE 1 — INITIALISATION (15 MIN)
OBJECTIF

Préparer l’environnement backend.

ÉTAPE 1 — Création projet
mkdir backend
cd backend
npm init -y
ÉTAPE 2 — Installation dépendances
npm install express cors nodemon fs-extra
ÉTAPE 3 — Configuration package.json

Ajouter :

"scripts": {
  "dev": "nodemon server.js"
}
ÉTAPE 4 — Création structure dossiers

Créer :

src/
controllers/
routes/
services/
data/
utils/
LIVRABLE PHASE 1

✅ Projet initialisé
✅ Dépendances installées
✅ Structure backend prête

PHASE 2 — CONFIGURATION SERVEUR (15 MIN)
OBJECTIF

Créer le serveur Express.

FICHIER : server.js
Responsabilités
démarrer serveur
charger app Express
FICHIER : app.js
Configuration :
express.json()
cors()
routes
PORT CONSEILLÉ
5000
TEST À FAIRE

Dans navigateur :

http://localhost:5000

Réponse :

{
  "message": "API AgroLink active"
}
LIVRABLE PHASE 2

✅ Serveur fonctionnel
✅ API accessible

PHASE 3 — MODÈLE PRODUIT (10 MIN)
OBJECTIF

Définir la structure des produits.

FORMAT PRODUIT
{
  "id": 1,
  "name": "Pommes de terre",
  "price": "150000",
  "quantity": "200kg",
  "location": "Labé",
  "phone": "620000000",
  "category": "Légumes",
  "createdAt": "2026-05-12"
}
FICHIER
products.json
AJOUTER DONNÉES TEST

Ajouter :

pommes de terre
oignons
manioc
maïs
LIVRABLE PHASE 3

✅ Base JSON prête
✅ Données test disponibles

PHASE 4 — SERVICE PRODUITS (20 MIN)
OBJECTIF

Centraliser la gestion des données.

FICHIER
productService.js
FONCTIONS À CRÉER
Fonction	Rôle
getAllProducts	récupérer produits
addProduct	ajouter produit
filterProducts	filtrage
getProductById	détails produit
RESPONSABILITÉS

Le service :

lit le JSON,
ajoute données,
sauvegarde données.
BONNE PRATIQUE

Toute logique data doit être ici.

Pas dans les routes.

LIVRABLE PHASE 4

✅ Service propre
✅ Gestion données centralisée

PHASE 5 — CONTROLLERS (15 MIN)
OBJECTIF

Gérer les requêtes HTTP.

FICHIER
productController.js
MÉTHODES À CRÉER
Méthode	Route
getProducts	GET /api/products
createProduct	POST /api/products
searchProducts	GET /api/products/search
RESPONSABILITÉS

Le controller :

reçoit requête,
appelle service,
renvoie réponse JSON.
EXEMPLE DE FLUX
Frontend
   ↓
Route
   ↓
Controller
   ↓
Service
   ↓
JSON Database
LIVRABLE PHASE 5

✅ Controllers fonctionnels
✅ Réponses JSON propres

PHASE 6 — ROUTES API (15 MIN)
OBJECTIF

Créer les endpoints.

FICHIER
productRoutes.js
ROUTES À CRÉER
1. Récupérer produits
GET /api/products
2. Ajouter produit
POST /api/products
3. Filtrer produits
GET /api/products/search

Exemple :

/api/products/search?category=Legumes
BONUS
Route santé API
GET /health

Réponse :

{
  "status": "OK"
}
LIVRABLE PHASE 6

✅ API REST complète
✅ Endpoints opérationnels

PHASE 7 — VALIDATION & TESTS (20 MIN)
OBJECTIF

Tester complètement l’API.

OUTILS
Postman
Thunder Client
TESTS OBLIGATOIRES
Test	Résultat attendu
GET produits	liste complète
POST produit	ajout réussi
Recherche	filtrage correct
Erreur données	message erreur
VALIDATIONS IMPORTANTES

Vérifier :

nom obligatoire
téléphone obligatoire
prix obligatoire
EXEMPLE RÉPONSE ERREUR
{
  "success": false,
  "message": "Le nom du produit est obligatoire"
}
LIVRABLE PHASE 7

✅ Backend stable
✅ Tests validés
✅ API prête frontend

PHASE 8 — OPTIMISATION RAPIDE (OPTIONNEL)
SI TEMPS DISPONIBLE

Ajouter :

Middleware Logger

Afficher :

GET /api/products
Gestion erreurs globale

Créer :

middlewares/errorHandler.js
Timestamp automatique

Ajouter :

createdAt
PLAN TEMPOREL FINAL
Phase	Durée
Initialisation	15 min
Serveur Express	15 min
Modèle Produit	10 min
Services	20 min
Controllers	15 min
Routes	15 min
Tests	20 min
RÉSULTAT FINAL ATTENDU

À la fin vous devez avoir :

✅ API REST fonctionnelle
✅ Architecture propre
✅ Backend stable
✅ Données manipulables
✅ Projet démontrable rapidement

CE QUE LE JURY VA APPRÉCIER

Même si simple :

✅ structure professionnelle
✅ séparation logique
✅ API claire
✅ organisation propre
✅ rapidité d’exécution