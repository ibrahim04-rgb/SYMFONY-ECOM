# 🛒 Symfony E-Commerce Platform

> Application web e-commerce développée avec **Symfony**, mettant en œuvre une architecture modulaire, la gestion des utilisateurs, un catalogue de produits et une abstraction flexible du panier d'achat.

## 📌 Présentation

**Symfony E-Commerce Platform** est un projet académique réalisé dans le cadre de mon apprentissage du développement backend avec Symfony.

L'objectif du projet est de mettre en pratique les bonnes pratiques de développement avec Symfony, notamment :

- l'organisation modulaire d'une application ;
- l'utilisation de Doctrine ORM ;
- la séparation des responsabilités ;
- la création de services métier ;
- la gestion de l'authentification et des utilisateurs ;
- la gestion d'un catalogue e-commerce ;
- l'utilisation d'interfaces et de stratégies pour rendre certaines fonctionnalités extensibles.

Une attention particulière a été portée à la conception du système de panier afin de permettre plusieurs modes de stockage et de gestion.

---

## ✨ Fonctionnalités

### 👤 Authentification & utilisateurs

- Inscription des utilisateurs
- Connexion / déconnexion
- Gestion de la sécurité
- Gestion des rôles
- Espace personnel / profil utilisateur

### 🛍️ Catalogue

- Affichage des produits
- Consultation des détails d'un produit
- Organisation des produits par catégories
- Navigation par catégorie

### 🛒 Gestion du panier

Le système de panier repose sur une abstraction permettant de supporter différentes implémentations.

L'interface `CartInterface` définit le contrat commun du panier.

Deux implémentations sont disponibles :

- `SessionCart` — gestion du panier via la session utilisateur
- `ApiCart` — gestion du panier via une API

La classe `CartHandler` permet de gérer l'implémentation utilisée.

Cette approche permet de découpler la logique métier du panier de son mécanisme de stockage.

### 🗄️ Gestion des données

- Entités Doctrine
- Repositories
- Migrations
- Fixtures
- Relations entre les différentes entités

---

# 🏗️ Architecture

Le projet suit une organisation modulaire basée sur les composants Symfony.

```text
src/
├── Cart/
│   ├── CartInterface.php
│   ├── SessionCart.php
│   ├── ApiCart.php
│   └── CartHandler.php
│
├── Controller/
│   ├── HomeController.php
│   ├── ProductController.php
│   ├── CategoryController.php
│   ├── CartController.php
│   ├── SecurityController.php
│   ├── RegistrationController.php
│   └── ProfilController.php
│
├── Entity/
│   ├── User.php
│   ├── Product.php
│   └── Category.php
│
├── Form/
│   └── RegistrationFormType.php
│
├── Service/
│   └── RegistrationService.php
│
├── Repository/
│   └── ...
│
└── DataFixtures/
    └── AppFixtures.php

templates/
└── ...

migrations/
└── ...
