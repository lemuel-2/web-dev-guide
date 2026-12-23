# Express.js Guide

## What is Express?

Express is a minimal web framework for **Node.js**. It makes it easier to build web servers and APIs by handling requests and sending responses.

### Installation

```bash
npm init -y
npm install express
```

### Basic server

```js
// app.js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello World');
});

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

Run it with `node app.js`.

### Suggested folder structure

```
project/
├── app.js
├── controllers/
│   └── userController.js
├── routes/
│   └── userRoutes.js
└── middleware/
    └── logger.js
```

---

## Controllers

A **controller** is a function that holds the logic for a request. It reads the input, does the work, and sends the response. Keeping controllers in their own files keeps routes clean.

```js
// controllers/userController.js
const users = [{ id: 1, name: 'Ana' }];

const getUsers = (req, res) => {
  res.json(users);
};

const getUserById = (req, res) => {
  const user = users.find(u => u.id === Number(req.params.id));
  if (!user) return res.status(404).json({ message: 'User not found' });
  res.json(user);
};

const createUser = (req, res) => {
  const { name } = req.body || {};
  if (!name) return res.status(400).json({ message: 'Name is required' });

  const user = { id: users.length + 1, name };
  users.push(user);
  res.status(201).json(user);
};

module.exports = { getUsers, getUserById, createUser };
```

---

## Routes

A **route** connects an HTTP method and URL path to a controller.

| Method | Purpose        | Example         |
|--------|----------------|-----------------|
| GET    | Read data      | `GET /users`    |
| POST   | Create data    | `POST /users`   |
| PUT    | Replace data   | `PUT /users/1`  |
| PATCH  | Update part    | `PATCH /users/1`|
| DELETE | Remove data    | `DELETE /users/1` |

```js
// routes/userRoutes.js
const express = require('express');
const router = express.Router();
const {
  getUsers,
  getUserById,
  createUser,
} = require('../controllers/userController');

router.get('/', getUsers);
router.get('/:id', getUserById);
router.post('/', createUser);

module.exports = router;
```

---

### Chaining with router.route()

`router.route()` groups several HTTP methods for the same path, so the path is written only once.

```js
// routes/userRoutes.js (mounted with app.use('/users', ...))
router.route('/')
  .get(getUsers)        // GET /users
  .post(createUser);    // POST /users

router.route('/:id')
  .get(getUserById);    // GET /users/:id
```

If you also write update and delete controllers, chain them on `/:id`:

```js
router.route('/:id')
  .get(getUserById)
  .put(updateUser)
  .delete(deleteUser);
```

Don't put two `.get()` calls on one path for different jobs. `getUsers` sends the response first, so `getUserById` would never run.

---

### Route Mounting

**Mounting** means attaching a router (or middleware) to a base path with `app.use()`. The paths inside the router are added after that base path.

```js
const userRoutes = require('./routes/userRoutes');
app.use('/users', userRoutes); // mounted at /users
```

| Path in router | Mounted at | Final URL |
|---|---|---|
| `/` | `/users` | `/users` |
| `/:id` | `/users` | `/users/1` |

**Mounting several routers** (assumes these route files exist)

```js
app.use('/api/users', userRoutes);
app.use('/api/products', productRoutes);
```

**Grouping under one router**

```js
// routes/index.js
const router = require('express').Router();

router.use('/users', require('./userRoutes'));
router.use('/products', require('./productRoutes'));

module.exports = router;

// app.js
app.use('/api', require('./routes'));
```

**Nested routes with parameters**

Use `mergeParams: true` so the child router can read the parent's parameters.

```js
// routes/postRoutes.js
const router = require('express').Router({ mergeParams: true });

router.get('/', (req, res) => {
  res.send(`Posts of user ${req.params.userId}`);
});

module.exports = router;

// app.js
app.use('/users/:userId/posts', require('./routes/postRoutes'));
```

**Mounting with middleware** (runs only for that base path)

```js
app.use('/admin', auth, adminRoutes);
```

---

## Middleware

**Middleware** is a function that runs between the request and the response. It receives `req`, `res`, and `next`. It must either send a response or call `next()`, otherwise the request hangs.

```js
// middleware/logger.js
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
};

module.exports = logger;
```

### Common types

- **Built-in:** `express.json()` reads JSON request bodies.
- **Custom:** your own functions, such as a logger or an auth check.
- **Third-party:** packages such as `cors` or `morgan`.
- **Error-handling:** takes four arguments, `(err, req, res, next)`.

---

### More middleware examples

**Authentication check** (demo only, never hardcode real keys)

```js
const auth = (req, res, next) => {
  if (req.headers['x-api-key'] !== 'demo-key') {
    return res.status(401).json({ message: 'Unauthorized' });
  }
  next();
};
```

**Input validation**

```js
const validateUser = (req, res, next) => {
  if (!req.body?.name) {
    return res.status(400).json({ message: 'Name is required' });
  }
  next();
};
```

**Request timer**

```js
const timer = (req, res, next) => {
  const start = Date.now();
  res.on('finish', () => console.log(`Took ${Date.now() - start}ms`));
  next();
};
```

**404 handler** (place after all routes)

```js
app.use((req, res) => {
  res.status(404).json({ message: 'Route not found' });
});
```

**Built-in middleware**

```js
app.use(express.json());                         // JSON bodies
app.use(express.urlencoded({ extended: true })); // form data
app.use(express.static('public'));               // static files
```

**Third-party middleware** (`npm install cors morgan`)

```js
const cors = require('cors');
const morgan = require('morgan');

app.use(cors());         // allow cross-origin requests
app.use(morgan('dev'));  // log requests
```

### Where to apply middleware

```js
app.use(timer);                                // every request
router.use(auth);                              // every route in this router
router.post('/', auth, validateUser, createUser); // one route only
```

---

## Module Types

Node.js has two module systems.

| | CommonJS (CJS) | ES Modules (ESM) |
|---|---|---|
| Setting in `package.json` | `"type": "commonjs"` (or omitted) | `"type": "module"` |
| Import | `require()` | `import` |
| Export | `module.exports` | `export` / `export default` |
| File path in import | extension optional | extension required |

**CommonJS**

```js
const express = require('express');
const logger = require('./middleware/logger');
module.exports = router;
```

**ES Modules**

```js
import express from 'express';
import logger from './middleware/logger.js';
export default router;
```

Named exports in ESM:

```js
export const getUsers = (req, res) => res.json([]);
import { getUsers } from '../controllers/userController.js';
```

Pick one style per project. The examples in this guide use CommonJS. `.cjs` files are always CommonJS and `.mjs` files are always ESM.

---

## What is package.json?

`package.json` is the configuration file of a Node.js project. It stores the project's name, scripts, module type and dependencies. Create it with `npm init -y`.

```json
{
  "name": "my-express-app",
  "version": "1.0.0",
  "main": "app.js",
  "type": "commonjs",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

| Field | Meaning |
|---|---|
| `name`, `version` | Project identity |
| `main` | Entry file |
| `type` | Module system |
| `scripts` | Shortcut commands, such as `npm start` or `npm run dev` |
| `dependencies` | Packages the app needs to run |
| `devDependencies` | Packages used only during development |

- `npm install <name>` adds a dependency, and `npm install -D <name>` adds a dev dependency.
- `package-lock.json` records exact installed versions. Commit it, but don't commit `node_modules/`.

---

## Request Data

| Property | Comes from | Example |
|---|---|---|
| `req.params` | Named parts of the path | `/users/:id` → `/users/5` |
| `req.body` | Data sent in the request body | `{ "name": "Ana" }` |
| `req.query` | Values after `?` in the URL | `/users?page=2` |

### req.params

```js
// GET /users/5
app.get('/users/:id', (req, res) => {
  const id = Number(req.params.id); // params are strings
  res.json({ id });
});
```

### req.body

Needs `app.use(express.json())`. Without a body parser, `req.body` is `undefined` in Express 5.

```js
// POST /users  with body { "name": "Ana" }
app.post('/users', (req, res) => {
  const { name } = req.body || {};
  res.status(201).json({ name });
});
```

### req.query: filter, sort, page

`filter`, `sort` and `page` are not built into Express. They are names you choose, and you write the logic.

```js
// GET /products?filter=phone&sort=price&page=2
const products = [
  { name: 'Phone A', price: 300 },
  { name: 'Laptop', price: 900 },
  { name: 'Phone B', price: 200 },
];

app.get('/products', (req, res) => {
  const { filter, sort } = req.query;
  const page = Math.max(parseInt(req.query.page, 10) || 1, 1);
  const limit = 10;

  let result = [...products];

  // filter: match by name
  if (typeof filter === 'string') {
    result = result.filter(p =>
      p.name.toLowerCase().includes(filter.toLowerCase())
    );
  }

  // sort: "price" is ascending, "-price" is descending
  if (sort === 'price') result.sort((a, b) => a.price - b.price);
  if (sort === '-price') result.sort((a, b) => b.price - a.price);

  // page
  const start = (page - 1) * limit;

  res.json({
    page,
    total: result.length,
    data: result.slice(start, start + limit),
  });
});
```

Query values arrive as text, and a repeated key such as `?sort=a&sort=b` gives an array. Always check the value before using it.

---

## Handling JSON

JSON is a text format for sending data between client and server.

| Tool | What it does |
|---|---|
| `JSON.parse(text)` | JSON string → JavaScript value |
| `JSON.stringify(value)` | JavaScript value → JSON string |
| `express.json()` | Parses incoming JSON bodies into `req.body` |
| `res.json(value)` | Converts to JSON and sends it |

```js
const user = JSON.parse('{"name":"Ana","age":20}');
console.log(user.name); // Ana

const text = JSON.stringify(user); // '{"name":"Ana","age":20}'
```

In Express you usually don't call `JSON.parse` on the request body yourself:

```js
app.use(express.json());

app.post('/users', (req, res) => {
  res.status(201).json(req.body); // already an object
});
```

The client must send the header `Content-Type: application/json`.

Use `JSON.parse` for JSON text from elsewhere, such as a file or a query string. Invalid JSON throws an error, so wrap it in `try...catch`:

```js
try {
  const data = JSON.parse(req.query.filter);
  res.json(data);
} catch (err) {
  res.status(400).json({ message: 'Invalid JSON' });
}
```

---

## Sync vs Async (Blocking vs Non-blocking)

- **Synchronous** code runs line by line. Each line finishes before the next starts.
- **Asynchronous** code starts a task and gets the result later.
- **Blocking** code stops Node's main thread until it finishes, so other requests must wait.
- **Non-blocking** code lets Node handle other work while waiting.

The terms are closely related: synchronous I/O such as `readFileSync` blocks, while asynchronous I/O does not. Marking a function `async` does not make heavy calculations inside it non-blocking.

**Blocking**

```js
const fs = require('fs');

app.get('/sync', (req, res) => {
  const data = fs.readFileSync('data.json', 'utf8'); // everyone waits
  res.json(JSON.parse(data));
});
```

**Non-blocking**

```js
const fs = require('fs/promises');

app.get('/async', async (req, res) => {
  const data = await fs.readFile('data.json', 'utf8'); // others can run
  res.json(JSON.parse(data));
});
```

(These two examples are separate files, since both declare `fs`.)

**Order of execution**

```js
console.log('1');
setTimeout(() => console.log('2'), 0);
console.log('3');
// Output: 1, 3, 2
```

**Errors in async handlers:** Express 5 passes them to the error handler automatically. In Express 4, use `try...catch` and call `next(err)`.

---

## Complete CRUD Example

CRUD means **Create, Read, Update, Delete**.

| Action | Method | URL | Controller |
|---|---|---|---|
| Create | POST | `/users` | `createUser` |
| Read all | GET | `/users` | `getUsers` |
| Read one | GET | `/users/:id` | `getUserById` |
| Update | PUT | `/users/:id` | `updateUser` |
| Delete | DELETE | `/users/:id` | `deleteUser` |

### controllers/userController.js

```js
let users = [{ id: 1, name: 'Ana' }];
let nextId = 2;

const findUser = (id) => users.find(u => u.id === Number(id));
const notFound = (res) => res.status(404).json({ message: 'User not found' });

const createUser = (req, res) => {
  const { name } = req.body || {};
  if (!name) return res.status(400).json({ message: 'Name is required' });

  const user = { id: nextId++, name };
  users.push(user);
  res.status(201).json(user);
};

const getUsers = (req, res) => res.json(users);

const getUserById = (req, res) => {
  const user = findUser(req.params.id);
  if (!user) return notFound(res);
  res.json(user);
};

const updateUser = (req, res) => {
  const user = findUser(req.params.id);
  if (!user) return notFound(res);

  const { name } = req.body || {};
  if (!name) return res.status(400).json({ message: 'Name is required' });

  user.name = name;
  res.json(user);
};

const deleteUser = (req, res) => {
  const user = findUser(req.params.id);
  if (!user) return notFound(res);

  users = users.filter(u => u.id !== user.id);
  res.json({ message: 'User deleted', user });
};

module.exports = { createUser, getUsers, getUserById, updateUser, deleteUser };
```

### routes/userRoutes.js

```js
const router = require('express').Router();
const {
  createUser,
  getUsers,
  getUserById,
  updateUser,
  deleteUser,
} = require('../controllers/userController');

router.route('/')
  .get(getUsers)
  .post(createUser);

router.route('/:id')
  .get(getUserById)
  .put(updateUser)
  .delete(deleteUser);

module.exports = router;
```

### Test with curl (bash or Git Bash)

```bash
curl http://localhost:3000/users
curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"name":"Ben"}'
curl -X PUT http://localhost:3000/users/1 -H "Content-Type: application/json" -d '{"name":"Anna"}'
curl -X DELETE http://localhost:3000/users/1
```

Data is kept in memory, so it resets when the server restarts.

---

## Putting It All Together

```js
// app.js
const express = require('express');
const logger = require('./middleware/logger');
const userRoutes = require('./routes/userRoutes');

const app = express();

// Middleware (order matters)
app.use(express.json());
app.use(logger);

// Routes
app.use('/users', userRoutes);

// Error handler (keep last)
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ message: 'Something went wrong' });
});

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

### Request flow

```
Request → Middleware → Route → Controller → Response
```
