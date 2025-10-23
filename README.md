# 🌱 GreenRoots - Frontend

> Interface React/TypeScript pour une plateforme de vente d'arbres avec suivi de plantation  
> ⚠️ Projet en cours de refactoring et restructuration

**🔗 Backend API :** [greenroots-backend](https://github.com/Nexdevjnr/greenroots-backend)  
**🚀 Démo :** En cours de déploiement

---

## 📌 Description

**GreenRoots** est une plateforme de **vente d'arbres** où chaque achat contribue à la reforestation.  
Les utilisateurs peuvent acheter des arbres, suivre leurs commandes et explorer les différentes espèces disponibles.

---

## 🎯 Fonctionnalités

**✅ Implémentées**

- Landing Page avec mise en avant des arbres
- Système d'inscription et connexion (JWT)
- Catalogue d'arbres avec filtres par catégories
- Panier d'achat
- Intégration paiement Stripe
- Suivi des commandes avec carte interactive (Leaflet)
- Interface d'administration

**🚧 En cours**

- Refactoring de l'architecture
- Optimisation du code
- Amélioration UX/UI
- Déploiement production

---

## 🚀 Stack Technique

| Technologie         | Rôle                |
| ------------------- | ------------------- |
| **React 19**        | Framework frontend  |
| **TypeScript**      | Typage strict       |
| **Vite**            | Build tool          |
| **Tailwind CSS v4** | Stylisation         |
| **Zustand**         | State management    |
| **React Router v7** | Navigation          |
| **Stripe React**    | Paiements           |
| **Leaflet**         | Cartes interactives |
| **IziToast**        | Notifications       |

---

## 🛠️ Installation

```bash
npm install

# Configuration .env :
# VITE_API_URL=http://localhost:3000
# VITE_STRIPE_PUBLIC_KEY=pk_test_...

npm run dev
```

**Note :** Nécessite que le backend soit lancé localement. Car pas déployé pour le moment.

---

## 📝 Note sur l'état du projet

Ce projet frontend est fonctionnel mais en cours de restructuration pour améliorer l'organisation du code et suivre les meilleures pratiques d'architecture React/TypeScript.

---

**Léo Khatchatourian** - Développeur Full-Stack  
📧 contact.leokha@gmail.com | 🔗 [LinkedIn](https://linkedin.com/in/léo-khatchatourian)
