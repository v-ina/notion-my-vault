# 한국 계좌 신고 관리자 - Korea Account Reporter

## 📋 Qu'est-ce que c'est ?

Une application web pour les résidents français d'origine coréenne qui doivent déclarer chaque année leurs comptes bancaires en Corée. Centralisez vos informations de compte, organisez vos documents PDF et générez un rapport consolidé en un clic.

## 🎯 Objectifs principaux

- **Gestion centralisée** : Regroupez tous vos comptes bancaires en Corée au même endroit
- **Organisation de documents** : Téléchargez et gérez les PDF associés à chaque compte
- **Export automatisé** : Générez un PDF consolidé prêt pour la déclaration annuelle

## ✨ Fonctionnalités (MVP)

| Fonctionnalité | Description |
|---|---|
| **Authentification** | Connexion/déconnexion sécurisée |
| **Gestion de comptes** | Créer, modifier, supprimer vos comptes |
| **Gestion de fichiers** | Télécharger et organiser les PDF par compte |
| **Export PDF** | Générez un PDF unique avec tous les comptes et documents |
| **Profil utilisateur** | Gestion du compte utilisateur |

## 📱 Pages principales

- **Accueil** : Présentation du service
- **Connexion** : Authentification utilisateur
- **Tableau de bord** : Liste de tous vos comptes avec sélection
- **Nouvelle fiche compte** : Ajouter un compte
- **Détails compte** : Modifier, supprimer, gérer les PDF
- **Profil** : Gestion du compte utilisateur

## 🛠️ Stack technologique

| Domaine | Technologies |
|---|---|
| **Framework** | Next.js 15.5.3 + React 19 |
| **Langage** | TypeScript 5 |
| **Styles** | TailwindCSS v4 + shadcn/ui |
| **Formulaires** | React Hook Form + Zod |
| **Backend** | Supabase (PostgreSQL + Auth + Storage) |
| **PDF** | pdfkit |

## 🗄️ Modèle de données

```
Users (authentification)
  └─ Accounts (comptes bancaires avec solde, dates)
      └─ Files (documents PDF par compte)
```

## 🚀 Démarrage rapide

```bash
npm install
npm run dev
# Ouvrir http://localhost:3000
```

## ✅ Critères de succès

- ✅ CRUD des comptes complet
- ✅ Upload/téléchargement de PDF
- ✅ Génération du PDF consolidé
- ✅ Design responsive
- ✅ Déploiement sur Vercel

---

**Version** : 1.0 MVP | **Durée estimée** : 4-5 semaines | **Mise à jour** : 2026-03-23
