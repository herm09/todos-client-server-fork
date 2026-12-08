# todos-client-server-fork – Todo list client / serveur

Application de **liste de tâches** découpée en deux parties indépendantes, utilisée comme support pour un cours de CI/CD :

- **`packages/server`** : API REST en Node.js / Express / TypeScript, qui enregistre les tâches dans un fichier JSON et remonte les erreurs à **Sentry** ;
- **`packages/client`** : interface en React / TypeScript / Tailwind CSS qui appelle cette API.

## Fonctionnalités

On peut afficher la liste des tâches, en ajouter, les cocher / décocher et les supprimer.

### API (port 3001)

| Méthode | Route | Description |
|---|---|---|
| `GET` | `/api/todos` | Liste des tâches |
| `POST` | `/api/todos` | Ajout d'une tâche (`{ "text": "..." }`) |
| `PATCH` | `/api/todos/:id` | Inverse l'état terminé / non terminé d'une tâche |
| `DELETE` | `/api/todos/:id` | Suppression d'une tâche |
| `GET` | `/sentry-test` | Envoie un événement de test à Sentry |
| `GET` | `/debug-sentry` | Déclenche volontairement une erreur pour tester Sentry |

Les tâches sont stockées dans `packages/server/src/data/todos.json` (chaque tâche a un `id`, un `text`, un état `completed` et une date `createdAt`).

### Interface

L'application React (`packages/client/src/App.tsx`) affiche la liste, un formulaire d'ajout (`TodoForm`) et une ligne par tâche (`TodoItem`). Les appels à l'API sont regroupés dans `src/api/todos.ts`, qui vise `http://localhost:3001/api/todos`.

## Technologies

| Partie | Outils |
|---|---|
| Serveur | Node.js 20, Express 4, TypeScript, Sentry, Vitest + Supertest, Docker |
| Client | React 18, TypeScript, Vite 5, Tailwind CSS, lucide-react, ESLint |
| Commun | commitlint (messages de commit au format *Conventional Commits*) |

## Installation

Il faut [Node.js](https://nodejs.org/) 20.

```bash
git clone https://github.com/herm09/todos-client-server-fork.git
cd todos-client-server-fork

cd packages/server && npm install
cd ../client && npm install
```

## Lancement en développement

Dans deux terminaux :

```bash
# Terminal 1 : API sur http://localhost:3001
cd packages/server
npm run dev
```

```bash
# Terminal 2 : interface sur http://localhost:5173
cd packages/client
npm run dev
```

Pour activer Sentry, définir la variable d'environnement `SENTRY_DSN` avant de lancer le serveur (sans elle, l'API fonctionne mais n'envoie rien) :

```bash
SENTRY_DSN="https://...@sentry.io/..." npm run dev
```

## Autres commandes

**Serveur (`packages/server`)**

| Commande | Rôle |
|---|---|
| `npm test` | Tests de l'API (Vitest + Supertest) |
| `npm run coverage` | Tests avec couverture de code |
| `npm run build` | Compilation TypeScript dans `dist/` |
| `npm start` | Lancement de la version compilée |

**Client (`packages/client`)**

| Commande | Rôle |
|---|---|
| `npm run lint` | ESLint |
| `npm run typecheck` | Vérification des types TypeScript |
| `npm run build` | Build de production dans `dist/` |
| `npm run preview` | Prévisualisation du build |

## Docker (serveur)

Le `Dockerfile` du serveur est *multi-stage* : il compile le TypeScript, puis ne garde que `dist/` et les dépendances de production dans une image `node:20-alpine`. Il se construit **depuis la racine du dépôt** :

```bash
docker build -f packages/server/Dockerfile -t todo-server .
docker run --rm -p 3001:3001 -e SENTRY_DSN="..." todo-server
```
