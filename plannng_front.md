PLANNING PROFESSIONNEL — RÉALISATION DU FRONTEND
Projet : AgroLink Labé
Durée estimée : 2h à 2h30
Stack :
React.js
Vite
Tailwind CSS
Axios
React Router DOM
OBJECTIF DU FRONTEND

Créer une interface :

moderne,
rapide,
mobile,
simple à utiliser,
démontrable facilement devant le jury.
VISION UI/UX

Le frontend doit donner l’impression :
✅ d’une vraie startup
✅ d’une plateforme agricole moderne
✅ d’un produit utilisable immédiatement

ARCHITECTURE FRONTEND
frontend/
│
├── src/
│
├── assets/
│
├── components/
│   ├── Navbar.jsx
│   ├── HeroSection.jsx
│   ├── ProductCard.jsx
│   ├── ProductForm.jsx
│   ├── FilterBar.jsx
│   ├── Footer.jsx
│
├── pages/
│   ├── Home.jsx
│   ├── Products.jsx
│   ├── AddProduct.jsx
│   ├── NotFound.jsx
│
├── services/
│   └── api.js
│
├── layouts/
│   └── MainLayout.jsx
│
├── routes/
│   └── AppRoutes.jsx
│
├── App.jsx
└── main.jsx
PHASE 1 — INITIALISATION DU FRONTEND (20 MIN)
OBJECTIF

Préparer tout l’environnement React.

ÉTAPE 1 — Création projet
npm create vite@latest frontend

Choisir :

React
JavaScript
ÉTAPE 2 — Installation dépendances
cd frontend

npm install
npm install react-router-dom axios
npm install -D tailwindcss postcss autoprefixer
ÉTAPE 3 — Configuration Tailwind

Initialiser :

npx tailwindcss init -p
ÉTAPE 4 — Structure dossiers

Créer :

components
pages
services
layouts
routes
LIVRABLE PHASE 1

✅ React installé
✅ Tailwind configuré
✅ Architecture prête

PHASE 2 — CONFIGURATION GLOBALE (20 MIN)
OBJECTIF

Préparer la navigation et les services.

ROUTING
FICHIER :
AppRoutes.jsx
ROUTES À CRÉER
Route	Page
/	Accueil
/products	Produits
/add-product	Ajouter Produit
*	404
SERVICE API
FICHIER :
api.js
CONFIGURATION AXIOS

Créer :

baseURL
méthodes GET
méthodes POST
LAYOUT PRINCIPAL
FICHIER :
MainLayout.jsx

Contient :

Navbar
Footer
Outlet
LIVRABLE PHASE 2

✅ Navigation fonctionnelle
✅ API connectée
✅ Structure globale prête

PHASE 3 — INTERFACE ACCUEIL (25 MIN)
OBJECTIF

Créer une page d’accueil professionnelle.

SECTION HERO
Contenu
Titre

“Connectons les producteurs de Labé aux acheteurs”

Sous-titre

“Une plateforme numérique moderne pour réduire les pertes agricoles.”

Boutons
Voir Produits
Publier Produit
DESIGN CONSEILLÉ
Couleurs
Vert
Blanc
Orange léger
ÉLÉMENTS VISUELS

Ajouter :

image agriculture
icônes
statistiques simples
COMPOSANTS À CRÉER
Composant	Rôle
Navbar	navigation
HeroSection	bannière
Footer	bas de page
LIVRABLE PHASE 3

✅ Accueil professionnel
✅ Navigation fluide
✅ Bonne première impression

PHASE 4 — PAGE PRODUITS (35 MIN)
OBJECTIF

Afficher les produits du backend.

FICHIER :
Products.jsx
FONCTIONNALITÉS
Charger les produits

Avec Axios :

GET /api/products
AFFICHAGE

Créer :

ProductCard.jsx
CONTENU CARTE

Afficher :

nom produit
prix
quantité
localisation
téléphone
BOUTONS
WhatsApp

Lien :

https://wa.me/numero
Appeler

Lien :

tel:620000000
RESPONSIVE DESIGN

Important :

mobile
tablette
desktop
AJOUT FILTRAGE

Créer :

FilterBar.jsx
FILTRES
catégorie
localisation
recherche nom
LIVRABLE PHASE 4

✅ Produits visibles
✅ Cartes modernes
✅ API connectée

PHASE 5 — PAGE AJOUT PRODUIT (35 MIN)
OBJECTIF

Créer le formulaire publication.

FICHIER :
AddProduct.jsx
FORMULAIRE
Champs
Champ	Type
Nom produit	text
Prix	number
Quantité	text
Localisation	text
Téléphone	tel
Catégorie	select
VALIDATION

Vérifier :

champs obligatoires
téléphone valide
prix valide
ENVOI DONNÉES

Axios :

POST /api/products
UX IMPORTANT

Après ajout :

afficher message succès
redirection vers produits
BONUS UX

Ajouter :

loading
bouton désactivé pendant envoi
LIVRABLE PHASE 5

✅ Ajout produit fonctionnel
✅ Formulaire propre
✅ Validation active

PHASE 6 — DESIGN & EXPÉRIENCE UTILISATEUR (25 MIN)
OBJECTIF

Rendre le frontend professionnel.

AMÉLIORATIONS
Navbar

Ajouter :

logo
menu responsive
Animations légères

Utiliser :

hover
transition
Uniformisation UI

Vérifier :

espacements
couleurs
tailles textes
RESPONSIVE

Tester :

téléphone
desktop
BONNES PRATIQUES UI
Cartes produits
ombre légère
coins arrondis
boutons visibles
Typographie

Utiliser :

Poppins
OU
Inter
LIVRABLE PHASE 6

✅ UI moderne
✅ Responsive
✅ Application agréable

PHASE 7 — TESTS FRONTEND (20 MIN)
OBJECTIF

Éviter bugs pendant la démo.

TESTS À FAIRE
Fonction	Résultat attendu
Navigation	OK
Chargement produits	OK
Ajout produit	OK
WhatsApp	OK
Responsive	OK
TESTER AUSSI
Cas erreurs

Exemple :

backend arrêté
formulaire vide
AJOUT MESSAGES
Succès
Produit ajouté avec succès
Erreur
Erreur lors de l’ajout
LIVRABLE PHASE 7

✅ Frontend stable
✅ Démo sécurisée
✅ Bugs minimisés

PHASE 8 — FINALISATION VISUELLE (OPTIONNEL)
SI TEMPS DISPONIBLE

Ajouter :

LOADER

Pendant chargement produits.

EMPTY STATE

Si aucun produit :

Aucun produit disponible
BADGES

Exemple :

Légumes
Céréales
Fruits
PETITES STATISTIQUES

Exemple :

Nombre produits
Nombre producteurs
PLANNING TEMPOREL FINAL
Phase	Durée
Initialisation	20 min
Configuration globale	20 min
Accueil	25 min
Produits	35 min
Ajout produit	35 min
UI/UX	25 min
Tests	20 min
RÉSULTAT FINAL ATTENDU

À la fin vous devez avoir :

✅ Interface moderne
✅ Frontend responsive
✅ Communication API stable
✅ UX propre
✅ Démonstration fluide