
![Capture d’écran 2025-04-02 à 16 38 28](https://github.com/user-attachments/assets/17ab6a7d-bc49-41bf-b6b9-1b49030fb247)



# Architecture
Pour le projet PawPlanner, nous avons choisi d'utiliser une approche combinant plusieurs architectures :

* **Une architecture en couches**, qui sépare l’interface utilisateur, la logique métier et la gestion des données.

* **Une architecture orientée services (SOA)**, avec une **API GraphQL** où chaque fonctionnalité est conçue comme un module indépendant. Chaque type d'entité (chien, utilisateur, événement, etc.) possède son propre **Resolver** (DogResolver.ts, UserResolvers.ts, etc.). Chaque Resolver gère un ensemble de requêtes et mutations spécifiques à son entité, facilitant l'évolution et la maintenance du code.
Les fonctionnalités transversales (comme l’upload de fichiers) sont séparées (FileUpload.ts) pour être réutilisables dans plusieurs resolvers.


# Structure détaillée
**Frontend** : React (ViteJS, TypeScript) est responsable de l'affichage et de l'interaction avec l'utilisateur.
               <br>Apollo Client (Middleware/Contrôleur) joue un rôle d'intermédiaire entre le frontend et le backend.

**Backend** : Node.js avec Apollo Server et TypeORM → Gestion de la logique métier et sert les données sous forme d'API GraphQL.

**Base de données** : PostgreSQL → Stockage et gestion des informations persistantes.


## Modèle client-serveur

**React** (Vue) interagit avec **Apollo Client** (Contrôleur) pour récupérer des données via GraphQL (Modèle).