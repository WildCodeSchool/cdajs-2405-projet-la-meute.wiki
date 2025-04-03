
![Architecture_logicielle_PawPlanner](https://github.com/user-attachments/assets/29addafd-46b7-452a-8a0f-3af14d1ecce4)



# Architecture
Pour le projet PawPlanner, nous avons choisi d'utiliser une approche combinant plusieurs architectures :

* **Une architecture en couches**, qui sépare l’interface utilisateur, la logique métier et la gestion des données.

* **Une architecture orientée services (SOA)**, avec une **API GraphQL** où chaque fonctionnalité est conçue comme un module indépendant. Chaque type d'entité (chien, utilisateur, événement, etc.) possède son propre **Resolver** (DogResolver.ts, UserResolvers.ts, etc.). Chaque Resolver gère un ensemble de requêtes et mutations spécifiques à son entité, facilitant l'évolution et la maintenance du code.
Les fonctionnalités transversales (comme l’upload de fichiers) sont séparées (FileUpload.ts) pour être réutilisables dans plusieurs resolvers.


# Structure détaillée
**Frontend** : React (ViteJS, TypeScript) est responsable de l'affichage et de l'interaction avec l'utilisateur.
               <br>**Apollo Client (Middleware/Contrôleur)** agit comme un pont entre React et l’API GraphQL. Il gère les requêtes et les mutations, met en cache les données pour éviter des appels inutiles au backend, et optimise la gestion de l'état global des données.

**Backend** : Node.js avec Apollo Server et TypeORM → Gestion de la logique métier et exposition des données sous forme d'API GraphQL.
  - **Apollo Server** : Gère les requêtes GraphQL et envoie les réponses au frontend.
  - **TypeGraphQL** : Génère automatiquement le schéma GraphQL à partir des classes TypeScript.
  - **Resolvers (DogResolver.ts, UserResolvers.ts, etc.)** : Contiennent la logique de récupération et de modification des données.
  - **TypeORM** : Interface entre le backend et PostgreSQL.


**Base de données** : PostgreSQL → Stockage et gestion des informations persistantes.
  - **Les entités TypeORM (Dog.ts, User.ts, etc.)** définissent la structure des données stockées en base. TypeORM permet de faire le lien entre le code TypeScript et PostgreSQL, facilitant les requêtes et la gestion des relations entre entités.


## 🏛️ Modèle client-serveur

L’application suit un modèle **client-serveur** où le **frontend** (React) interagit avec le **backend** (Node.js + Apollo Server) via **GraphQL**.

### **Rôles des différentes couches :**
- **Client (Frontend - React, ViteJS, TypeScript)**
  - Affiche l’interface utilisateur et gère les interactions.
  - Utilise **Apollo Client** pour envoyer des requêtes GraphQL au serveur.
  - Reçoit les réponses sous format JSON et met à jour l’UI en conséquence.

- **Contrôleur (Apollo Client - Middleware)**
  - Fait l’intermédiaire entre React et Apollo Server.
  - Gère la mise en cache des données côté client pour éviter des requêtes inutiles.
  - Optimise la récupération et la mise à jour des données

- **Serveur (Backend - Node.js, Apollo Server, TypeGraphQL)**
  - Reçoit et interprète les requêtes GraphQL.
  - Exécute les resolvers correspondants (`DogResolver.ts`, `UserResolvers.ts`, etc.).
  - Utilise **TypeORM** pour interagir avec la base de données.

- **Base de données (PostgreSQL)**
  - Stocke et gère les données de l’application (chiens, utilisateurs, événements, etc.).
  - Est interrogée par **TypeORM** depuis les resolvers.

---

## **🔄 Déroulement d’une requête GraphQL :**
1️⃣ **Le client (React) déclenche une action utilisateur** (ex: un clic pour voir la liste des chiens).  
2️⃣ **Apollo Client envoie une requête GraphQL à Apollo Server**.  
3️⃣ **Apollo Server analyse la requête et exécute le Resolver correspondant** (`DogResolver.ts`).  
4️⃣ **TypeORM récupère les données dans PostgreSQL**.  
5️⃣ **Apollo Server transforme la réponse et la renvoie sous format JSON**.  
6️⃣ **Apollo Client met à jour l’UI dans React** avec les nouvelles données.

---


### 🏗️ **Structure du Frontend avec Atomic Design**  

Pour assurer une **meilleure réutilisabilité et maintenabilité** des composants React, le projet **PawPlanner** suit la méthodologie **Atomic Design** en version simplifiée
Cette approche permet de structurer les composants en **différents niveaux hiérarchiques**, allant des plus petits éléments aux plus complexes.

### **🔹 Niveaux d’Atomic Design utilisés dans PawPlanner**  
1️⃣ **Atoms (Atomes) :**  
   - Ce sont les éléments UI les plus basiques (ex : boutons, champs de saisie, icônes).  
   - **Exemple dans PawPlanner :** `<Button />`, `<Input />`, `<SearchBar />`.  

2️⃣ **Molecules (Molécules) :**  
   - Ce sont des combinaisons d’atomes qui forment des composants plus complexes.  
   - **Exemple dans PawPlanner :** <IdCard /> : une carte d'identité réutilisable qui affiche les informations d'un chien ou d'un propriétaire. 

3️⃣  **Layout (Templates) :**  
   - Ils définissent la structure globale d’une page sans données réelles.  
   - **Exemple dans PawPlanner :** DashSideBar.tsx, qui sert de navigation latérale dans toutes les pages du tableau de bord.  

4️⃣ **Pages :**  
   - Ce sont les vues finales affichées à l’utilisateur, construites à partir des templates.  
   - **Exemple dans PawPlanner :** `Registration.tsx`, qui affiche la page contenant le formulaire d'inscription.  

---