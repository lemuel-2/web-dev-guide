# MongoDB for Web Development

Examples use a small shop with `users`, `products` and `orders`.
`mongosh` blocks run in the shell; `js` blocks are Node.js with Mongoose and Express.

## 1. Basics

| SQL | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| JOIN | `$lookup` / `populate()` |

```mongosh
show dbs
use shop
show collections
```

## 2. Connecting to MongoDB Atlas

1. Sign up or log in at cloud.mongodb.com and create a project.
2. Create a cluster (the **Free** tier is enough for practice) and pick a nearby region, such as Singapore.
3. Create a **database user** with a username and password. This is separate from your Atlas login.
4. Under **Network Access**, add your current IP address.
5. On your cluster, click **Connect**, choose **Drivers** (Node.js) or **Shell** (mongosh), and copy the connection string.
6. For mongosh, run this in the terminal and enter your password when asked:

```bash
mongosh "mongodb+srv://<cluster-host>/shop" --username <dbUser>
```

7. For Node.js, run `npm install mongoose` and put the string in `.env`, adding the database name:

```
MONGODB_URI=mongodb+srv://<dbUser>:<password>@<cluster-host>/shop
```

8. Connect in `server.js`, then run it with `node --env-file=.env server.js`:

```js
import mongoose from "mongoose"; // needs "type": "module" in package.json

try {
  await mongoose.connect(process.env.MONGODB_URI);
  console.log("Connected to Atlas");
} catch (err) {
  console.error(err.message);
  process.exit(1);
}
```

### If it fails

- "Authentication failed": check the database user's password, and URL-encode symbols like `@` (`%40`) or `#` (`%23`).
- Timeout: your IP probably isn't on the access list, or it has changed.
- `querySrv` error: your DNS or network may be blocking it, so try another network.

## 3. CRUD

### Create

```mongosh
db.products.insertOne({ name: "Keyboard", price: 1500, stock: 20, tags: ["pc"] })

db.products.insertMany([
  { name: "Mouse", price: 600, stock: 50, tags: ["pc"] },
  { name: "Desk", price: 4500, stock: 5, tags: ["furniture"] }
])
```

### Read

```mongosh
db.products.find()
db.products.findOne({ name: "Mouse" })
db.products.find({ price: { $gte: 500, $lte: 2000 } })

// Projection: choose fields
db.products.find({}, { name: 1, price: 1, _id: 0 })

// Pagination: page 2, 10 per page
db.products.find().sort({ price: -1, _id: 1 }).skip(10).limit(10)

db.products.countDocuments({ stock: { $gt: 0 } })
```

### Query operators

| Operator | Meaning | Example |
|---|---|---|
| `$eq` `$ne` | equal, not equal | `{ stock: { $ne: 0 } }` |
| `$gt` | greater than (>) | `{ price: { $gt: 1000 } }` |
| `$gte` | greater than or equal (>=) | `{ price: { $gte: 1000 } }` |
| `$lt` | less than (<) | `{ price: { $lt: 1000 } }` |
| `$lte` | less than or equal (<=) | `{ price: { $lte: 1000 } }` |
| `$in` `$nin` | in / not in list | `{ name: { $in: ["Mouse", "Desk"] } }` |
| `$and` `$or` | logic | `{ $or: [{ stock: 0 }, { price: { $gt: 3000 } }] }` |
| `$exists` | field present | `{ tags: { $exists: true } }` |
| `$regex` | pattern match | `{ name: { $regex: "key", $options: "i" } }` |
| `$elemMatch` | one array item matches all | `{ items: { $elemMatch: { qty: { $gt: 2 } } } }` |

### Update

```mongosh
db.products.updateOne({ name: "Mouse" }, { $set: { price: 650 } })
db.products.updateMany({ tags: "pc" }, { $inc: { stock: 10 } })

// Arrays
db.products.updateOne({ name: "Mouse" }, { $addToSet: { tags: "wireless" } })
db.products.updateOne({ name: "Mouse" }, { $pull: { tags: "wireless" } })

// Upsert: insert if nothing matches
db.products.updateOne(
  { name: "Webcam" },
  { $set: { price: 1200 }, $setOnInsert: { stock: 0 } },
  { upsert: true }
)

// Return the updated document
db.products.findOneAndUpdate(
  { name: "Mouse", stock: { $gt: 0 } },
  { $inc: { stock: -1 } },
  { returnDocument: "after" }
)
```

### Delete

```mongosh
db.products.deleteOne({ name: "Desk" })
db.products.deleteMany({ stock: 0 })
```

Run `find()` with the same filter first. `deleteMany({})` removes everything.

### Indexes

```mongosh
db.users.createIndex({ email: 1 }, { unique: true })
db.orders.createIndex({ userId: 1, createdAt: -1 })
db.orders.find({ userId: ObjectId() }).explain("executionStats")
```

## 4. Schema Validation

### In MongoDB (`$jsonSchema`)

This is enforced by the database, whichever app writes to it.

```mongosh
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email", "role"],
      properties: {
        name:  { bsonType: "string", minLength: 2 },
        email: { bsonType: "string", pattern: "^\\S+@\\S+\\.\\S+$" },
        role:  { enum: ["customer", "admin"] },
        age:   { bsonType: "int", minimum: 13 }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

For an existing collection:

```mongosh
db.runCommand({
  collMod: "users",
  validator: { $jsonSchema: { required: ["email"] } }
})
```

`collMod` replaces the whole validator, and existing documents are not checked right away.

### In Mongoose

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema(
  {
    name: { type: String, required: [true, "Name is required"], trim: true, minlength: 2 },
    email: {
      type: String,
      required: true,
      unique: true,            // creates an index, not a validator
      lowercase: true,
      match: [/^\S+@\S+\.\S+$/, "Invalid email"]
    },
    password: { type: String, required: true, minlength: 8, select: false },
    role: { type: String, enum: ["customer", "admin"], default: "customer" },
    age: {
      type: Number,
      min: 13,
      validate: { validator: v => v == null || Number.isInteger(v), message: "Age must be a whole number" }
    },
    deletedAt: { type: Date, default: null }
  },
  { timestamps: true }
);
```

Updates skip validators unless you ask:

```js
await User.findByIdAndUpdate(id, data, { returnDocument: "after", runValidators: true });
```

## 5. Aggregation

Documents pass through stages in order. Put `$match` early so it can use indexes.

| Stage | Purpose |
|---|---|
| `$match` | filter |
| `$group` | group and compute |
| `$project` | reshape fields |
| `$sort` `$skip` `$limit` | order and page |
| `$unwind` | one document per array item |
| `$lookup` | join another collection |
| `$facet` | several pipelines at once |

Sample order:

```mongosh
db.orders.insertOne({
  userId: db.users.insertOne({ name: "Ana", email: "ana@example.com", role: "customer" }).insertedId,
  status: "paid",
  items: [{ name: "Mouse", qty: 2, price: 600 }],
  createdAt: new Date()
})
```

### Top selling products

```mongosh
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $unwind: "$items" },
  { $group: {
      _id: "$items.name",
      sold: { $sum: "$items.qty" },
      revenue: { $sum: { $multiply: ["$items.qty", "$items.price"] } }
  } },
  { $sort: { revenue: -1 } },
  { $limit: 5 }
])
```

### Join orders with users

```mongosh
db.orders.aggregate([
  { $lookup: { from: "users", localField: "userId", foreignField: "_id", as: "user" } },
  { $unwind: "$user" },
  { $project: { status: 1, "user.name": 1, "user.email": 1 } }
])
```

### Monthly sales

```mongosh
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: {
      _id: { $dateToString: { format: "%Y-%m", date: "$createdAt", timezone: "Asia/Manila" } },
      orders: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
])
```

### Paginated results with total count

```mongosh
db.products.aggregate([
  { $facet: {
      data: [{ $sort: { price: 1, _id: 1 } }, { $skip: 0 }, { $limit: 10 }],
      total: [{ $count: "count" }]
  } }
])
```

## 6. Middleware

MongoDB itself has no middleware. In web apps this usually means **Mongoose hooks** and **Express middleware**.
Add hooks to the schema **before** calling `mongoose.model()`.

### Hash passwords

```js
import bcrypt from "bcrypt";

userSchema.pre("save", async function () {
  if (!this.isModified("password")) return;
  this.password = await bcrypt.hash(this.password, 12);
});

userSchema.methods.comparePassword = function (plain) {
  return bcrypt.compare(plain, this.password);
};
```

`save` hooks do not run on `updateOne` or `findByIdAndUpdate`. Change passwords with `doc.save()`.

### Soft delete filter

```js
userSchema.pre(/^find/, function () {
  this.where({ deletedAt: null });
});
```

This does not cover `countDocuments` or `aggregate`.

### Cascade delete

```js
userSchema.post("findOneAndDelete", async function (user) {
  if (user) await mongoose.model("Order").deleteMany({ userId: user._id });
});

export const User = mongoose.model("User", userSchema);
```

### Express: validate IDs and handle errors

```js
export function validateId(req, res, next) {
  if (!mongoose.isValidObjectId(req.params.id)) {
    return res.status(400).json({ error: "Invalid ID" });
  }
  next();
}

export function errorHandler(err, req, res, next) {
  if (err.name === "ValidationError") return res.status(400).json({ error: err.message });
  if (err.code === 11000) return res.status(409).json({ error: "Already exists" });
  console.error(err);
  res.status(500).json({ error: "Server error" });
}
```

### Putting it together

Express 5 passes errors from `async` handlers to the error handler automatically.

```js
import express from "express";

await mongoose.connect(process.env.MONGODB_URI);
const app = express();
app.use(express.json());

app.post("/users", async (req, res) => {
  const { name, email, password } = req.body ?? {};   // never pass role from the client
  const user = await User.create({ name, email, password });
  res.status(201).json({ id: user._id, name: user.name, email: user.email });
});

app.get("/users/:id", validateId, async (req, res) => {
  const user = await User.findById(req.params.id).lean();
  if (!user) return res.status(404).json({ error: "Not found" });
  res.json(user);
});

app.use(errorHandler);   // register last
app.listen(3000);
```

## 7. Sanitization

Validation **rejects** bad data. Sanitization **cleans or neutralizes** input before you use it.

### NoSQL injection

A login body like this can match any user's email if passed straight into a query:

```json
{ "email": { "$ne": null }, "password": "guess" }
```

The simplest fix is to check types:

```js
app.post("/login", async (req, res) => {
  const { email, password } = req.body ?? {};
  if (typeof email !== "string" || typeof password !== "string") {
    return res.status(400).json({ error: "Invalid input" });
  }
  const user = await User.findOne({ email }).select("+password");
  if (!user || !(await user.comparePassword(password))) {
    return res.status(401).json({ error: "Wrong email or password" });
  }
  res.json({ id: user._id });   // add a session or token in a real app
});
```

Mongoose can also treat operators in a filter as plain values:

```js
await User.findOne({ email }).setOptions({ sanitizeFilter: true });
```

### Escape regex in search

```js
const escapeRegex = s => s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");

app.get("/search", async (req, res) => {
  const q = String(req.query.q ?? "").slice(0, 50);
  const products = await mongoose.connection
    .collection("products")
    .find({ name: { $regex: escapeRegex(q), $options: "i" } })
    .limit(20)
    .toArray();
  res.json(products);
});
```

### XSS (HTML in user text)

Render text with `textContent` or React's `{value}`, which escape it. If you must accept HTML, clean it (`npm install sanitize-html`):

```js
import sanitizeHtml from "sanitize-html";

const clean = sanitizeHtml(String(req.body.bio ?? ""), {
  allowedTags: ["b", "i", "p"],
  allowedAttributes: {}
});
```

## 8. Good Habits

- Keep the connection string in `.env` and out of Git.
- Don't pass `req.body` straight into queries. Pick the fields and check their types.
- Embed data that is read together; reference data that grows without limit.
- Use `.lean()` for read-only queries.
- Use transactions when several documents must change together (needs a replica set or Atlas).
