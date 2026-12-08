+++
title = "Projets"
slug = "projects"
description = "Réalisations data en production, prototypes IA et projets expérimentaux - Vincent Pellerin, AI Data Engineer"
date = "2026-10-12"
lastmod = "2026-10-12"
+++

## Ce que j'ai construit

Chaque travail est décrit avec ses décisions techniques et son périmètre : ce que le
système couvre, et où il s'arrête. Les projets secondaires sont en fin de page.

### Mission client - Les Bredelers (2025)

**Contexte et contrainte.** Un groupe de musique professionnel suivait sa présence en ligne dans des tableurs alimentés à la main, avec des données dispersées entre YouTube et Meta. Le besoin n'était pas un tableau de bord de plus : il fallait une source unique, rechargeable, dont les chiffres tiennent d'un mois sur l'autre.

**Ce qui a été construit.** Ingestion des API YouTube Analytics et Meta Graph avec dlt, chargement dans BigQuery, transformation en 313 modèles dbt organisés en couches, quatre workflows CI, cinq versions de pipeline livrées au fil des demandes.

**Deux décisions assumées.** Les contrôles sont placés avant l'écriture, pas après : un chargement qui ne passe pas ses tests ne remplace pas la partition précédente. Et le modèle reste lisible par le client : une couche intermédiaire nommée en langage métier plutôt qu'en langage d'entrepôt.

**Ce que ça a produit.** Le client décide de sa programmation et de ses contenus à partir d'une source unique, sans recomposer ses chiffres à la main.

**Périmètre.** Le système couvre la chaîne marketing du groupe, de la collecte d'API à la restitution. Il s'arrête à la porte des systèmes de gestion : pas d'ERP, pas de CRM, pas de donnée soumise à contrainte réglementaire.

### Plateforme de veille emploi - jobs.vpdata.fr

**Contexte et contrainte.** Suivre le marché de l'emploi data et IA suppose d'agréger des plateformes qui n'ont ni les mêmes formats, ni les mêmes doublons, ni les mêmes règles.

**Ce qui a été construit.** Collecte quotidienne sur 14 plateformes, ingestion dlt, 225 modèles dbt en architecture medallion, stockage BigQuery et DuckDB, tableau de bord public, et un serveur MCP qui expose les données à des agents.

**Deux décisions assumées.** Le dédoublonnage est traité comme un sujet de qualité, pas de volume : une offre compte une fois, même publiée sur plusieurs plateformes. Et le système est exposé aux agents plutôt que de leur imposer un schéma propriétaire : la même donnée, avec un contrat d'accès explicite.

**Ce que ça a produit.** Une plateforme consultable publiquement, qui sert aussi de socle d'analyse interne.

**Périmètre.** La chaîne s'appuie sur GCP et sur des API externes de scoring. La souveraineté de bout en bout n'est pas au rendez-vous, et c'est écrit ici.

## Autres réalisations

- **Immo Strasbourg** : collecte d'annonces immobilières, déduplication floue, tableau de bord et alerte quotidienne, déploiement conteneurisé. Accès restreint, ce n'est pas une démonstration publique.
- **Collecte de données web - OTM Festival (2025)** : mise en place d'un système de mesure qui répond à trois questions du client : qui sont nos visiteurs, d'où viennent-ils, et le trafic augmente-t-il avec les campagnes. Matomo hébergé sur le VPS, consentement RGPD, analyse des ventes.
- **Framework agentique** : architecture à deux systèmes et méta-supervision, mémoire épisodique, serveur MCP, 1 253 tests, distribution en une commande.
- **Orchestration documentaire** : 43 000 fichiers indexés et 37 000 fiches, fournisseurs multiples, recherche lexicale et vectorielle, traitement par lots.
- **Workflow IA de bout en bout** : collecte, résumé par modèle, validation humaine, notifications, déploiement sur serveur.
- **Collecte automobile** : acquisition et transformation, 237 tests, interface en ligne de commande, intégration continue.
- **RAG local** : chaîne documentaire locale avec garde-fous anti-hallucination.
