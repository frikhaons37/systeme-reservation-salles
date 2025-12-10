# Système de réservation de salles

Ce projet est un système complet de **réservation de salles** développé en **C** pour le backend et **React** pour le frontend.  
Il permet de gérer les salles, les réservations, la facturation, ainsi que plusieurs statistiques, avec une exposition des données via une **API REST** en JSON.

---

##  Fonctionnalités principales

- Gestion des salles (nom, capacité, tarif, équipements)
- Gestion des réservations (client, salle, dates, tarif total, statut)
- Vérification de la capacité et des conflits de réservation
- Génération automatique de **factures** (fichiers texte)
- Statistiques par salle (nombre de réservations, chiffre d’affaires)
- Serveur HTTP en C avec **Winsock** (API JSON)
- Interface frontend React moderne
- Tests des routes backend avec **Postman**

---

##  Architecture du projet

### Backend (C)
- `reservation.h`  
  → Définitions des **structures**, types et prototypes de fonctions.
  
- `reservation.c`  
  → Logique métier : gestion des salles, réservations, fichiers, factures, statistiques.
  
- `server.c`  
  → Contient le `main` du **serveur Winsock** + toutes les routes HTTP (`/salles`, `/reservations`, `/statistiques/salles`).

- `server.exe`  
  → Serveur compilé, prêt à être lancé.

### Frontend (React)
- `frontend/`  
  → Projet React (Vite) consommant l'API via `http://localhost:8081`.

---

##  Modélisation & structures de données

Dans `reservation.h`, plusieurs structures sont définies :

### 🔹 Enum `StatutReservation`
- `CONFIRMEE`, `EN_ATTENTE`, `ANNULEE`, `TERMINEE`

### 🔹 Structure `Salle`
- Tableau de salles (`Salle* salles`)
- Chaque salle contient :
  - ID, nom, capacité, tarif horaire
  - Équipements sous forme de **liste chaînée**

### 🔹 Structure `Reservation`
- Stockée en **liste chaînée**
- Contient : client, salle, dates, tarif, statut

### 🔹 Structure `DateTime`
- `jour, mois, annee, heure, minute`

### 🔹 Structure `NoeudArbre`
- Nœud d’un **arbre binaire trié par date**
- Sert pour l’affichage **chronologique**

### 🔹 Structure `SystemeReservation`
- Liste chaînée des réservations
- Tableau de salles
- Arbre binaire des réservations (tri par date)
- Compteur d'ID

 L’ordre chronologique est obtenu via un **parcours infixe** :  
**gauche → racine → droite**

---
##  Lancement du Frontend (React)
Dans le dossier `frontend`, exécuter :

```bash
npm install
# ou
npm i
et pour le lancer:
npm run dev
##  Backend – Serveur C (Winsock)

###  Prérequis backend
- Windows
- Compilateur C (MinGW ou Visual Studio)
- Bibliothèque **Winsock2**

###  Compilation (exemple MinGW)

```bash
gcc server.c reservation.c -o server.exe -lws2_32
