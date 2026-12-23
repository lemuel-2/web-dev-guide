# `.gitignore` and `.env` Guide

For a Node (Express + React) project with MongoDB. Put these files in your project's root folder.

## `.gitignore`

Files Git should skip.

```gitignore
node_modules/
.env
.env.*
!.env.example
dist/
build/
*.log
```

## `.env`

Your private settings. Never commit this file.

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/myapp
JWT_SECRET=replace_with_a_long_random_string
```

## `.env.example`

Safe to commit, so others know what to fill in.

```env
PORT=5000
MONGODB_URI=
JWT_SECRET=
```

## How to use it

1. In your backend folder, install dotenv:

   ```bash
   npm install dotenv
   ```

2. Load it at the very top of your server file:

   ```js
   require('dotenv').config(); // ES modules: import 'dotenv/config';

   const port = process.env.PORT || 5000;
   const uri = process.env.MONGODB_URI;
   ```

3. Check before committing. `.env` should **not** appear in the list:

   ```bash
   git status
   ```

## Try it with `console.log`

1. Add test values to `.env` (use fake ones):

   ```env
   PASSWORD=mysecret123
   PORT=5000
   ```

2. Create `test.js` in the same folder:

   ```js
   require('dotenv').config({ quiet: true });

   console.log(process.env.PASSWORD);
   console.log(process.env.PORT);
   console.log(typeof process.env.PORT);
   console.log(process.env.USERNAME_APP);
   ```

3. Run it:

   ```bash
   node test.js
   ```

4. Output:

   ```text
   mysecret123
   5000
   string
   undefined
   ```

What this shows:

- Every value is a **string**, so use `Number(process.env.PORT)` if you need a number.
- A name that isn't set gives `undefined`. You can add a fallback: `process.env.USERNAME_APP || 'guest'`.
- If `PASSWORD` shows `undefined`, check that the file is named exactly `.env` (not `.env.txt`), that you saved it, and that you ran `node` from the same folder.
- Only log fake values. Remove these `console.log` lines before using real passwords.

## Watch out

- If `.env` was already committed, untrack it and commit:

  ```bash
  git rm --cached .env
  git commit -m "Stop tracking .env"
  ```

  It stays in your Git history, so change any real passwords or keys in it.
- If your backend is in its own folder, put `.env` there and run the server from that folder.
- Don't put secrets in your React app's env variables, because anyone can see them in the browser. With Vite, only names starting with `VITE_` are exposed, read with `import.meta.env.VITE_API_URL`.
