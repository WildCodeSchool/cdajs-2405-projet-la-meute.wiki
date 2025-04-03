![EN_Architecture-logicielle-PawPlanner](https://github.com/user-attachments/assets/084c5c3a-5414-458d-88b8-8e615f3fc961)


# Architecture
For the PawPlanner project, we have chosen to use an approach combining multiple architectures:

* **A layered architecture**, which separates the user interface, business logic, and data management.
* **A service-oriented architecture (SOA)**, with a **GraphQL API** where each feature is designed as an independent module. Each entity type (dog, user, event, etc.) has its own **Resolver** (DogResolver.ts, UserResolvers.ts, etc.). Each Resolver handles a set of queries and mutations specific to its entity, making code evolution and maintenance easier.  
Cross-cutting functionalities (such as file uploads) are separated (FileUpload.ts) to be reusable across multiple resolvers.

# Detailed Structure
**Frontend**: React (ViteJS, TypeScript) is responsible for rendering and interacting with the user.  
**Apollo Client (Middleware/Controller)** acts as a bridge between React and the GraphQL API. It handles queries and mutations, caches data to avoid unnecessary backend calls, and optimizes the management of global data state.

**Backend**: Node.js with Apollo Server and TypeORM → Manages business logic and exposes data as a GraphQL API.
  - **Apollo Server**: Handles GraphQL queries and sends responses to the frontend.
  - **TypeGraphQL**: Automatically generates the GraphQL schema from TypeScript classes.
  - **Resolvers (DogResolver.ts, UserResolvers.ts, etc.)**: Contain the logic for retrieving and modifying data.
  - **TypeORM**: Interface between the backend and PostgreSQL.

**Database**: PostgreSQL → Stores and manages persistent information.
  - **TypeORM entities (Dog.ts, User.ts, etc.)** define the structure of data stored in the database. TypeORM bridges the TypeScript code and PostgreSQL, facilitating queries and managing relationships between entities.

## 🏛️ Client-Server Model

The application follows a **client-server** model where the **frontend** (React) interacts with the **backend** (Node.js + Apollo Server) via **GraphQL**.

### **Roles of Different Layers:**
- **Client (Frontend - React, ViteJS, TypeScript)**
  - Displays the user interface and manages interactions.
  - Uses **Apollo Client** to send GraphQL queries to the server.
  - Receives responses in JSON format and updates the UI accordingly.
  
- **Controller (Apollo Client - Middleware)**
  - Acts as an intermediary between React and Apollo Server.
  - Manages client-side data caching to avoid unnecessary requests.
  - Optimizes data retrieval and updating.
  
- **Server (Backend - Node.js, Apollo Server, TypeGraphQL)**
  - Receives and interprets GraphQL queries.
  - Executes the corresponding resolvers (`DogResolver.ts`, `UserResolvers.ts`, etc.).
  - Uses **TypeORM** to interact with the database.

- **Database (PostgreSQL)**
  - Stores and manages application data (dogs, users, events, etc.).
  - Is queried by **TypeORM** from the resolvers.

---

## **🔄 Flow of a GraphQL Query:**
1️⃣ **The client (React) triggers a user action** (e.g., a click to view the list of dogs).  
2️⃣ **Apollo Client sends a GraphQL query to Apollo Server**.  
3️⃣ **Apollo Server analyzes the query and executes the corresponding Resolver** (`DogResolver.ts`).  
4️⃣ **TypeORM retrieves the data from PostgreSQL**.  
5️⃣ **Apollo Server transforms the response and returns it in JSON format**.  
6️⃣ **Apollo Client updates the UI in React** with the new data.

---

### 🏗️ **Frontend Structure with Atomic Design**

To ensure **better reusability and maintainability** of React components, the **PawPlanner** project follows a simplified version of the **Atomic Design** methodology.  
This approach structures components into **different hierarchical levels**, from the smallest elements to the most complex ones.

### **🔹 Atomic Design Levels Used in PawPlanner**  
1️⃣ **Atoms:**  
   - These are the most basic UI elements (e.g., buttons, input fields, icons).  
   - **Example in PawPlanner:** `<Button />`, `<Input />`, `<SearchBar />`.  

2️⃣ **Molecules:**  
   - These are combinations of atoms that form more complex components.  
   - **Example in PawPlanner**: `<IdCard />`: A reusable identity card that displays information about a dog or an owner.  

3️⃣ **Layout (Templates):**  
   - These define the overall structure of a page without real data.  
   - **Example in PawPlanner:** `DashSideBar.tsx`, which serves as the sidebar navigation across all pages of the dashboard.  

4️⃣ **Pages:**  
   - These are the final views displayed to the user, built from the layouts.  
   - **Example in PawPlanner:** `Registration.tsx`, which displays the page containing the registration form.  

---
