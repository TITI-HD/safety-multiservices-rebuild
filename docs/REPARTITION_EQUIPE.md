# Répartition officielle — équipe de 8 personnes

## P1 — Chef d'équipe, architecte logiciel et intégrateur
**Responsabilités :** architecture globale, conventions de code, découpage des modules, coordination, arbitrage technique, revue des Pull Requests, intégration et reporting à la Direction.
**Livrables :** architecture, backlog consolidé, règles Git, documentation technique, versions intégrées.

## P2 — UI/UX designer
**Responsabilités :** audit des parcours, charte graphique, design system, maquettes desktop/tablette/mobile, prototype, accessibilité et cohérence visuelle.
**Livrables :** maquettes validées, prototype et bibliothèque de composants.

## P3 — Développeur frontend institutionnel
**Responsabilités :** accueil, présentation, équipe, partenaires, pages QHSE, archivage, services, placement, actualités, événements et intégration responsive.
**Livrables :** interface publique et navigation fonctionnelle.

## P4 — Développeur backend, métier et PostgreSQL
**Responsabilités :** schéma relationnel, migrations, modèles, services métier, API, formulaires, inscriptions, notifications, validations serveur et intégrité des données.
**Livrables :** backend, migrations, API documentées et tests métier.

## P5 — Développeur full-stack administration
**Responsabilités :** tableau de bord, authentification, rôles/permissions, CRUD des pages, services, formations, articles, événements, médias et suivi des demandes.
**Livrables :** back-office sécurisé et documenté.

## P6 — Développeur Académie / LMS
**Responsabilités :** catalogue de formations, fiches, sessions, demandes d'inscription, espace apprenant, supports, vidéos, quiz, progression et certificats QR.
**Livrables :** module Académie par lots. Étudier l'intégration d'un LMS existant pour les fonctions pédagogiques avancées plutôt que de réinventer la visioconférence.

## P7 — Référent contenu, migration et SEO
**Responsabilités :** inventaire WordPress, tri des contenus, collecte des textes et médias autorisés, validation métier, magazine, ressources, métadonnées, sitemap, données structurées et redirections.
**Livrables :** inventaire de migration, contenus validés, plan SEO et tableau de correspondance des anciennes/nouvelles URLs.

## P8 — QA, DevOps et sécurité
**Responsabilités :** environnements, CI, tests fonctionnels et navigateur, responsive, contrôles de sécurité, performance, sauvegardes, restauration, déploiement et recette.
**Livrables :** pipeline, rapports de tests, registre d'anomalies, checklist sécurité et procédure de mise en production.

## Règles de collaboration
- Chaque tâche a un responsable unique et des critères d'acceptation.
- Chaque membre travaille dans une branche dédiée.
- Pull Request obligatoire vers `develop`.
- P1 valide l'architecture et l'intégration ; P8 vérifie les tests.
- Les contenus métier sont approuvés par les référents du Cabinet avant publication.
- Les décisions et changements de périmètre sont consignés dans les Issues.

## Matrice synthétique
| Domaine | Responsable | Appui |
|---|---|---|
| Architecture / Git | P1 | Tous |
| UX/UI | P2 | P1, P3, P5 |
| Site institutionnel | P3 | P2, P4 |
| Backend / PostgreSQL | P4 | P1, P5, P6 |
| Administration | P5 | P3, P4 |
| Académie / LMS | P6 | P4, P5 |
| Contenus / migration / SEO | P7 | P2, P3 |
| QA / DevOps / sécurité | P8 | Tous |
