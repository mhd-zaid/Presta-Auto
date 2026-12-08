# Presta-Auto

Application web de gestion et de réservation de prestations automobiles, réalisée dans le cadre d'un projet académique de Mastère à l'ESGI.

## Présentation

Presta-Auto a pour objectif de proposer un parcours de réservation de prestations automobiles, avec une application organisée autour d'un backend Symfony et d'une infrastructure conteneurisée.

## Fonctionnalités et aspects techniques

Le projet met notamment en œuvre :
- Une application backend PHP avec Symfony
- La persistance des données avec Doctrine
- L'intégration d'un parcours de paiement avec Stripe
- Un environnement de développement conteneurisé avec Docker

## Démarrage local

Prérequis : Docker et Docker Compose.

1. Démarrer les services :
   ```bash
   docker compose up
   ```
   Pour lancer les services en arrière-plan :
   ```bash
   docker compose up -d
   ```
2. Accéder à l'application : [https://localhost](https://localhost)
3. Accéder à l'interface de base de données : [https://localhost:8080](https://localhost:8080)
4. Consulter les journaux :
   ```bash
   docker compose logs -f
   ```
5. Arrêter les services :
   ```bash
   docker compose down --remove-orphans
   ```

Selon la configuration locale, le navigateur peut demander de confirmer le certificat TLS généré pour l'environnement de développement.

## Organisation du développement

- Ne pas pousser directement sur `master`
- Développer sur des branches dédiées
- Vérifier le fonctionnement de l'application avant de proposer une fusion

## À propos

Projet académique réalisé en équipe dans le cadre du Mastère à l'ESGI. Le dépôt constitue un support de présentation technique et ne correspond pas à un service actuellement hébergé en production.
