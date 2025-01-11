## Organisation du programme

Le projet est divisé en trois fichiers principaux, chacun ayant une fonction bien définie. Cette organisation modulaire facilite la maintenance et l’ajout de nouvelles fonctionnalités.

### 1. `parser.cjs`
Ce fichier contient la classe **`GiftParser`**, qui gère les fichiers GIFT, un format utilisé pour les questionnaires.  
Les principales fonctionnalités incluent :
- Analyse et extraction des questions.
- Recherche de questions par ID ou mot-clé.
- Validation des réponses en fonction du type de question.

### 2. `vcard.cjs`
Ce fichier implémente la classe **`VCard`**, utilisée pour créer des fichiers de contact au format **vCard (Version 4.0)**.  
Il permet de générer des fichiers `.vcard` à partir d’informations comme un nom, une adresse email ou un numéro de téléphone.

### 3. `main.cjs`
C’est le programme principal qui orchestre l’utilisation des classes **`GiftParser`** et **`VCard`** via une interface en ligne de commande (avec la bibliothèque **`@caporal/core`**).  
Les fonctionnalités proposées incluent :
- Gestion des fichiers GIFT (recherche, génération, statistiques, validation, etc.).
- Création de fiches de contact pour les enseignants.
