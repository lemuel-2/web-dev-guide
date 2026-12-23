# Zod Validation with MongoDB and PostgreSQL

Zod checks data **at runtime** and returns clean data. Use it to validate input before it reaches your database.

```
Request → Zod validation → Database (MongoDB / PostgreSQL)
```

## 1. Install

```bash
npm install express zod mongodb pg
npm pkg set type=module
```

The examples use JavaScript (ES modules), Zod 4 and Express 5. Run a file with `node src/mongo.js`.

## 2. Zod basics

```js
import { z } from "zod";

const UserSchema = z.object({
  name: z.string().trim().min(2),
  email: z.email(),
  age: z.number().int().min(13).optional(),
});

const result = UserSchema.safeParse({ name: "Ana", email: "ana@example.com" });

if (result.success) {
  console.log(result.data);           // clean data
} else {
  console.log(z.flattenError(result.error));
}
```

| Method | On invalid data |
|---|---|
| `parse()` | Throws `ZodError` |
| `safeParse()` | Returns `{ success: false, error }` |

## 3. Reusable middleware

`src/validate.js`

```js
import { z } from "zod";

export const validateBody = (schema) => (req, res, next) => {
  const result = schema.safeParse(req.body);
  if (!result.success) {
    res.status(400).json({ errors: z.flattenError(result.error) });
    return;
  }
  req.body = result.data;
  next();
};
```

## 4. Non-relational: MongoDB

Related data can be **embedded** in one document, so the Zod schema is nested.

`src/mongo.js`

```js
import express from "express";
import { MongoClient, ObjectId } from "mongodb";
import { z } from "zod";
import { validateBody } from "./validate.js";

const OrderSchema = z.object({
  customer: z.object({
    name: z.string().min(2),
    email: z.email(),
  }),
  items: z
    .array(
      z.object({
        product: z.string().min(1),
        quantity: z.number().int().positive(),
        price: z.number().positive(),
      })
    )
    .min(1),
  status: z.enum(["pending", "paid", "shipped"]).default("pending"),
});

// A route id must be a 24-character hex string
const IdSchema = z.string().regex(/^[a-f\d]{24}$/i, "Invalid ObjectId");

const client = new MongoClient("mongodb://localhost:27017");
const orders = client.db("shop").collection("orders");

const app = express();
app.use(express.json());

app.post("/orders", validateBody(OrderSchema), async (req, res) => {
  const { insertedId } = await orders.insertOne({
    ...req.body,
    createdAt: new Date(),
  });
  res.status(201).json({ id: insertedId });
});

app.get("/orders/:id", async (req, res) => {
  const id = IdSchema.safeParse(req.params.id);
  if (!id.success) {
    res.status(400).json({ error: "Invalid id" });
    return;
  }
  const order = await orders.findOne({ _id: new ObjectId(id.data) });
  if (!order) {
    res.status(404).json({ error: "Not found" });
    return;
  }
  res.json(order);
});

app.listen(3000);
```

Sample body:

```json
{
  "customer": { "name": "Ana", "email": "ana@example.com" },
  "items": [{ "product": "Keyboard", "quantity": 1, "price": 1500 }]
}
```

## 5. Relational: PostgreSQL

Related data goes in **separate tables** linked by foreign keys.

`schema.sql`

```sql
CREATE TABLE users (
  id    SERIAL PRIMARY KEY,
  name  TEXT NOT NULL,
  email TEXT NOT NULL UNIQUE
);

CREATE TABLE orders (
  id       SERIAL PRIMARY KEY,
  user_id  INTEGER NOT NULL REFERENCES users(id),
  product  TEXT NOT NULL,
  quantity INTEGER NOT NULL CHECK (quantity > 0)
);
```

`src/postgres.js`

```js
import express from "express";
import { Pool } from "pg";
import { z } from "zod";
import { validateBody } from "./validate.js";

const UserSchema = z.object({
  name: z.string().trim().min(2),
  email: z.email(),
});

const OrderSchema = z.object({
  userId: z.number().int().positive(),
  product: z.string().min(1),
  quantity: z.number().int().positive(),
});

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
const app = express();
app.use(express.json());

app.post("/users", validateBody(UserSchema), async (req, res) => {
  const { name, email } = req.body;
  try {
    const { rows } = await pool.query(
      "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING *",
      [name, email]
    );
    res.status(201).json(rows[0]);
  } catch (err) {
    if (err.code === "23505") {
      res.status(409).json({ error: "Email already exists" });
      return;
    }
    throw err;
  }
});

app.post("/orders", validateBody(OrderSchema), async (req, res) => {
  const { userId, product, quantity } = req.body;
  try {
    const { rows } = await pool.query(
      "INSERT INTO orders (user_id, product, quantity) VALUES ($1, $2, $3) RETURNING *",
      [userId, product, quantity]
    );
    res.status(201).json(rows[0]);
  } catch (err) {
    if (err.code === "23503") {
      res.status(404).json({ error: "User not found" });
      return;
    }
    throw err;
  }
});

app.listen(3001);
```

## 6. Comparison

| | MongoDB | PostgreSQL |
|---|---|---|
| Data shape | Nested documents | Flat rows in tables |
| Zod schema | Nested objects and arrays | Usually one per table or request |
| Relations | Embed or reference by `ObjectId` | Foreign keys |
| Database-side checks | Optional schema validation | Types and constraints |
| Zod's role | Main guard for document shape | First guard, with constraints as backup |

## 7. Tips

- Validate body, params and query strings. Use `z.coerce.number()` for numbers that arrive as strings.
- Zod can't know whether an email is taken or a user exists. Let the database enforce that and handle the error.
- `z.object()` strips unknown keys. Use `z.strictObject()` to reject them.
- Keep SQL parameterized (`$1`, `$2`), even with validated input.
- For updates, `UserSchema.partial()` makes every field optional.
