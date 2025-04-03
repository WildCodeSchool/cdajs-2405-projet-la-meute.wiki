
![Capture d’écran 2025-04-02 à 16 38 28](https://github.com/user-attachments/assets/17ab6a7d-bc49-41bf-b6b9-1b49030fb247)



# Architecture
Pour le projet PawPlanner, nous avons choisi d'utiliser une approche combinant plusieurs architectures :

* **Une architecture en couches**, qui sépare l’interface utilisateur, la logique métier et la gestion des données.
* **Une architecture orientée services (SOA)**, avec une **API GraphQL** où chaque fonctionnalité est conçue comme un module indépendant. Chaque type d'entité (chien, utilisateur, événement, etc.) possède son propre **Resolver** (DogResolver.ts, UserResolvers.ts, etc.). Chaque Resolver gère un ensemble de requêtes et mutations spécifiques à son entité, facilitant l'évolution et la maintenance du code.
Les fonctionnalités transversales (comme l’upload de fichiers) sont séparées (FileUpload.ts) pour être réutilisables dans plusieurs resolvers.


# Structure détaillée
**Frontend** : React (ViteJS, TypeScript) avec Apollo Client → Interface utilisateur et gestion des requêtes GraphQL.

**Backend** : Node.js avec Apollo Server et TypeORM → Gestion de la logique métier et accès aux données via GraphQL.

**Base de données** : PostgreSQL → Stockage et gestion des informations persistantes.


## Modèle client-serveur

**React** (Vue) interagit avec **Apollo Client** (Contrôleur) pour récupérer des données via GraphQL (Modèle).