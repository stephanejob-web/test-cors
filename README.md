# Projet Fullstack : Proxy Vite vs CORS

Ce projet démontre comment connecter un frontend React (Vite) à un backend Express en utilisant le système de **Proxy** de Vite plutôt que d'activer **CORS** sur le backend.

## Pourquoi ne pas utiliser CORS ?

L'utilisation d'un proxy présente plusieurs avantages par rapport à l'activation du CORS :

1.  **Sécurité** : Le backend n'a pas besoin d'ouvrir ses portes à d'autres origines. Il reste "fermé" aux requêtes directes du navigateur.
2.  **Même Origine (Same-Origin)** : Le navigateur pense que le frontend et le backend sont sur le même domaine.
3.  **Simplicité des Cookies** : Les cookies de session sont gérés automatiquement sans configuration complexe.
4.  **Performance** : Pas de requête de "Preflight" (OPTIONS) envoyée par le navigateur avant les requêtes POST ou complexes.
5.  **Réalisme** : En production, les deux seront souvent derrière un même domaine (via Nginx). Le proxy simule ce comportement.

## Configuration

### 1. Vite Proxy (`frontend/vite.config.js`)
Toutes les requêtes commençant par `/api` sont redirigées vers le backend.

```javascript
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:3000',
      changeOrigin: true,
      rewrite: (path) => path.replace(/^\/api/, ''),
    },
  },
}
```

### 2. Backend sans CORS (`backend/index.js`)
Aucune configuration CORS n'est nécessaire. Le backend reçoit les requêtes comme si elles venaient du même serveur.

```javascript
const express = require('express');
const app = express();
// Pas de app.use(cors()) ici !
```

### 3. Frontend Fetch (`frontend/src/App.jsx`)
On utilise une URL relative qui passe par le proxy.

```javascript
useEffect(() => {
  fetch('/api/') // Redirigé vers http://localhost:3000/ par Vite
    .then(res => res.json())
    .then(data => setUsers(data));
}, []);
```

## Lancement

1.  **Backend** : `node backend/index.js` (Port 3000)
2.  **Frontend** : `npm run dev` (Port 5173)
