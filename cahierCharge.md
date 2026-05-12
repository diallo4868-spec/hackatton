CAHIER DES CHARGES
Projet : AgroLink Labé
Plateforme numérique de mise en relation entre producteurs agricoles et acheteurs
1. PRÉSENTATION DU PROJET
Nom du projet
AgroLink Labé
Type de projet

Application web de mise en relation commerciale agricole.

Contexte

La région de Labé possède une forte activité agricole. Cependant, les producteurs rencontrent plusieurs difficultés :

manque de visibilité sur leurs produits,
difficulté à trouver rapidement des acheteurs,
pertes agricoles dues aux invendus,
absence de plateforme numérique locale adaptée.

Parallèlement :

les consommateurs,
restaurants,
grossistes,
commerçants

cherchent difficilement des produits agricoles disponibles localement.

2. PROBLÉMATIQUE

Comment créer une solution numérique simple, rapide et accessible permettant de connecter directement les producteurs agricoles de Labé avec les acheteurs afin de réduire les pertes agricoles et améliorer les revenus des producteurs ?

3. OBJECTIFS DU PROJET
OBJECTIF GÉNÉRAL

Développer une plateforme web permettant aux producteurs agricoles de publier leurs produits et aux acheteurs de consulter les offres disponibles puis contacter directement les producteurs.

OBJECTIFS SPÉCIFIQUES

La plateforme devra permettre :

✅ la publication des produits agricoles,
✅ la consultation des produits disponibles,
✅ la recherche et le filtrage des produits,
✅ la prise de contact rapide avec les producteurs,
✅ l’amélioration de la visibilité des producteurs locaux.

4. UTILISATEURS CIBLES
Producteurs agricoles

Personnes souhaitant vendre leurs produits agricoles.

Acheteurs
particuliers,
restaurants,
commerçants,
grossistes.
5. PÉRIMÈTRE DU PROJET
FONCTIONNALITÉS PRINCIPALES (MVP)
MODULE 1 — PAGE D’ACCUEIL
Description

Page principale présentant :

le projet,
ses objectifs,
les actions disponibles.
Fonctionnalités

✅ affichage du logo,
✅ slogan du projet,
✅ bouton “Voir les Produits”,
✅ bouton “Publier un Produit”.

MODULE 2 — PUBLICATION DE PRODUITS
Description

Permettre à un producteur d’ajouter un produit agricole.

Informations demandées
Champ	Description
Nom du produit	Exemple : Oignons
Prix	Prix du produit
Quantité	Quantité disponible
Localisation	Ville ou quartier
Téléphone	Numéro du producteur
Catégorie	Fruits, légumes, céréales
Fonctionnalités

✅ formulaire d’ajout,
✅ validation des champs,
✅ enregistrement des données.

MODULE 3 — CONSULTATION DES PRODUITS
Description

Afficher tous les produits disponibles.

Fonctionnalités

✅ affichage sous forme de cartes,
✅ affichage du prix,
✅ affichage quantité,
✅ affichage localisation,
✅ affichage téléphone.

MODULE 4 — RECHERCHE & FILTRAGE
Description

Permettre aux utilisateurs de rechercher des produits spécifiques.

Fonctionnalités

✅ filtrage par catégorie,
✅ recherche par nom,
✅ filtrage par localisation.

MODULE 5 — CONTACT PRODUCTEUR
Description

Permettre à un acheteur de contacter directement un producteur.

Fonctionnalités

✅ bouton appel téléphonique,
✅ bouton WhatsApp.

6. ARCHITECTURE TECHNIQUE
FRONTEND
Technologies utilisées
Technologie	Rôle
React.js	Interface utilisateur
Tailwind CSS	Design responsive
Axios	Requêtes API
React Router DOM	Navigation
BACKEND
Technologies utilisées
Technologie	Rôle
Node.js	Environnement serveur
Express.js	API REST
CORS	Communication frontend/backend
BASE DE DONNÉES
Solution choisie

Fichier JSON local pour rapidité du MVP.

7. ARCHITECTURE DU SYSTÈME
Utilisateur
     ↓
Frontend React
     ↓
API Express.js
     ↓
Fichier JSON (données)
8. STRUCTURE TECHNIQUE DU PROJET
FRONTEND
frontend/
 ├── components/
 ├── pages/
 ├── services/
 ├── routes/
 └── layouts/
BACKEND
backend/
 ├── controllers/
 ├── routes/
 ├── services/
 ├── data/
 └── utils/
9. EXIGENCES FONCTIONNELLES
EXIGENCES UTILISATEURS
ID	Exigence
F1	Publier un produit
F2	Voir les produits
F3	Filtrer les produits
F4	Contacter un producteur
F5	Utiliser la plateforme sur mobile
EXIGENCES ADMINISTRATIVES
ID	Exigence
A1	Interface simple
A2	Temps de chargement rapide
A3	Application responsive
A4	API stable
10. EXIGENCES NON FONCTIONNELLES
PERFORMANCE
chargement rapide,
faible consommation de ressources.
ACCESSIBILITÉ
compatible mobile,
interface intuitive.
SÉCURITÉ
validation des données,
protection des champs obligatoires.
MAINTENABILITÉ
architecture claire,
séparation frontend/backend.
11. DESIGN & ERGONOMIE
CHARTE VISUELLE
Couleurs
Vert (agriculture),
Blanc,
Orange léger.
STYLE
moderne,
minimaliste,
responsive.
TYPOGRAPHIE
Poppins
OU
Inter.
12. API REST
ROUTES PRINCIPALES
Méthode	Route	Description
GET	/api/products	récupérer produits
POST	/api/products	ajouter produit
GET	/api/products/search	rechercher produits
FORMAT JSON PRODUIT
{
  "id": 1,
  "name": "Pommes de terre",
  "price": "150000",
  "quantity": "200kg",
  "location": "Labé",
  "phone": "620000000",
  "category": "Légumes"
}
13. SCÉNARIO D’UTILISATION
CAS 1 — PRODUCTEUR
Le producteur ouvre la plateforme.
Il clique sur “Publier Produit”.
Il remplit le formulaire.
Son produit apparaît dans la liste.
CAS 2 — ACHETEUR
L’acheteur consulte les produits.
Il filtre les produits.
Il choisit un produit.
Il contacte le producteur.
14. LIVRABLES ATTENDUS
LIVRABLE 1

Application web fonctionnelle.

LIVRABLE 2

Code source frontend/backend.

LIVRABLE 3

Présentation PowerPoint.

LIVRABLE 4

Documentation technique.

15. PLANNING DE RÉALISATION
Phase	Durée
Initialisation	30 min
Backend API	1h
Frontend UI	1h30
Tests	30 min
Présentation	30 min
16. CONTRAINTES DU PROJET
temps limité,
MVP obligatoire,
simplicité prioritaire,
démonstration stable obligatoire.
17. RISQUES IDENTIFIÉS
Risque	Solution
Manque de temps	Prioriser MVP
Bugs frontend	Tests rapides
API non fonctionnelle	Tester avec Postman
Mauvaise démo	Préparer scénario
18. PERSPECTIVES D’ÉVOLUTION

Dans une future version :

✅ géolocalisation,
✅ notifications SMS,
✅ système USSD,
✅ paiement mobile,
✅ suivi de livraison,
✅ tableau de bord agriculteurs,
✅ intelligence artificielle pour prévision des prix.

19. IMPACT ATTENDU

La plateforme permettra :

une meilleure visibilité des producteurs,
une réduction des pertes agricoles,
une amélioration des revenus,
une modernisation du commerce agricole local.