# AgenSud

Plateforme qui met en relation les marques et les créateurs lifestyle et beauté.
La marque publie une offre, les créateurs postulent, la marque sélectionne.

Projet Ydays 2026-2027, Ynov Montpellier.

## Organisation du dépôt

| Dossier | Contenu | État |
| --- | --- | --- |
| `app/` | Application mobile : Expo, React Native, TypeScript | Initialisé |
| `api/` | API : Symfony 7.4, API Platform, MySQL | À créer (voir plus bas) |
| `compose.yaml` | Base MySQL pour le développement | Prêt |

## Prérequis

- Node.js LTS
- PHP 8.2 ou plus, avec l'extension `pdo_mysql`
- Composer et la CLI Symfony
- Docker Desktop

## Lancer l'application

```bash
cd app
npm install
npx expo start
```

Scanner ensuite le QR code avec Expo Go, sur le même Wi-Fi que l'ordinateur.

## Créer l'API (une seule fois)

Depuis la racine du dépôt :

```bash
composer create-project symfony/skeleton:"7.4.*" api
cd api
composer config --json extra.symfony.docker false
composer require api
composer require --dev symfony/maker-bundle
```

Créer ensuite le fichier `api/.env.local`, qui n'est jamais envoyé sur GitHub :

```dotenv
DATABASE_URL="mysql://agensud:agensud@127.0.0.1:3306/agensud?serverVersion=8.4.0&charset=utf8mb4"
```

## Lancer l'API

Depuis la racine du dépôt :

```bash
docker compose up -d
cd api
composer install
symfony serve
```

La documentation de l'API s'affiche sur `http://localhost:8000/api`.
