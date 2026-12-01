# Safety Multiservices — Refonte institutionnelle

Reconstruction complète du site institutionnel du Cabinet Safety Multiservices SARL, actuellement sous WordPress. Le nouveau produit sera développé sur mesure, sans WordPress comme socle applicatif.

## Objectifs
- Présenter clairement le Cabinet, ses expertises, ses références et ses actualités.
- Structurer les services QHSE, archivage physique/numérique/audiovisuel et accompagnement.
- Publier le catalogue des formations et recevoir les demandes d'inscription.
- Préparer progressivement un espace apprenant (supports, vidéos, quiz, progression et attestations vérifiables).
- Fournir une administration sécurisée et autonome.
- Améliorer l'accessibilité, les performances, le référencement et l'expérience mobile.

## Périmètre de la V1
1. Site institutionnel responsive.
2. Pages et catalogue des services.
3. Catalogue des formations avec fiches détaillées et formulaires de demande.
4. Actualités, événements, magazine et ressources.
5. Back-office sécurisé (contenus, formations, demandes, médias, utilisateurs et rôles).
6. SEO technique, redirections depuis les anciennes URLs et mesure d'audience respectueuse de la vie privée.

Les fonctionnalités LMS avancées (quiz, suivi pédagogique, certificats QR et classes virtuelles) seront livrées après validation du périmètre pédagogique. Le projet de site de rencontre est explicitement hors périmètre.

## Stack technique proposée
- Backend : Laravel (version stable maintenue au démarrage).
- Rendu UI : Blade, Livewire, Alpine.js et Tailwind CSS.
- Base de données : PostgreSQL.
- Tests : PHPUnit ou Pest, tests navigateur sur les parcours critiques.
- CI : GitHub Actions.
- Déploiement : environnements développement, préproduction et production séparés.

Les versions exactes seront figées dans les fichiers de dépendances au démarrage. Toute décision de changement doit être documentée par le responsable technique.

## Équipe — 8 personnes
1. Chef d'équipe / architecte / intégrateur.
2. UI/UX designer.
3. Développeur frontend — site institutionnel.
4. Développeur backend — API, métier et PostgreSQL.
5. Développeur full-stack — administration et contenus.
6. Développeur — académie et espace apprenant.
7. Référent contenu, migration et SEO.
8. QA, DevOps et sécurité.

Voir [docs/REPARTITION_EQUIPE.md](docs/REPARTITION_EQUIPE.md).

## Organisation Git
- `main` : version stable, protégée et validée.
- `develop` : intégration des fonctionnalités.
- `feature/<nom-court>` : branches de travail.
- Toute contribution passe par une Pull Request vers `develop`.
- La fusion vers `main` exige validation technique et tests réussis.
- Ne jamais committer de secrets, mots de passe, jetons, clés API ou fichier `.env`.

## Démarrage
Le dépôt contient pour le moment le cadrage et les documents de projet. Le squelette Laravel sera ajouté lors de la phase de fondation, après validation de l'architecture et de l'environnement d'exécution.

## Migration WordPress
Ne pas supprimer ni modifier le site WordPress en production pendant la reconstruction. Faire un inventaire et une sauvegarde autorisée des pages, médias, URLs et métadonnées. Préparer les redirections 301 et ne basculer le domaine qu'après recette et validation de la Direction.

## Gouvernance
La Direction valide les informations officielles, les contenus métiers et la mise en production. Chaque module a un responsable principal ; le chef d'équipe valide les intégrations et le responsable QA réalise les tests.

## Licence et visibilité
Dépôt public de travail. Ne publier aucune donnée personnelle, document interne confidentiel, fichier client, contenu protégé sans autorisation ou secret opérationnel.
