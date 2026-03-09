# Node.js, Express & MongoDB – API Development Guide

## Frontend vs Backend  

【125†embed_image】 *Figure: A basic client-server model. Clients (browsers or apps) send requests to a server over the Internet.* The **frontend** (client) is the user interface that runs in the browser (HTML/CSS/JS). The **backend** (server) is the hidden code and database logic running on a server. The backend handles data processing, storage, and business logic, and is secure and not visible to users. Key points:

- **Frontend (Client):** UI layer in the browser; sends HTTP requests.  
- **Backend (Server):** Server-side application; processes requests and accesses the database.  
- **Security:** Backend code and database are hidden behind servers; frontend code can be seen by users.  

## API Basics  

- **What is an API?** A set of rules/endpoints for client-server communication. Clients make HTTP requests (URLs + methods) and servers respond with data (usually JSON).  
- **API Types:**  
  - *RESTful API:* Uses standard HTTP methods (GET, POST, etc.) on resource URLs (e.g. `/users`).  
  - *GraphQL API:* A single endpoint where clients query exactly the data they need.  
  - *SOAP:* An older XML-based API protocol (less common today).  
- **HTTP Methods (CRUD):**  
  - **GET:** Retrieve/read data.  
  - **POST:** Create new data.  
  - **PUT:** Update/replace an entire resource.  
  - **PATCH:** Modify part of a resource.  
  - **DELETE:** Remove data.  
- **Status Codes:**  
  - `200 OK` – Request succeeded (data returned).  
  - `201 Created` – New resource created.  
  - `400 Bad Request` – Invalid client request (e.g. bad input).  
  - `401 Unauthorized` – Authentication required/failed.  
  - `404 Not Found` – Endpoint or data not found.  
  - `500 Internal Server Error` – Server-side error.  
- **Example (Postal API):** For instance, an API to fetch postal PIN code information. A request like `GET /pin/123456` could return JSON details about that area’s post office.  

## Designing a REST API  

- **Identify Resources:** Determine entities (e.g. User, Product) and their data fields.  
- **CRUD Endpoints:** Plan endpoints and HTTP methods. E.g. for a User resource:  
  - `POST /users` – Create a new user.  
  - `GET /users` – List all users.  
  - `GET /users/:id` – Get a specific user.  
  - `PUT/PATCH /users/:id` – Update a user.  
  - `DELETE /users/:id` – Delete a user.  
- **Structure:** Use clear, plural-named routes (e.g. `/users` not `/getUser`). Follow REST conventions.  
- **Features:** The API should allow Create, Read, Update, and Delete operations on resources.  

## Node.js Basics  

【140†embed_image】 *Figure: Node.js logo.* Node.js is a JavaScript runtime for the server, built on Chrome’s V8 engine. It allows running JS outside the browser and is cross-platform. Key facts:

- **What:** A runtime that executes JavaScript on the backend.  
- **Installation:** Download from nodejs.org or use a package manager. After installing, run `node -v` to verify.  
- **Node vs Browser:** Node has no `window` or DOM. Instead, it provides modules like `fs` (file system) and `http`. You can use ES2020+ features without worrying about browser compatibility.  

## Modules & Import/Export  

- **Modules:** Code files that group related functionality. Node has built-in modules (e.g. `fs`, `http`), third-party modules (from npm), and your own modules.  
- **CommonJS (`require`):** The classic Node module system. Example:
  ```js
  const express = require('express');
  module.exports = function() { /* ... */ };
  ```
- **ES Modules (`import`):** Modern JS modules (supported in Node with `"type": "module"` in package.json). Examples:
  ```js
  import express from 'express';
  export function myFunc() { /* ... */ }
  ```
- **Why Import/Export:** Using `import`/`export` (ESM) is a more modern syntax and works in frontend code too. To use `import` in Node, set `"type": "module"` or use `.mjs` files.  
- **Example Usage:**  
  - Using **require** (CommonJS):
    ```js
    const fs = require('fs');
    const data = fs.readFileSync('file.txt', 'utf8');
    ```
  - Using **import** (ES Module):
    ```js
    import fs from 'fs';
    const data = await fs.promises.readFile('file.txt', 'utf8');
    ```

## Initializing a Node.js Project  

- **npm init:** In your project folder, run `npm init` and answer prompts to create `package.json`. Or use `npm init -y` for defaults.  
- **package.json:** Tracks project info and dependencies. After installing modules, they are listed here. Example:
  ```json
  {
    "name": "myapi",
    "version": "1.0.0",
    "type": "module",
    "dependencies": {
      "express": "^4.17.1",
      "mongoose": "^5.13.8"
    }
  }
  ```
- **Dependencies:** Install libraries with `npm install express mongoose`, etc. This updates `package.json` and creates `node_modules/`.  

## Client, Server & Port  

- **Client:** The entity making requests (e.g. a web browser or mobile app). It sends HTTP requests to the server’s API.  
- **Server:** The program (running on a machine) that listens for requests and responds. In our case, a Node/Express app is the server.  
- **Port:** A number that identifies a network endpoint on a host (like channel). Commonly `:3000` or `:80`. Servers listen on a port (e.g. `app.listen(3000)`), and clients must include this port in the URL (e.g. `http://localhost:3000`). Each port can run a different service.  

## Express.js Web Framework  

- **What:** Express is a popular, minimal web framework for Node.js. It simplifies building APIs and web apps.  
- **Why:** Express provides easy routing and middleware. It has many HTTP utility methods, making API creation quick and straightforward.  
- **Setup:** Install with `npm install express`. Then:
  ```js
  import express from 'express'; // or const express = require('express');
  const app = express();
  app.use(express.json()); // Parse JSON bodies

  app.get('/', (req, res) => res.send('Hello World!'));
  app.listen(3000, () => console.log('Server running on port 3000'));
  ```
- **Routing:** Define endpoints with methods:
  - `app.get('/api/items', ...)` to handle GET on `/api/items`.
  - `app.post('/api/items', ...)` to handle POST, etc.
  - Use `req.params` for URL parameters (`/users/:id`) and `req.query` for query string (`?search=term`).  

## Request Body Parsing  

- **JSON Middleware:** To read JSON payloads, use `app.use(express.json())`. This populates `req.body` with the parsed JSON.  
- **Example:** If you send `{ "name": "Alice" }` in the POST body, then `req.body.name` will be `"Alice"`. Without the JSON middleware, `req.body` is undefined.  

## API Testing (Postman)  

- Use tools like [Postman](https://postman.com) to test your API endpoints. Send HTTP requests (GET, POST, etc.) with sample data and verify the responses and status codes. This helps ensure your API works correctly.  

## Databases (SQL vs NoSQL)  

- **SQL Databases:** Relational, structured with tables and rows (e.g. MySQL, PostgreSQL). Use SQL queries for data. Good for structured data and complex joins.  
- **NoSQL Databases:** Non-relational, store data in flexible formats (e.g. JSON documents). Example: MongoDB. Good for rapidly changing schemas and horizontal scaling.  

## MongoDB & Mongoose  

【147†embed_image】 *Figure: MongoDB logo.* MongoDB is a NoSQL database that stores data as JSON-like documents. It scales easily and allows flexible data models.  

- **Mongoose:** A Node.js library for MongoDB. It provides schemas and models for your data. You define a schema and get an object model to work with. Mongoose also handles validation and querying.  
- **Setup:** Install with `npm install mongoose`. Example connection:
  ```js
  import mongoose from 'mongoose';
  await mongoose.connect('mongodb://127.0.0.1:27017/myapp');
  ```
- **Schemas & Models:** Define a schema and create a model:
  ```js
  const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    password: String
  });
  const User = mongoose.model('User', userSchema);
  ```

## Building a REST API (Example)  

1. **Initialize:** Run `npm init` and install libs (`express`, `mongoose`).  
2. **Single-file Code:** (For demonstration; real projects should use MVC structure)
   ```js
   import express from 'express';
   import mongoose from 'mongoose';
   const app = express();
   app.use(express.json());

   // Connect to MongoDB
   mongoose.connect('mongodb://127.0.0.1:27017/myapp');

   // User schema/model
   const userSchema = new mongoose.Schema({
     name: String, email: String, password: String
   });
   const User = mongoose.model('User', userSchema);

   // Create user
   app.post('/users', async (req, res) => {
     const user = new User(req.body);
     await user.save();
     res.status(201).json(user);
   });

   // Read all users
   app.get('/users', async (req, res) => {
     const users = await User.find();
     res.json(users);
   });

   // Read one user
   app.get('/users/:id', async (req, res) => {
     const user = await User.findById(req.params.id);
     if (!user) return res.status(404).send('Not found');
     res.json(user);
   });

   // Update user
   app.put('/users/:id', async (req, res) => {
     const user = await User.findByIdAndUpdate(req.params.id, req.body, { new: true });
     if (!user) return res.status(404).send('Not found');
     res.json(user);
   });

   // Delete user
   app.delete('/users/:id', async (req, res) => {
     const user = await User.findByIdAndDelete(req.params.id);
     if (!user) return res.status(404).send('Not found');
     res.sendStatus(204);
   });

   app.listen(3000, () => console.log('Server running on port 3000'));
   ```
3. **Run:** Save as `app.js` and execute `node app.js`. Test endpoints (e.g. with Postman).  

## MVC Project Structure  

- **Why MVC:** Separating code into Models, Views, and Controllers (MVC) makes it organized and maintainable.  
- **Folders:**  
  - `models/` – database schemas (e.g. `User.js`).  
  - `controllers/` – functions handling requests (e.g. `userController.js`).  
  - `routes/` – define routes linking to controllers (e.g. `userRoutes.js`).  
  - `config/` – setup files (e.g. database connection).  
- **Example MVC Code:**  
  *routes/userRoutes.js*:
  ```js
  import express from 'express';
  import { getUser, createUser } from './controllers/userController.js';
  const router = express.Router();
  router.get('/users/:id', getUser);
  router.post('/users', createUser);
  export default router;
  ```
  *controllers/userController.js*:
  ```js
  import User from '../models/User.js';
  export async function getUser(req, res) {
    const user = await User.findById(req.params.id);
    if (!user) return res.status(404).send('Not found');
    res.json(user);
  }
  export async function createUser(req, res) {
    const user = new User(req.body);
    await user.save();
    res.status(201).json(user);
  }
  ```  

## Pagination & Searching (Code)  

- **Pagination Example:**  
  ```js
  app.get('/items', async (req, res) => {
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 10;
    const skip = (page - 1) * limit;
    const items = await Item.find().skip(skip).limit(limit);
    res.json(items);
  });
  ```
- **Searching Example:** (with a text query)
  ```js
  app.get('/items/search', async (req, res) => {
    const term = req.query.term || '';
    const items = await Item.find({ name: new RegExp(term, 'i') });
    res.json(items);
  });
  ```
- **Combined Pagination & Search:**  
  ```js
  app.get('/items', async (req, res) => {
    const { page = 1, limit = 10, search = '' } = req.query;
    const query = search ? { name: new RegExp(search, 'i') } : {};
    const items = await Item.find(query)
      .skip((page - 1) * limit)
      .limit(parseInt(limit));
    res.json(items);
  });
  ```

## Authentication & Security  

- **JWT Authentication:** After user login, generate a JWT (JSON Web Token) and send it to the client. Example using `jsonwebtoken`:
  ```js
  import jwt from 'jsonwebtoken';
  const token = jwt.sign({ id: user._id }, 'yourSecretKey', { expiresIn: '1h' });
  res.json({ token });
  ```
- **Protecting Routes:** Use middleware to verify JWT on each request. For example:
  ```js
  import jwt from 'jsonwebtoken';
  function authMiddleware(req, res, next) {
    const authHeader = req.headers.authorization;
    if (!authHeader) return res.status(401).send('No token');
    const token = authHeader.split(' ')[1];
    try {
      const payload = jwt.verify(token, 'yourSecretKey');
      req.userId = payload.id;
      next();
    } catch (err) {
      res.status(401).send('Invalid token');
    }
  }
  app.use('/users', authMiddleware); // Protect /users routes
  ```
- **Role-Based Access:** Include user roles in JWT payload or database, and check permissions in middleware (e.g. only allow admin users to access certain endpoints).  
- **Password Hashing:** Never store plaintext passwords. Use bcrypt:  
  ```js
  import bcrypt from 'bcryptjs';
  const salt = await bcrypt.genSalt(10);
  const hash = await bcrypt.hash(password, salt);
  // Store `hash` in database.
  // To verify:
  const isValid = await bcrypt.compare(inputPassword, hash);
  ```  

## Caching (Advanced)  

- **Why Cache:** Improves performance by storing responses. For example, use Redis or in-memory cache to save results of expensive DB queries.  
- **Simple Example:** (Using `node-cache`)
  ```js
  import NodeCache from 'node-cache';
  const cache = new NodeCache({ stdTTL: 100 }); // expire in 100s

  app.get('/data', async (req, res) => {
    const key = 'someUniqueKey';
    const cached = cache.get(key);
    if (cached) {
      return res.json(cached); // Serve from cache
    }
    const data = await fetchFromDatabaseOrAPI();
    cache.set(key, data);
    res.json(data);
  });
  ```  
- Caching drastically reduces database load and latency for repeat requests.  

## Further Reading & Resources  

- **Official Documentation:** Node.js docs, Express docs, MongoDB docs.  
- **Tutorials:** Look for updated tutorials on REST APIs with Node/Express/MongoDB for more examples and best practices.  

*Note:* These concise notes cover the key concepts and include example code for clarity.  

