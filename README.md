# 🚗 DriveBook

**Vos trajets planifiés, vos clients fidélisés.**

## 📌 Présentation

**DriveBook** est une application Micro-SaaS destinée aux **chauffeurs VTC indépendants**. Elle permet aux clients de réserver un trajet selon les **disponibilités du chauffeur**, tout en générant automatiquement un **bon de commande au format PDF**.

L’objectif est de fournir une alternative simple, directe et professionnelle aux plateformes comme Uber, pour les chauffeurs qui gèrent leurs propres clients.

---

## 🧠 Problème identifié

Les chauffeurs VTC indépendants ne disposent pas d’un outil professionnel leur permettant :
- De recevoir des **réservations planifiées** sans passer par une plateforme tierce.
- De **gérer facilement leurs créneaux** disponibles.
- D’**émettre un bon de commande** pour leurs clients, notamment les clients professionnels.

---

## 🎯 Public cible

- **Chauffeurs VTC indépendants** travaillant avec une clientèle fidèle.
- **Petites structures** (1 à 5 chauffeurs) proposant des trajets planifiés : transferts aéroport, déplacements professionnels, mariages, etc.

---

## ✨ Fonctionnalité principale

> **Réservation en ligne avec génération automatique d’un bon de commande.**

- Les clients réservent un créneau parmi ceux disponibles sur une page personnalisée.
- Ils remplissent un formulaire de réservation avec les informations du trajet.
- Un bon de commande PDF est généré automatiquement et envoyé au client.

---

## ➕ Fonctionnalités secondaires

- Page de réservation personnalisée pour chaque chauffeur.
- Gestion des disponibilités.
- Tableau de bord des réservations.
- Historique et export CSV.
- Notifications par email/SMS (à venir).
- Statistiques simples (trajets, revenus estimés).

---

## 🧱 Stack technique

| Partie | Technologie |
|--------|-------------|
| Frontend | React.js + Tailwind CSS |
| Backend | Node.js (Express) |
| Base de données | PostgreSQL |
| Génération PDF | pdfkit / html-pdf |
| Authentification | Lien sécurisé sans création de compte (type Calendly) |
| Hébergement | Vercel (frontend), Render/Railway (backend + DB) |

---

## 🗃️ MCD (Modèle conceptuel de données)

- **Chauffeur** : id, nom, email, téléphone
- **Client** : id, nom, email, téléphone
- **Réservation** : id, date, heure, lieu_départ, lieu_arrivée, chauffeur_id, client_id
- **BonDeCommande** : id, reservation_id, montant, pdf_url, date_emission

---

## 📊 Diagramme de cas d'utilisation

**Acteurs :**
- Client
- Chauffeur

**Cas principaux :**
- Client → Consulter les disponibilités
- Client → Réserver un trajet
- Client → Recevoir bon de commande
- Chauffeur → Gérer ses créneaux
- Chauffeur → Consulter les réservations
- Chauffeur → Accéder aux bons de commande

---

## 🖍️ Charte graphique

- **Palette :**
  - Bleu nuit (`#0A2647`)
  - Blanc pur (`#FFFFFF`)
  - Gris clair (`#F5F5F5`)
  - Jaune doré (`#F4CE14`)

- **Typographies :**
  - Titres : Montserrat
  - Texte : Open Sans

- **Ambiance visuelle :**
  - Design sobre, professionnel
  - Icônes simples, style flat
  - Interface mobile-first, fluide

---

## 🔎 Zoning / wireframes (à venir)

- Page de réservation client
- Tableau de bord chauffeur
- Affichage des réservations
- Génération des bons de commande

---

## 🧪 Environnement de développement

1. Cloner le dépôt
2. Installer les dépendances `npm install`
3. Démarrer le projet :  
   - Front : `npm run dev`
   - Back : `npm run dev` (dans dossier API)
4. Accéder à l’application : `http://localhost:3000`

---

## 📅 Avancement

- [x] Définition du besoin
- [x] Élaboration du MCD
- [x] Diagramme de cas d'utilisation
- [ ] Wireframes (en cours)
- [ ] Slide de présentation
- [ ] Démo ou maquette visuelle

---

## 👤 Auteur

Projet de fin de formation - Micro-SaaS  
Développé par : Mounir Gaoui
Promo : CDA DevOps
Date : Mai 2025

