# BelgianProd

Application web de gestion de films belges, réalisée avec **Symfony 7.4** (PHP 8.2).

**Auteure :** Hafsa Lamtalssi
Projet réalisé dans le cadre d'un cours à l'EPFC.

## Fonctionnalités

- CRUD complet des **films**, **acteurs** et **catégories** (Doctrine ORM)
- **Authentification** (connexion / déconnexion) avec rôles `ROLE_USER` et `ROLE_ADMIN`
- **Moteur de recherche** de films par mot-clé
- Formulaires Symfony (Form component)
- Fixtures pour avoir des données de test

## Installation

```bash
git clone <url-du-repo>
cd belgianprod2026
php composer.phar install
# configurer DATABASE_URL dans .env.local
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load
symfony server:start   # ou : php -S localhost:8000 -t public
```

Comptes de test (fixtures) : `bob` / `epfc` (admin), `lydia` / `epfc` (utilisateur).
