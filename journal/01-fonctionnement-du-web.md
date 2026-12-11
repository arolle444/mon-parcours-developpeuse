
# 01 - Fonctionnement du Web

## 1. Objectif de la leçon

Comprendre comment fonctionne le Web et comment les navigateurs communiquent avec les serveurs.

## 2. Les notions à apprendre

- [ ] Les navigateurs Web
- [ ] Les serveurs Web
- [ ] Les requêtes HTTP
- [ ] Les réponses HTTP
- [ ] Les URL
- [ ] Le DNS
- [ ] L'hébergement Web

## 3. Mes notes de cours

À compléter au fur et à mesure des apprentissages.

### 1. Les navigateurs Web

Un navigateur Web est un logiciel qui permet d'accéder aux sites Internet et d'afficher leurs contenus.

**Exemples :**
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- Opera

**Fonctionnement :**
1. L'utilisateur ouvre le navigateur.
2. Il saisit l'adresse d'un site Web.
3. Le navigateur envoie une demande au serveur.
4. Le serveur renvoie des informations.
5. Le navigateur affiche la page Web.

**Ce que j'ai retenu :**
Google Chrome est un navigateur Web. YouTube est un site Web.

### 2. Les requêtes et réponses HTTP

HTTP signifie HyperText Transfer Protocol.

C'est un protocole qui permet la communication entre un navigateur Web et un serveur.

**Fonctionnement :**
1. Le navigateur envoie une requête HTTP au serveur.
2. Le serveur reçoit et traite la demande.
3. Le serveur renvoie une réponse HTTP.
4. Le navigateur utilise cette réponse pour afficher le contenu demandé.

**Exemple pratique :**

En utilisant l'onglet Network de Google Chrome, j'ai observé les échanges entre mon navigateur et les serveurs de YouTube.

J'ai notamment découvert le code de statut :

- 200 OK : la demande a été traitée avec succès.

**Ce que j'ai retenu :**

Le navigateur joue le rôle du client qui demande des informations, tandis que le serveur reçoit la demande et renvoie une réponse.

### 3. Les méthodes HTTP

Les méthodes HTTP indiquent le type d'action que le navigateur souhaite effectuer auprès du serveur.

**Les deux méthodes principales étudiées :**

- GET : permet de demander et récupérer des informations.
- POST : permet d'envoyer des informations au serveur.

**Expérience pratique :**

Dans Chrome DevTools, onglet Network, j'ai observé une requête dont la méthode était GET.

**Ce que j'ai retenu :**

GET sert principalement à récupérer des données, tandis que POST sert à envoyer des données.

### 4. Les URL (Uniform Resource Locator)

Une URL est une adresse qui permet de localiser une ressource sur Internet.

**Exemple :**

https://www.youtube.com/watch?v=12345

**Les différentes parties :**

- Protocole : https
- Nom de domaine : www.youtube.com
- Chemin : /watch
- Paramètre : ?v=12345

**Ce que j'ai retenu :**

Une URL permet au navigateur de savoir où se trouve la ressource que je souhaite consulter.

**Exercice pratique :**

URL étudiée : https://www.google.com/search?q=html

- Protocole : https
- Nom de domaine : www.google.com
- Chemin : /search
- Paramètre : ?q=html

**Résultat :** J'ai appris à identifier les différentes parties d'une URL.

### 5. Le DNS (Domain Name System)

Le DNS est un système qui permet de traduire les noms de domaine en adresses IP.

Il fonctionne comme un annuaire téléphonique.

**Exemple :**

Lorsque je saisis www.youtube.com dans mon navigateur, le DNS permet de retrouver l'adresse IP associée à ce nom de domaine.

**Les étapes :**
1. Je saisis le nom de domaine.
2. Le navigateur recherche l'adresse IP correspondante.
3. Le DNS fournit l'adresse IP.
4. Le navigateur peut contacter le serveur.

**Ce que j'ai retenu :**

Le DNS facilite la navigation sur Internet en permettant d'utiliser des noms de domaine plutôt que de mémoriser des adresses IP.

**Expérience pratique avec CMD :**

Commande utilisée :

```bash
nslookup www.youtube.com
```

**Résultat observé :**

- Nom recherché : www.youtube.com
- Le DNS a retourné plusieurs adresses IPv4 et IPv6.
- La recherche a fonctionné correctement.

**Ce que j'ai appris :**

Un nom de domaine peut être associé à plusieurs adresses IP. La commande nslookup permet de consulter les informations DNS d'un domaine.

### 6. L'hébergement Web

L'hébergement Web consiste à mettre les fichiers d'un site Web sur un serveur accessible sur Internet.

**Exemple :**

Si je crée un portfolio avec HTML, CSS et JavaScript :

1. Je développe mon site sur mon ordinateur.
2. Je prépare les fichiers du site.
3. Je publie ces fichiers sur un hébergement Web.
4. Les visiteurs peuvent accéder à mon site grâce à une adresse Web.

**Ce que j'ai retenu :**

L'hébergement Web permet de rendre un site accessible aux visiteurs sur Internet.



## 4. Exercices pratiques

À compléter.

## 5. Difficultés rencontrées et solutions

À compléter.

## 6. Ce que j'ai retenu

À compléter.
