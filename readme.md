# Architecture logicielle & Design pattern


## Architecture physique
Organisation des différents éléments du projet.

### Serveur / Client (Léger)
- **Description** : \
L'utilisateur accede à l'application via un client léger (Exemple: Page Web) qui communique avec un serveur (Exemple: PHP). Le serveur traite toutes les requêtes / réponses.
- **Avantage** : \
Le traitement des données est centralisé, securité des données du coté "backend"
- **Inconvénients** : \
Dépendance forte au serveur. Le code du serveur peut devenir "volumineux".

### Serveur / Client (Semi-léger - Application SPA)
- **Description** : \
Variante de l'architecture "Serveur / Client" historique.  
Dans celle-ci, l'application client (Angular, React, Svelte, ...) a plus de responsabilité (Exemple : gestion des pages).
- **Avantage** : \
Par rapport à la structure classique, traitement plus léger (Réponse en JSON).
- **Inconvénients** : \
Faille possible coté front, si le backend ne revalide pas les données.  

### Serveur / Client (Isomorphique - Application SPA & Hydratation)
- **Description** : \
Variante de l'architecture "Serveur / Client" semi-léger.  
Celle-ci a pour but de résoudre les problemes suivants :  \
→ Les applications client (Angular, React, VueJS, ...) trop lourd.  \
→ Le référencement de l'application.  
Les framework "Isomorphique" sont fullstack et permettrent de codé le back et le front.
\
\
Exemple basique du fonctionnement :  
![Schema Isomorphique](/ressources/schema_isomorphique_base.png) \
[Livre sur l'isomorphique](https://helda-test-22.hulib.helsinki.fi/server/api/core/bitstreams/d5b170ee-076f-4a79-8173-86b35c4774df/content)


- **Exemple de framework** :
  - NextJS (React)
  - Remix (React)
  - Angular SRR (Angular)
  - Nuxt (VueJS)
  - SvelteKit (Svelte)

### Application lourd
- **Description** : \
La totalité de l'application est sur la machine client. Si elle a besoin de données externe, utilisation d'une API ou de la DB (en direct 😱).
- **Avantage** : \
Application complete sur la machine sans acces internet.
- **Inconvénients** : \
Application a installer sur la machine, qui peut necessité des packages.  
Risque de faille élevé -> Tout peut être accessible coté client.


## Pattern d'architecture (Structuration d'un projet)
Architecture logiciel des différents éléments.

### Monolithe
- **Description** : \
Application codé en une seule unitée indivisible (UN SEUL PACKAGE).  
Toutes les fonctionnalités sont dans le même processus.
- **Avantage** : \
Développement simple et performance élevé (Pas de communication réseau)
- **Inconvénients** : \
Plus complexe à faire évoluer _(Changer la DB ? 🙃 / Code moins "souple")_.  
Compilation plus longue et plus sensible au bug.  

### Couches
- **Description** : \
Séparation des responsabilités dans plusieurs packages.  
Quelques exemples
→ 3 tiers _([Schema : APP, BLL, DAL](/ressources/3_tiers.png))_ \
→ 3 tiers + Domain _([Schema : APP, BLL, DAL, Domain](/ressources/3_tiers_domain.png))_ \
→ Clean Architecture _([Schema](/ressources/clean_archi.png))_ \
- **Avantage** : \
Facilité de maintenance, de réutilisation et d'évolution. \
Séparation des préoccupations.
- **Inconvénients** : \
Plus complexe à mettre en place (Work Flow). \
Performance potentiencellement réduite.

### Micro-Service
- **Description** : \
Décomposition de l'application en un ensemble de service indépendant et autonome.  \
Les services peuvent communiqué par : \
→ Message Broker (RabbitMQ, ActiveMQ) \
→ Distributed event streaming (Kafka) \
→ WebAPI (Rest) [Moins recommandée]
- **Avantage** : \
Découplage des services _(Gestion de la charge -> Meilleur performance ?)_ \
Fiabilité de la communication entre service _(Broker / Event)_.
- **Inconvénients** : \
Mise en place fucking complexe. \
Point de défaillance si le serveur de communication tombe _(Broker / Event)_
<hr>

## Pattern de création

### Singleton
- **Objectif** : \
Garentir qu'une classe n'est instancié qu'une et une seul fois.
- **Remarque** : \
Considéré comme un « anti-patern » si implementé de maniere basique (Propriété static), car celui-ci n'est pas lié au cycle de vie de l'application ! \
Beaucoup de framework moderne permettre une utilisation du Singleton en l'intégrant au cycle de vie de l'application _(Exemple : `service.AddSingleton(...)`)_.

### Builder
- **Objectif** : \
Simplification de la création d'un objet complexe a travers des méthodes.

### Abstract Factory
- **Objectif** : \
Fourni un ensemble des interfaces pour créer des familles d'objet liées ou dépendants sans devoir spécifier leurs classes concrètes.
- **Exemple avec ADO** : \
Depuis l'intance « DBConnection », on peut créer la « DbCommande »
```c#
public void Demo() {
    // DbConnection est injecté (Pourrait être: SQLConnection, NpgsqlConnection, ...)
    using DbCommand cmd = dbConnection.CreateCommand(); 
    cmd.CommandText = "...";

    DbDataReader reader = cmd.ExecuteReader();
    while(reader.read()) {
        // Du code :o ...
    }
}
```

## Pattern de structure

### Décorator
- **Objectif** : \
Injecter des données (metadata) sur un élément ou modifier son comportement. \
Alternative à l'utilisation de l'heritage, qui permet d'étendre des fonctionnalités de maniere plus flexible.

### Facade
- **Objectif** : \
Manipuler les instances sans connaitre leurs implementations réel. Permet de facilement changer les dépendances d'un programme, car celui-ci ne connait que les interfaces et recoi l'implementation via injection de dépendance.


## Pattern de comportement

### Observer
- **Objectif** : \
Mise en place d'un systeme observable d'event. Il est possible de s'inscrire ou se dé-inscrire d'un observable. Quand l'observable peut déclancher l'event, tous les éléments inscrits sont notifiés.

### Chain of Reponsability
- **Objectif** : \
Permet de créer un ensemble de méthode pour séparer les résponsabilités lors du traitement d'une requete. Exemple concrets : Les middlewares en ASP.Net.
