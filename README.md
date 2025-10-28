# 📊 Evaluation – Architecture et Programmation Java

## 📝 Description du Projet

Ce projet contient trois applications Java développées suivant les principes de l'architecture orientée objet et des services. Chaque exercice met en œuvre une architecture en couches avec une séparation claire des responsabilités.

## 🏗️ Architecture du Projet

/Evaluation
│
├── /src
│ ├── /main/java/ma/projet/classes # Couche Métier - Entités et Relations
│ ├── /main/java/ma/projet/service # Couche Service - Logique Métier
│ ├── /main/java/ma/projet/dao # Couche Persistance - Interface DAO
│ └── /main/java/ma/projet/test # Programme de Test et Démonstration
│
├── /screens # Captures d'écran des exécutions
├── pom.xml # Configuration Maven
└── README.md # Documentation du projet


## 🎯 Exercice 1 – Gestion de Stock Informatique

### Contexte
Développement d'un système de gestion de stock pour un magasin de produits informatiques avec gestion des commandes et catégories.

### Fonctionnalités Implémentées
- ✅ Affichage des produits par catégorie
- ✅ Gestion des commandes et lignes de commande
- ✅ Recherche des produits commandés entre deux dates
- ✅ Filtrage des produits par prix (> 100 DH)

### Exemple de Sortie

Commande : 4 Date : 14 Mars 2013
Liste des produits :
Référence Prix Quantité
ES12 120 DH 7
ZR85 100 DH 14
EE85 200 DH 5


## 🎯 Exercice 2 – Gestion de Projets

### Contexte
Application de suivi du temps passé sur les projets et calcul des coûts pour un bureau d'études.

### Fonctionnalités Implémentées
- ✅ Suivi des tâches planifiées vs réalisées
- ✅ Affichage des tâches par employé
- ✅ Filtrage des tâches par prix et dates
- ✅ Calcul des coûts globaux des projets

### Exemple de Sortie

Projet : 4 Nom : Gestion de stock Date début : 14 Janvier 2013
Liste des tâches:
Num Nom Date Début Réelle Date Fin Réelle
12 Analyse 10/02/2013 20/02/2013
13 Conception 10/03/2013 15/03/2013
14 Développement 10/04/2013 25/04/2013


## 🎯 Exercice 3 – Gestion de l'État Civil

### Contexte
Système de gestion des citoyens et relations matrimoniales dans une province.

### Fonctionnalités Implémentées
- ✅ Gestion des hommes, femmes et mariages
- ✅ Suivi du nombre d'enfants par mariage
- ✅ Recherche des épouses d'un homme donné
- ✅ Détection des femmes mariées plusieurs fois
- ✅ Filtrage des hommes avec 4 femmes entre deux dates

### Exemple de Sortie

Nom : SAFI SAID
Mariages En Cours :

Femme : SALIMA RAMI Date Début : 03/09/1990 Nbr Enfants : 4

Femme : AMAL ALI Date Début : 03/09/1995 Nbr Enfants : 2

Femme : WAFA ALAOUI Date Début : 04/11/2000 Nbr Enfants : 3

Mariages échoués :

Femme : KARIMA ALAMI Date Début : 03/09/1989 Date Fin : 03/09/1990 Nbr Enfants : 0

## 🚀 Technologies Utilisées

- **Java** - Langage de programmation
- **Maven** - Gestion des dépendances
- **Architecture en couches** - Séparation des responsabilités
- **Programmation Orientée Objet** - Modélisation du domaine

## 📋 Prérequis

- Java JDK 8 ou supérieur
- Maven 3.6 ou supérieur
- IDE (IntelliJ IDEA, Eclipse, ou VS Code)


