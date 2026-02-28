# Leopardo-Server

> A reference implementation server built on top of the Leopardo framework.

Leopardo-Server is a real-world HTTP server that uses the **Leopardo** framework to verify that the framework behaves correctly and can support production-style architecture similar to Express.js.

It serves as both:

- A validation that Leopardo is well-designed and functional
- A demonstration of how to build a complete server using Leopardo
- A practical example for interviews and learning purposes

---

## ✨ Purpose

Leopardo-Server exists to confirm that Leopardo can support a typical backend structure:

- Modular routing
- Middleware stacking
- Error handling flow
- Controller–Service architecture
- Graceful shutdown
- Production-ready process handling

In short:

👉 If this server works, Leopardo works.

---

## 🔧 Key Features Demonstrated from Leopardo

This project intentionally focuses on **Leopardo features**, not generic server setup.

### - Middleware Pipeline

Uses Leopardo's middleware system exactly like Express:

```js
app.use('/api', routes);
app.use(notFound);
app.use(errorHandler);
```

Demonstrates:

- Ordered middleware execution
- Prefix-based mounting
- Global middleware
- Error-handling middleware
- Final fallback handlers

---

### - Router System

Uses Leopardo's built-in Router factory for modular routing.

```js
const { Router } = require('leopardo');
const router = Router();

router.get('/', controller.getUsers);
router.post('/', controller.createUser);
```

Routers are nested:

```
/api → users router → controllers
```

This confirms Leopardo supports hierarchical routing similar to Express.

---

### - Route Handling

Standard REST-style endpoints:

- GET /api/users
- POST /api/users

Handled through controllers using Leopardo request/response objects.

---

### - Response Utilities

Uses Leopardo response helpers:

```js
res.status(201).json(user);
res.json(users);
```

Confirms proper status handling and JSON responses.

---

### - Request Utilities

Uses parsed request path provided by Leopardo:

```js
req.path
```

Required for routing, middleware matching, and error reporting.

---

## 🧠 Custom Middleware Implementations

Since Leopardo currently does not include built-in middleware like `express.json()`, this server implements its own.

### 🧾 Custom JSON Body Parser

Parses incoming JSON requests manually using Node.js streams.

Key behaviors:

- Only parses `application/json`
- Enforces size limit (1 MB)
- Handles malformed JSON
- Protects against oversized payloads
- Attaches parsed data to `req.body`

This demonstrates how Express-style middleware can be recreated using Leopardo.

---

## 🔮 Why This Project Matters

This server proves that Leopardo can support:

✅ Express-style development patterns  
✅ Modular architecture  
✅ Middleware chaining  
✅ Nested routing  
✅ Error propagation  
✅ Production-like server lifecycle  

It demonstrates practical backend engineering skills beyond framework usage.

---

## 📄 License

MIT License

---

## 👤 Author

Built by Alex Chen as a validation project for the Leopardo framework.
