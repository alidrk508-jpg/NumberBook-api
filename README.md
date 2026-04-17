# NumberBook API

## Description

NumberBook API est une API REST simple développée en PHP pour gérer un répertoire téléphonique (carnet d'adresses). Elle permet d'ajouter, récupérer et rechercher des contacts.

## Fonctionnalités

- Ajouter un nouveau contact
- Récupérer tous les contacts
- Rechercher des contacts par nom ou numéro de téléphone

## Structure du Projet

- `api/` : Points d'entrée de l'API
  - `getAllContacts.php` : Récupère tous les contacts
  - `insertContact.php` : Ajoute un nouveau contact
  - `searchContact.php` : Recherche des contacts
- `config/` : Configuration de la base de données
- `model/` : Modèles de données
- `service/` : Logique métier

## Prérequis

- PHP 7.0 ou supérieur
- MySQL
- Serveur web (par exemple, Apache via XAMPP)

## Installation

1. Clonez ou téléchargez le projet dans le répertoire `htdocs` de XAMPP (par exemple, `C:\xampp\htdocs\numberbook-api`).

2. Créez une base de données MySQL nommée `numberbook`.

3. Créez la table `contact` avec la structure suivante :

   ```sql
   CREATE TABLE contact (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(255) NOT NULL,
       phone VARCHAR(20) NOT NULL,
       source VARCHAR(50) DEFAULT 'mobile',
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

4. Démarrez Apache et MySQL dans XAMPP.

## Utilisation

### Récupérer tous les contacts

**Endpoint :** `GET /numberbook-api/api/getAllContacts.php`

**Réponse :** Liste de tous les contacts en JSON.

### Ajouter un contact

**Endpoint :** `POST /numberbook-api/api/insertContact.php`

**Paramètres (form-data ou JSON) :**
- `name` : Nom du contact
- `phone` : Numéro de téléphone
- `source` (optionnel) : Source du contact (par défaut 'mobile')

### Rechercher des contacts

**Endpoint :** `GET /numberbook-api/api/searchContact.php?keyword={mot-clé}`

**Paramètres :**
- `keyword` : Mot-clé pour rechercher dans le nom ou le numéro

**Réponse :** Liste des contacts correspondants en JSON.

## Exemple d'utilisation

### Ajouter un contact via cURL

```bash
curl -X POST http://localhost/numberbook-api/api/insertContact.php \
  -d "name=John Doe&phone=123456789&source=work"
```

### Récupérer tous les contacts

```bash
curl http://localhost/numberbook-api/api/getAllContacts.php
```
