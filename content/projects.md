+++
title = "Projets"
slug = "projects"
description = "Réalisations data en production, prototypes IA et projets expérimentaux - Vincent Pellerin, AI Data Engineer"
date = "2026-10-12"
lastmod = "2026-10-12"
+++

## Ce que j'ai construit

Chaque travail est decrit avec ses decisions techniques et son perimetre : ce que le
systeme couvre, et ou il s'arrete. Les projets secondaires sont en fin de page.

### Mission client - Les Bredelers (2025)

**Contexte et contrainte.** Un groupe de musique professionnel suivait sa presence en ligne dans des tableurs alimentes a la main, avec des donnees dispersees entre YouTube et Meta. Le besoin n'etait pas un tableau de bord de plus : il fallait une source unique, rechargeable, dont les chiffres tiennent d'un mois sur l'autre.

**Ce qui a ete construit.** Ingestion des API YouTube Analytics et Meta Graph avec dlt, chargement dans BigQuery, transformation en 313 modeles dbt organises en couches, quatre workflows CI, cinq versions de pipeline livrees au fil des demandes.

**Deux decisions assumees.** Les controles sont places avant l'ecriture, pas apres : un chargement qui ne passe pas ses tests ne remplace pas la partition precedente. Et le modele reste lisible par le client : une couche intermediaire nommee en langage metier plutot qu'en langage d'entrepot.

**Ce que ca a produit.** Le client decide de sa programmation et de ses contenus a partir d'une source unique, sans recomposer ses chiffres a la main.

**Perimetre.** Le systeme couvre la chaine marketing du groupe, de la collecte d'API a la restitution. Il s'arrete a la porte des systemes de gestion : pas d'ERP, pas de CRM, pas de donnee soumise a contrainte reglementaire.

### Plateforme de veille emploi - jobs.vpdata.fr

**Contexte et contrainte.** Suivre le marche de l'emploi data et IA suppose d'agreger des plateformes qui n'ont ni les memes formats, ni les memes doublons, ni les memes regles.

**Ce qui a ete construit.** Collecte quotidienne sur 14 plateformes, ingestion dlt, 225 modeles dbt en architecture medallion, stockage BigQuery et DuckDB, tableau de bord public, et un serveur MCP qui expose les donnees a des agents.

**Deux decisions assumees.** Le dedoublonnage est traite comme un sujet de qualite, pas de volume : une offre compte une fois, meme publiee sur plusieurs plateformes. Et le systeme est expose aux agents plutot que de leur imposer un schema proprietaire : la meme donnee, avec un contrat d'acces explicite.

**Ce que ca a produit.** Une plateforme consultable publiquement, qui sert aussi de socle d'analyse interne.

**Perimetre.** La chaine s'appuie sur GCP et sur des API externes de scoring. La souverainete de bout en bout n'est pas au rendez-vous, et c'est ecrit ici.

## Autres realisations

- **Immo Strasbourg** : collecte d'annonces immobilieres, deduplication floue, tableau de bord et alerte quotidienne, deploiement conteneurise. Acces restreint, ce n'est pas une demonstration publique.
- **Collecte de donnees web - OTM Festival (2025)** : mise en place d'un systeme de mesure qui repond a trois questions du client : qui sont nos visiteurs, d'ou viennent-ils, et le trafic augmente-t-il avec les campagnes. Matomo heberge sur le VPS, consentement RGPD, analyse des ventes.
- **Framework agentique** : architecture a deux systemes et meta-supervision, memoire episodique, serveur MCP, 1 253 tests, distribution en une commande.
- **Orchestration documentaire** : 43 000 fichiers indexes et 37 000 fiches, fournisseurs multiples, recherche lexicale et vectorielle, traitement par lots.
- **Workflow IA de bout en bout** : collecte, resume par modele, validation humaine, notifications, deploiement sur serveur.
- **Collecte automobile** : acquisition et transformation, 237 tests, interface en ligne de commande, integration continue.
- **RAG local** : chaine documentaire locale avec garde-fous anti-hallucination.
