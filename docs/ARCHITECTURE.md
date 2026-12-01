# Architecture et décisions techniques

## Principe
Application web modulaire monolithique, maintenable et déployable simplement. Pas de WordPress comme CMS ou runtime du nouveau site.

## Couches
1. Présentation : Blade + Livewire + Alpine.js + Tailwind CSS.
2. Application : contrôleurs minces, Form Requests, services métier, policies et événements.
3. Domaine : modules séparés (contenus, services, formations, inscriptions, demandes, ressources, utilisateurs).
4. Persistance : PostgreSQL, migrations versionnées, contraintes et index.
5. Fichiers : stockage privé par défaut pour les documents non publics ; stockage public uniquement pour les médias validés.
6. Intégrations : e-mail, WhatsApp Business, outil de visioconférence/LMS selon validation.

## Modules envisagés
- Institution : pages, équipe, partenaires, références.
- Services : catégories, prestations, demandes.
- Formation : catalogue, sessions, inscriptions.
- Publication : actualités, événements, magazine, ressources.
- Administration : utilisateurs, rôles, permissions, journal d'audit.
- Apprentissage (lot ultérieur) : cours, leçons, ressources, quiz, progression, attestations et vérification QR.

## Sécurité minimale
- Validation côté serveur systématique.
- Authentification robuste, MFA pour les administrateurs si possible.
- Autorisation par rôle et permission (deny by default).
- Protection CSRF, XSS, injections, téléversements malveillants et abus de formulaires.
- Limitation de débit et anti-spam.
- Journalisation des opérations sensibles sans secrets.
- Secrets uniquement dans variables d'environnement / gestionnaire de secrets.
- Sauvegardes chiffrées et test de restauration.

## Migration WordPress
- Sauvegarde complète autorisée avant toute intervention.
- Inventaire des pages, articles, médias, pièces jointes, métadonnées et URLs.
- Déduplication et validation éditoriale.
- Import contrôlé des contenus utiles.
- Tableau de correspondance URL ancienne → URL nouvelle.
- Redirections 301 vérifiées.
- Conservation du site actuel jusqu'à la recette et la bascule.

## Points à confirmer avec la Direction
- Hébergement, versions PHP/PostgreSQL et accès autorisés.
- Responsable des contenus officiels.
- Politique de conservation des demandes et données personnelles.
- Périmètre exact du catalogue 2027.
- Choix LMS / visioconférence et niveau de fonctionnalités requis.
