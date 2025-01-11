# Guide utilisateur

---

## Installation

Avant d’utiliser le programme, vous devez installer les dépendances nécessaires. Pour cela, exécutez la commande suivante dans le terminal :

`npm install`

Une fois cette étape terminée, vous pouvez utiliser les commandes décrites ci-dessous.

---

## Commandes disponibles

### 1. `generate`

La commande `generate` permet de générer un fichier GIFT à partir d’une liste d’IDs de questions existantes. Elle est utile pour construire un examen ou un questionnaire à partir d’une base de données.

**Options :**
- **`--question-ids`** : Liste des IDs des questions à inclure dans le fichier généré. Cette option est obligatoire et les IDs doivent être séparés par des virgules.
- **`--output-path`** : Chemin où enregistrer le fichier généré. Si cette option n’est pas spécifiée, le fichier sera enregistré par défaut sous le nom `output.gift`.

---

### 2. `find`

La commande `find` permet de rechercher une question dans la base de données.

**Options :**
- **`--id`** : ID exact de la question à rechercher.
- **`--query`** : Mot-clé ou expression à rechercher dans le contenu des questions.

Vous devez spécifier l’une des deux options (`--id` ou `--query`). Si vous fournissez les deux, une erreur sera générée.

---

### 3. `profile`

La commande `profile` génère un profil statistique des types de questions présentes dans un fichier GIFT. Elle est utile pour analyser la composition d’un examen.

**Argument :**
- **`<id>`** : L’ID du fichier d’examen à analyser.

Le résultat affiche une répartition des types de questions, par exemple : choix multiples, vrai/faux, réponse courte, etc.

---

### 4. `visualize`

La commande `visualize` génère un graphique illustrant la répartition des types de questions.

**Options :**
- **`--id`** : Spécifie un fichier GIFT particulier pour générer le graphique.
- **`--all`** : Utilise tous les fichiers disponibles pour générer un graphique global.
- **`--output`** : Chemin pour enregistrer le graphique. Si non précisé, le graphique sera sauvegardé sous le nom `output_graph.svg`.

---

### 5. `compare`

La commande `compare` compare la composition d’un fichier GIFT avec un autre fichier ou avec l’ensemble de la base de données.

**Arguments et options :**
- **`<id>`** : L’ID du fichier principal à comparer.
- **`--all`** : Compare le fichier principal avec l’ensemble de la base.
- **`--reference-id`** : Compare le fichier principal avec un fichier spécifique.

Cette commande est utile pour évaluer la similarité entre deux examens ou entre un examen et la base globale.

---

### 6. `evaluate`

La commande `evaluate` permet d’évaluer les réponses des étudiants en fonction des questions présentes dans un fichier GIFT.

**Arguments et options :**
- **`<id>`** : L’ID du fichier GIFT contenant les questions.
- **`--answers`** : Liste des réponses des étudiants, séparées par des virgules. Pour des questions complexes, utilisez le format approprié (par exemple, pour les questions de type "Matching").

Le programme vérifie chaque réponse et renvoie un résultat indiquant si la réponse est correcte ou non.

---

### 7. `contact`

La commande `contact` permet de générer un fichier de contact au format **vCard**. Ce fichier peut être utilisé pour enregistrer des informations de contact, par exemple celles d’un enseignant.

**Options :**
- **`--name`** : Nom de la personne. Cette option est obligatoire.
- **`--email`** : Adresse email (facultative).
- **`--tel`** : Numéro de téléphone (facultatif).
- **`--output-path`** : Chemin pour enregistrer le fichier. Par défaut, le fichier sera sauvegardé sous le nom `output.vcard`.

---

## Notes générales

- Par défaut, le programme utilise le dossier `data` comme base de données pour les fichiers GIFT. Vous pouvez spécifier un autre chemin avec l’option `--data-dir-path`.


