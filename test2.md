Analyse complète du Frontend
Ce qui est déjà fait (UI seulement)
Fichier	État UI	Lié au Backend
Home.jsx	✅ Complet	❌ Données statiques hardcodées
Products.jsx	✅ Complet	⚠️ Appel API mais mauvais format de réponse
ProductDetail.jsx	✅ Complet	⚠️ Appel API mais données mock
AddProduct.jsx	✅ Complet	⚠️ Appel API mais sans token JWT
Login.jsx	✅ Complet	❌ Aucun appel API réel
Dashboard.jsx	✅ Complet	❌ Mauvaise route /dashboard/stats inexistante
ProducerDashboard.jsx	✅ Complet	❌ Mauvaise route /dashboard/producer inexistante
NotFound.jsx	✅ Complet	✅ Rien à lier
Map.jsx	❓ Non lu	❓
Navbar.jsx	✅ Complet	❌ Pas de gestion auth (connecté/déconnecté)
ProductCard.jsx	✅ Complet	⚠️ Utilise id au lieu de _id MongoDB
ProductForm.jsx	✅ Complet	⚠️ Catégorie "Épices" inexistante dans le backend
FilterBar.jsx	✅ Complet	❌ Filtre local, pas connecté à l'API search
api.js	⚠️ Partiel	❌ Plusieurs problèmes critiques
Problèmes critiques dans api.js
getProducts() — retourne response.data mais le backend retourne { success, data, total, page } → les pages utilisent data directement sans extraire .data

searchProducts(query) — envoie { params: { q: query } } mais le backend attend name, category, location

getDashboardStats() — appelle /dashboard/stats qui n'existe pas → c'est /admin/stats

getProducerStats() — appelle /dashboard/producer qui n'existe pas → c'est /api/products/user/mine

Aucun intercepteur JWT — createProduct envoie sans token → 401 garanti

Pas de page Register — le lien /register dans Login.jsx mène nulle part

Pas de contexte auth — aucun état global pour savoir si l'utilisateur est connecté

Planning de réalisation
PRIORITÉ 1 — Fondation (sans ça rien ne marche)

Tâche	Fichier
Créer AuthContext — état global user + token	src/context/AuthContext.jsx
Corriger api.js — intercepteur JWT + bonnes routes + bon format	src/services/api.js
Créer ProtectedRoute — redirection si non connecté	src/routes/ProtectedRoute.jsx
Créer page Register.jsx	src/pages/Register.jsx
Brancher Login sur l'API réelle + stocker token	src/pages/Login.jsx
PRIORITÉ 2 — Pages produits (cœur du projet)

Tâche	Fichier
Corriger Products.jsx — extraire .data + pagination réelle	src/pages/Products.jsx
Corriger ProductCard.jsx — utiliser _id MongoDB	src/components/ProductCard.jsx
Corriger ProductDetail.jsx — afficher owner réel	src/pages/ProductDetail.jsx
Corriger FilterBar.jsx — appeler /api/products/search	src/components/FilterBar.jsx
Corriger ProductForm.jsx — supprimer catégorie "Épices"	src/components/ProductForm.jsx
Protéger AddProduct.jsx — envoyer token JWT	src/pages/AddProduct.jsx
PRIORITÉ 3 — Dashboards

Tâche	Fichier
Corriger ProducerDashboard.jsx — vrais produits du producteur + CRUD	src/pages/ProducerDashboard.jsx
Corriger Dashboard.jsx (admin) — brancher /api/admin/stats	src/pages/Dashboard.jsx
Protéger route /dashboard — admin seulement	src/routes/AppRoutes.jsx
PRIORITÉ 4 — Navbar + UX

Tâche	Fichier
Navbar dynamique — afficher nom user si connecté + bouton déconnexion	src/components/Navbar.jsx
Ajouter .env frontend avec VITE_API_URL	.env
Corriger Home.jsx — charger vrais produits depuis l'API	src/pages/Home.jsx
Résumé
UI : 90% fait, très bien designé

Logique métier / API : 10% fonctionnel

Projet complet : ~45%

On commence par la Priorité 1 maintenant ?