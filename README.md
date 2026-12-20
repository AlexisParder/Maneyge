<div align="center">

# Maneyge
**Un outil tout-en-un pour centraliser ta vie numérique, sans dépendre des géants du web.**

![Status](https://img.shields.io/badge/status-en%20développement%20actif-brightgreen)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express-TypeScript-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle%20ORM-C5F74F?logo=drizzle&logoColor=black)
![BetterAuth](https://img.shields.io/badge/BetterAuth-auth-111827)
![TailwindCSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![DaisyUI](https://img.shields.io/badge/DaisyUI-night-5A0EF8)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/licence-privé-red)

</div>

## Objectif initial
Maneyge a démarré comme un simple **outil de gestion financière personnelle** : suivre ses comptes, enregistrer ses transactions, visualiser ses budgets et recevoir des alertes en cas d'anomalie.

L'idée de base était de remplacer les tableaux Excel ou les apps bancaires limitées par quelque chose de **personnalisable, hébergeable soi-même, et sans abonnement**.

## Évolution du projet
Au fil du développement, Maneyge a grandi pour devenir bien plus qu'un simple gestionnaire de finances.

L'ambition est désormais d'en faire une **plateforme personnelle tout-en-un**, capable de remplacer les outils Google et autres services tiers qui collectent bien plus de données que nécessaire.

> **Centraliser. Contrôler. Simplifier.**

Les modules couvrent les grandes catégories du quotidien numérique, et ils sont pensés pour communiquer entre eux : une tâche peut porter un montant, une note peut contenir une tâche, un objectif d'épargne peut poser un rappel dans l'agenda.

| Module | Description |
|---|---|
| **Finances** | Comptes, transactions, budgets par catégorie, objectifs d'épargne, paiements récurrents, dépenses partagées, alertes, export PDF |
| **Agenda** | Vues Jour, Semaine, Mois et Année, calendriers multiples, invitations, partage par rôle |
| **Todo list** | My Day, tâches importantes et planifiées, listes personnelles et partagées, sous-tâches, priorités, rappels |
| **Notes** | Carnets, notes épinglées et partagées, éditeur riche, liens vers les tâches |
| **Profil** | Compte, apparence, notifications, sécurité, données et export |

## Stack technique
- **Frontend** : React + TypeScript avec Vite, React Router, TanStack Query
- **Interface** : Tailwind CSS + DaisyUI (thème night), 100% responsive (desktop et mobile)
- **Backend** : Express + TypeScript
- **Authentification** : BetterAuth (vérification email par code, 2FA TOTP, codes de secours, gestion des sessions)
- **Base de données** : PostgreSQL avec Drizzle ORM
- **Infrastructure** : monorepo `frontend/` et `backend/`, Docker
- **Typographie** : Manrope pour l'interface, JetBrains Mono pour les chiffres et les dates
- **Internationalisation** : anglais par défaut, français disponible

## État d'avancement

### Socle de l'application : terminé
- Architecture monorepo et environnement Docker
- Layouts public, marketing et protégé
- Interface principale avec header, sidebar, rail compact et drawer mobile
- Protection des routes de l'API

### Authentification : terminé
- Inscription, connexion et déconnexion
- Vérification de l'adresse email par code
- Mot de passe oublié
- Contrôle de la force du mot de passe
- Limitation du nombre de tentatives sur les routes sensibles
- Connexion avec double authentification (code TOTP ou code de secours, appareil de confiance)

### Module Profil : en cours
- [x] Stockage des préférences utilisateur
- [x] **Account** : identité (prénom, nom) et réglages régionaux (langue, devise, fuseau horaire, format de date)
- [x] **Appearance** : mode confidentialité, format de l'heure, module d'accueil, premier jour de la semaine
- [x] **Security** : changement de mot de passe, sessions actives avec révocation, activation et désactivation de la 2FA
- [x] Sélecteur de langue
- [ ] Codes de secours : affichage, codes restants et régénération
- [ ] Nouvel affichage du QR code pour ajouter un autre appareil
- [ ] Formatage des montants et des heures selon les préférences
- [ ] Redirection vers le module d'accueil choisi
- [ ] Floutage des montants en mode confidentialité
- [ ] Changement d'avatar
- [ ] **Notifications** : canaux par événement (in-app, email, push), seuils d'alerte, heures calmes, résumé hebdomadaire
- [ ] **Data & export** : rapport PDF, export CSV et JSON, archive complète, flux iCal, suppression du compte

### À venir
- **Finances** : comptes, transactions, budgets, alertes, paiements récurrents, export PDF, import de relevés bancaires (CSV, XLSX)
- **Agenda** : quatre vues, jours fériés, calendriers partagés, membres et rôles
- **Todo list** : vues intelligentes, listes partagées, sous-tâches, rappels
- **Notes** : carnets, éditeur, liens vers les tâches
- Centre de notifications
- Page d'accueil publique, politique de confidentialité et CGU
- Connexion avec Google

### Pistes pour plus tard
- Objectifs d'épargne avec projection et simulateur
- Partage des dépenses au sein d'un foyer, avec calcul des remboursements
- Revue de la semaine regroupant les cinq modules
- Recherche et actions rapides depuis n'importe quelle page (Ctrl+K)

## Licence & accès au code
> **Ce projet n'a pas vocation à être open-source pour le moment.**

## Aperçu
> *Captures d'écran à venir.*
