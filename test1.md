 Étapes restantes à réaliser
ÉTAPE 1 — Vérification & test de tout ce qui est déjà créé

Démarrer le serveur avec npx nodemon app.js

Tester chaque route avec Postman ou Thunder Client

Valider que MongoDB reçoit et stocke bien les données

ÉTAPE 2 — Données de test (seed)

Créer un fichier seed.js qui insère automatiquement 4-5 produits de démonstration dans MongoDB (pommes de terre, oignons, maïs, manioc, mangues)

Utile pour la démo devant le jury

ÉTAPE 3 — Sécurité & validation renforcée

Ajouter validation du numéro de téléphone guinéen (format 6XXXXXXXX)

Sanitiser les inputs pour éviter les injections NoSQL

Ajouter un rate limiter basique

ÉTAPE 4 — Variables d'environnement propres

Nettoyer le .env (supprimer dotenvx, utiliser dotenv natif)

Ajouter PORT, NODE_ENV dans .env

ÉTAPE 5 — Documentation API

Créer un fichier API.md avec toutes les routes documentées

Exemples de requêtes/réponses pour chaque endpoint

ÉTAPE 6 — Tests finaux complets

Tester les 5 routes : GET /, GET /health, GET /api/products, POST /api/products, GET /api/products/search

Tester les cas d'erreur (champ manquant, mauvais ID, catégorie invalide)

Vérifier que le CORS fonctionne depuis le frontend React

On commence par quelle étape ? Je te conseille de commencer par l'Étape 1 pour valider ce qui est déjà en place, puis enchaîner avec le seed de données pour avoir quelque chose à montrer rapidement.


1. Lien produit ↔ utilisateur (important)
Le modèle Product n'a pas de champ owner — on ne sait pas quel utilisateur a publié quel produit. Un producteur connecté devrait voir et gérer uniquement ses propres produits.

2. Route POST /api/products non protégée
N'importe qui peut publier un produit sans être connecté. Il faut brancher le middleware protect dessus.


3. Un producteur ne peut pas modifier son produit
Il n'y a pas de PUT /api/products/:id — une fois publié, impossible de corriger le prix ou la quantité.

4. Pagination sur les listes
GET /api/products retourne tout d'un coup — si la base grossit, ça va peser.

5. Tests finaux (Étape 6 du plan)
