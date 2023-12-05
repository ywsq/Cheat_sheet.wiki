# Cahier des charges - Logiciel de gestion de factures automatisée
Demande de Monsieur Ossama Amare - 05/12/2023
## Présentation du Client
Ossama Amare, gérant d'une société spécialisée dans l'agriculture, Ossama Amare est un indépendant, expert dans le domaine agricole. Sa société propose divers services et produits dans le secteur agricole.

## Présentation du Projet
Ossama Amare souhaite simplifier et automatiser le processus de traitement des factures au sein de sa société agricole, du fait de la diversité des sources d'émission de factures. L'objectif est de centraliser la gestion des factures à travers une interface unique.

## Objectif du Client
Automatiser le traitement des factures afin de gagner du temps et permettre à Ossama Amare de se consacrer davantage à la gestion globale de sa société agricole, tout en augmentant son efficacité financière.

## Valeur ajoutée
Le logiciel apporte une valeur ajoutée en optimisant les processus et en lui permettant de consacrer plus de temps aux aspects stratégiques de la gestion de sa société agricole.

## Intervenants
Client: Ossama Amare

Prestataire: ASSAY SPRL, représenté par Yassa Wasiq, développeur au sein de l'équipe 2T.

## Cible / Utilisateurs
Le produit est destiné à l'usage exclusif d'Ossama Amare, en tant que gérant de la société agricole.

## Demandes Fonctionnelles
Gestion des factures: l'utilisateur doit pouvoir ajouter, supprimer et modifier une facture.

Importation et modification: l'utilisateur doit pouvoir importer et modifier la liste des factures.

Tests automatisés: Chaque facture doit être soumise à différents tests automatisés, incluant la validation de son état, de sa conformité et de la fiabilité de l'émetteur.

Examen des factures: possibilité d'examiner une facture spécifique avec un historique des tests.

Tri des factures: tri des factures en fonction de leur statut (Payée/En attente/À valider/En retard).

Gestion des paiements: définition d'une date de paiement ultérieure à la réception de la facture pour éviter les paiements immédiats.

Sauvegarde des factures: mise en place d'un système de sauvegarde des factures.

Validation manuelle: validation manuelle des factures dépassant un montant défini par l'utilisateur.

## Contraintes
Le développement doit être effectué en Python.

Le code source doit respecter les meilleures pratiques et être livré avec une documentation complète.

Le programme doit être intégrable au système déjà en place au sein de la société agricole.

## Charte Graphique / Ergonomie
Ossama Amare n'a pas de préférences spécifiques en matière de charte graphique, mais il souhaite une interface utilisateur simple et efficace. Une interface graphique est privilégiée, mais une interface en ligne de commande pourrait être envisagée.

## Enveloppe Budgétaire
Un budget de 7000 euros est convenu, correspondant à 80 heures de développement à 87,50 euros/h TTC. Le suivi de l'avancement permettra d'ajuster le périmètre du produit en fonction des besoins.

## Prototype / MVP
Le minimum viable product consistera en une interface simplifiée où toutes les factures sont centralisées. L'interface permettant de traiter manuellement une liste de factures avec des détails de base tels que le numéro de facture, la date d'émission, le montant.

## Planification
Le projet s'étend sur 3 mois, avec des retours client toutes les 3 semaines. Des démonstrations régulières seront effectuées pour ajuster les demandes en fonction de l'avancement.


### Semaine 1: Définition des bases du projet

Rédaction du cahier des charges.

Définition de l'architecture globale du logiciel.

Récupération de la liste des fournisseurs


### Semaine 2-3: Conception du MVP et démo au client

Conception des fonctionnalités du MVP.

Création d'une interface graphique simplifiée.

Présentation d'une démo au client.


### Semaine 4-6: Ajustements et conception de la base de données

Ajustements en fonction des retours client.

Création de la base de données sur base des coordonnées des fournisseurs.

Retour avec le client


### Semaine 7-9: Conception de l'interface graphique et des fonctionnalités

Conception détaillée de l'interface graphique et des fonctionnalités.

Intégration des fonctionnalités de facturation.

Retour avec le client


### Semaine 10-12: Finalisation et livraison

Correction des bugs et des problèmes identifiés.

Préparation de la documentation utilisateur.

Livraison de la version finale au client.