# TP 20 — Number Book

Application Android connectée à une API REST distante pour gérer un répertoire de contacts.

---

## Description

**Number Book** est une application Android qui permet de :
- Lire les contacts enregistrés dans le téléphone
- Les afficher dans une liste avec RecyclerView
- Les synchroniser vers un serveur distant (MySQL via PHP)
- Effectuer une recherche par nom ou numéro depuis la base distante

---

## Architecture du projet

```
NumberBook/
│
├── app/src/main/
│   ├── java/com/example/numberbook/
│   │   ├── MainActivity.java        # Activité principale
│   │   ├── Contact.java             # Modèle de données
│   │   ├── ApiResponse.java         # Réponse JSON du serveur
│   │   ├── ContactApi.java          # Interface Retrofit (endpoints)
│   │   ├── RetrofitClient.java      # Configuration Retrofit (singleton)
│   │   └── ContactAdapter.java      # Adapter RecyclerView
│   │
│   ├── res/layout/
│   │   └── activity_main.xml        # Interface utilisateur
│   │
│   └── AndroidManifest.xml          # Permissions
│
└── numberbook-api/                   # Backend PHP
    ├── config/Database.php
    ├── model/Contact.php
    ├── service/ContactService.php
    └── api/
        ├── insertContact.php
        ├── getAllContacts.php
        └── searchContact.php
```

---

## Technologies utilisées

| Côté | Technologie |
|------|-------------|
| Android | Java, RecyclerView, ContentResolver |
| Réseau Android | Retrofit 2.11.0 + Gson |
| Backend | PHP 8 + PDO |
| Base de données | MySQL (base `numberbook`) |

---

## Base de données

```sql
CREATE DATABASE IF NOT EXISTS numberbook
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE numberbook;

CREATE TABLE contact (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    name       VARCHAR(150) NOT NULL,
    phone      VARCHAR(50)  NOT NULL,
    source     VARCHAR(50)  DEFAULT 'mobile',
    created_at DATETIME     DEFAULT CURRENT_TIMESTAMP
);
```

---

## API REST — Endpoints

| Méthode | URL | Description |
|---------|-----|-------------|
| `POST` | `/api/insertContact.php` | Insérer un contact |
| `GET` | `/api/getAllContacts.php` | Récupérer tous les contacts |
| `GET` | `/api/searchContact.php?keyword=ali` | Rechercher par nom ou numéro |

### Exemple de requête POST

```json
{
  "name": "Ali Benali",
  "phone": "0612345678"
}
```

### Exemple de réponse

```json
{
  "success": true,
  "message": "Contact inséré avec succès"
}
```

---

## Dépendances Gradle

```kotlin
// Retrofit
implementation(libs.retrofit)
implementation(libs.retrofit.gson)

// RecyclerView
implementation(libs.recyclerview)
```

Dans `libs.versions.toml` :

```toml
[versions]
retrofit    = "2.11.0"
recyclerview = "1.3.2"

[libraries]
retrofit      = { group = "com.squareup.retrofit2", name = "retrofit",        version.ref = "retrofit" }
retrofit-gson = { group = "com.squareup.retrofit2", name = "converter-gson",  version.ref = "retrofit" }
recyclerview  = { group = "androidx.recyclerview",  name = "recyclerview",    version.ref = "recyclerview" }
```

---

## Permissions Android

```xml
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.INTERNET" />
```

> `android:usesCleartextTraffic="true"` est requis dans le `<application>` pour autoriser les appels HTTP (non HTTPS) en local.

---

## Installation et configuration

### 1. Backend

1. Copier le dossier `numberbook-api/` dans votre répertoire `htdocs` (XAMPP) ou `www` (WAMP)
2. Importer le script SQL dans phpMyAdmin
3. Vérifier les identifiants dans `config/Database.php` :

```php
private $host     = "localhost";
private $dbName   = "numberbook";
private $username = "root";
private $password = "";
```

### 2. Application Android

1. Ouvrir le projet dans **Android Studio**
2. Dans `RetrofitClient.java`, remplacer l'IP par celle de votre machine :

```java
private static final String BASE_URL = "http://192.168.X.X/numberbook-api/api/";
```

> Pour trouver votre IP locale : `ipconfig` (Windows) ou `ifconfig` (Linux/Mac)

3. S'assurer que le téléphone/émulateur et le serveur sont sur le **même réseau Wi-Fi**
4. Lancer l'application

---

## Fonctionnement de l'application

```
Ouverture de l'app
       ↓
Clic "Charger les contacts"
       ↓
Demande permission READ_CONTACTS
       ↓
Lecture via ContentResolver → affichage dans RecyclerView
       ↓
Clic "Synchroniser" → envoi un par un via Retrofit (POST)
       ↓
Saisie d'un mot-clé + clic "Rechercher"
       ↓
Requête GET → résultats affichés dans la liste
```

---

## Tests

| Test | Action | Résultat attendu |
|------|--------|-----------------|
| Base de données | Vérifier la table `contact` dans phpMyAdmin | Table présente |
| API GET | Ouvrir `getAllContacts.php` dans le navigateur | JSON vide ou liste de contacts |
| API GET search | `searchContact.php?keyword=ali` | JSON filtré |
| API POST | Tester avec Postman (`insertContact.php`) | `"success": true` |
| Chargement | Clic "Charger les contacts" | Permission demandée, contacts affichés |
| Sync | Clic "Synchroniser" | Contacts visibles dans phpMyAdmin |
| Recherche | Saisir un nom + clic "Rechercher" | Résultats filtrés affichés |

---

## Auteur

**Houda SAS** — TP 20 - Développement Mobile Android  
Module : Applications connectées avec Retrofit et API REST
