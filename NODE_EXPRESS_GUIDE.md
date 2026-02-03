# Node.js / Express - REST API for iOS Apps

Complete guide to building a REST API backend for iOS applications using Node.js and Express.

---

## Table of Contents
1. [Setup & Installation](#setup--installation)
2. [Basic Express Server](#basic-express-server)
3. [REST API Endpoints](#rest-api-endpoints)
4. [Database Integration (MongoDB)](#database-integration-mongodb)
5. [Authentication & JWT](#authentication--jwt)
6. [Error Handling](#error-handling)
7. [Testing Your API](#testing-your-api)
8. [Connecting from iOS](#connecting-from-ios)
9. [Deployment](#deployment)

---

## Setup & Installation

### Prerequisites

Install Node.js from [nodejs.org](https://nodejs.org)

### Create Project

```bash
# Create directory
mkdir ios-api-server
cd ios-api-server

# Initialize project
npm init -y

# Install dependencies
npm install express
npm install --save-dev nodemon

# Optional (we'll use later)
npm install mongoose      # MongoDB
npm install jsonwebtoken  # JWT authentication
npm install bcrypt        # Password hashing
npm install cors          # CORS support
npm install dotenv        # Environment variables
```

### Project Structure

```
ios-api-server/
├── node_modules/
├── src/
│   ├── routes/
│   │   ├── auth.js
│   │   ├── users.js
│   │   └── posts.js
│   ├── models/
│   │   ├── User.js
│   │   └── Post.js
│   ├── middleware/
│   │   └── auth.js
│   └── server.js
├── .env
├── .gitignore
└── package.json
```

### package.json Scripts

```json
{
  "name": "ios-api-server",
  "version": "1.0.0",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.0.0",
    "jsonwebtoken": "^9.0.0",
    "bcrypt": "^5.1.0",
    "cors": "^2.8.5",
    "dotenv": "^16.0.3"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}
```

---

## Basic Express Server

### Simple Server (server.js)

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

// Middleware
app.use(express.json()); // Parse JSON bodies

// Basic route
app.get('/', (req, res) => {
  res.json({ message: 'Welcome to iOS API' });
});

// Start server
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

**Run it:**
```bash
npm run dev
```

**Test it:**
```bash
curl http://localhost:3000
# Response: {"message":"Welcome to iOS API"}
```

---

## REST API Endpoints

### CRUD Operations

**GET - Read All**
```javascript
const posts = [
  { id: 1, title: 'First Post', content: 'Hello World' },
  { id: 2, title: 'Second Post', content: 'Another post' }
];

app.get('/api/posts', (req, res) => {
  res.json(posts);
});
```

**GET - Read One**
```javascript
app.get('/api/posts/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const post = posts.find(p => p.id === id);
  
  if (!post) {
    return res.status(404).json({ error: 'Post not found' });
  }
  
  res.json(post);
});
```

**POST - Create**
```javascript
app.post('/api/posts', (req, res) => {
  const { title, content } = req.body;
  
  // Validation
  if (!title || !content) {
    return res.status(400).json({ error: 'Title and content required' });
  }
  
  const newPost = {
    id: posts.length + 1,
    title,
    content,
    createdAt: new Date()
  };
  
  posts.push(newPost);
  res.status(201).json(newPost);
});
```

**PUT - Update**
```javascript
app.put('/api/posts/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const { title, content } = req.body;
  
  const postIndex = posts.findIndex(p => p.id === id);
  
  if (postIndex === -1) {
    return res.status(404).json({ error: 'Post not found' });
  }
  
  posts[postIndex] = {
    ...posts[postIndex],
    title: title || posts[postIndex].title,
    content: content || posts[postIndex].content,
    updatedAt: new Date()
  };
  
  res.json(posts[postIndex]);
});
```

**DELETE - Delete**
```javascript
app.delete('/api/posts/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const postIndex = posts.findIndex(p => p.id === id);
  
  if (postIndex === -1) {
    return res.status(404).json({ error: 'Post not found' });
  }
  
  posts.splice(postIndex, 1);
  res.status(204).send();
});
```

### Complete Posts API (src/routes/posts.js)

```javascript
const express = require('express');
const router = express.Router();

let posts = [];
let nextId = 1;

// GET all posts
router.get('/', (req, res) => {
  res.json(posts);
});

// GET single post
router.get('/:id', (req, res) => {
  const post = posts.find(p => p.id === parseInt(req.params.id));
  if (!post) {
    return res.status(404).json({ error: 'Post not found' });
  }
  res.json(post);
});

// CREATE post
router.post('/', (req, res) => {
  const { title, content, userId } = req.body;
  
  if (!title || !content) {
    return res.status(400).json({ error: 'Title and content required' });
  }
  
  const newPost = {
    id: nextId++,
    title,
    content,
    userId: userId || 1,
    createdAt: new Date().toISOString()
  };
  
  posts.push(newPost);
  res.status(201).json(newPost);
});

// UPDATE post
router.put('/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const { title, content } = req.body;
  
  const postIndex = posts.findIndex(p => p.id === id);
  
  if (postIndex === -1) {
    return res.status(404).json({ error: 'Post not found' });
  }
  
  posts[postIndex] = {
    ...posts[postIndex],
    title: title || posts[postIndex].title,
    content: content || posts[postIndex].content,
    updatedAt: new Date().toISOString()
  };
  
  res.json(posts[postIndex]);
});

// DELETE post
router.delete('/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const postIndex = posts.findIndex(p => p.id === id);
  
  if (postIndex === -1) {
    return res.status(404).json({ error: 'Post not found' });
  }
  
  posts.splice(postIndex, 1);
  res.status(204).send();
});

module.exports = router;
```

### Using Routes in Server

```javascript
const express = require('express');
const cors = require('cors');
const postsRouter = require('./routes/posts');

const app = express();
const PORT = 3000;

// Middleware
app.use(cors()); // Enable CORS for iOS
app.use(express.json());

// Routes
app.use('/api/posts', postsRouter);

// Start server
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

---

## Database Integration (MongoDB)

### Setup MongoDB

**Install MongoDB locally or use MongoDB Atlas (cloud)**

### Environment Variables (.env)

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/ios_app
JWT_SECRET=your_secret_key_here
```

### Connect to MongoDB (src/server.js)

```javascript
require('dotenv').config();
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(cors());
app.use(express.json());

// Connect to MongoDB
mongoose.connect(process.env.MONGODB_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true
})
.then(() => console.log('Connected to MongoDB'))
.catch(err => console.error('MongoDB connection error:', err));

// Routes (we'll add these next)

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

### User Model (src/models/User.js)

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  username: {
    type: String,
    required: true,
    unique: true,
    trim: true,
    minlength: 3
  },
  email: {
    type: String,
    required: true,
    unique: true,
    trim: true,
    lowercase: true
  },
  password: {
    type: String,
    required: true,
    minlength: 6
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
});

module.exports = mongoose.model('User', userSchema);
```

### Post Model (src/models/Post.js)

```javascript
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
    trim: true
  },
  content: {
    type: String,
    required: true
  },
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
});

module.exports = mongoose.model('Post', postSchema);
```

### Posts Routes with MongoDB (src/routes/posts.js)

```javascript
const express = require('express');
const router = express.Router();
const Post = require('../models/Post');

// GET all posts
router.get('/', async (req, res) => {
  try {
    const posts = await Post.find().populate('userId', 'username email');
    res.json(posts);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// GET single post
router.get('/:id', async (req, res) => {
  try {
    const post = await Post.findById(req.params.id).populate('userId', 'username email');
    
    if (!post) {
      return res.status(404).json({ error: 'Post not found' });
    }
    
    res.json(post);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// CREATE post
router.post('/', async (req, res) => {
  try {
    const { title, content, userId } = req.body;
    
    const post = new Post({
      title,
      content,
      userId
    });
    
    const savedPost = await post.save();
    res.status(201).json(savedPost);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// UPDATE post
router.put('/:id', async (req, res) => {
  try {
    const { title, content } = req.body;
    
    const post = await Post.findByIdAndUpdate(
      req.params.id,
      { title, content, updatedAt: Date.now() },
      { new: true, runValidators: true }
    );
    
    if (!post) {
      return res.status(404).json({ error: 'Post not found' });
    }
    
    res.json(post);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// DELETE post
router.delete('/:id', async (req, res) => {
  try {
    const post = await Post.findByIdAndDelete(req.params.id);
    
    if (!post) {
      return res.status(404).json({ error: 'Post not found' });
    }
    
    res.status(204).send();
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

module.exports = router;
```

---

## Authentication & JWT

### Auth Middleware (src/middleware/auth.js)

```javascript
const jwt = require('jsonwebtoken');

module.exports = function(req, res, next) {
  // Get token from header
  const token = req.header('Authorization')?.replace('Bearer ', '');
  
  if (!token) {
    return res.status(401).json({ error: 'No token, authorization denied' });
  }
  
  try {
    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(401).json({ error: 'Token is not valid' });
  }
};
```

### Auth Routes (src/routes/auth.js)

```javascript
const express = require('express');
const router = express.Router();
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
const User = require('../models/User');

// REGISTER
router.post('/register', async (req, res) => {
  try {
    const { username, email, password } = req.body;
    
    // Check if user exists
    let user = await User.findOne({ email });
    if (user) {
      return res.status(400).json({ error: 'User already exists' });
    }
    
    // Hash password
    const salt = await bcrypt.genSalt(10);
    const hashedPassword = await bcrypt.hash(password, salt);
    
    // Create user
    user = new User({
      username,
      email,
      password: hashedPassword
    });
    
    await user.save();
    
    // Create JWT
    const token = jwt.sign(
      { userId: user._id },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );
    
    res.status(201).json({
      token,
      user: {
        id: user._id,
        username: user.username,
        email: user.email
      }
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// LOGIN
router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    // Check if user exists
    const user = await User.findOne({ email });
    if (!user) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }
    
    // Verify password
    const isMatch = await bcrypt.compare(password, user.password);
    if (!isMatch) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }
    
    // Create JWT
    const token = jwt.sign(
      { userId: user._id },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );
    
    res.json({
      token,
      user: {
        id: user._id,
        username: user.username,
        email: user.email
      }
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// GET current user (protected route)
router.get('/me', require('../middleware/auth'), async (req, res) => {
  try {
    const user = await User.findById(req.user.userId).select('-password');
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

module.exports = router;
```

### Protected Routes

```javascript
const auth = require('./middleware/auth');

// Only authenticated users can create posts
router.post('/', auth, async (req, res) => {
  try {
    const { title, content } = req.body;
    
    const post = new Post({
      title,
      content,
      userId: req.user.userId // From JWT token
    });
    
    const savedPost = await post.save();
    res.status(201).json(savedPost);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});
```

---

## Error Handling

### Centralized Error Handler

```javascript
// Error handling middleware (add at the end)
app.use((err, req, res, next) => {
  console.error(err.stack);
  
  res.status(err.status || 500).json({
    error: {
      message: err.message || 'Internal Server Error',
      status: err.status || 500
    }
  });
});

// 404 handler
app.use((req, res) => {
  res.status(404).json({ error: 'Route not found' });
});
```

### Custom Error Class

```javascript
class AppError extends Error {
  constructor(message, status) {
    super(message);
    this.status = status;
  }
}

// Usage
if (!user) {
  throw new AppError('User not found', 404);
}
```

---

## Testing Your API

### Using cURL

```bash
# GET all posts
curl http://localhost:3000/api/posts

# GET single post
curl http://localhost:3000/api/posts/1

# POST create post
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Post","content":"This is a test"}'

# PUT update post
curl -X PUT http://localhost:3000/api/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated Title"}'

# DELETE post
curl -X DELETE http://localhost:3000/api/posts/1

# Register user
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"password123"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Protected route (with token)
curl http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Using Postman

1. Download Postman
2. Create new request
3. Set method (GET, POST, etc.)
4. Enter URL: `http://localhost:3000/api/posts`
5. For POST/PUT, add JSON body
6. Send request

---

## Connecting from iOS

### Swift Network Service

```swift
class APIService {
    static let shared = APIService()
    private let baseURL = "http://localhost:3000/api"
    
    private init() {}
    
    // Fetch all posts
    func fetchPosts() async throws -> [Post] {
        guard let url = URL(string: "\(baseURL)/posts") else {
            throw NetworkError.invalidURL
        }
        
        let (data, _) = try await URLSession.shared.data(from: url)
        let posts = try JSONDecoder().decode([Post].self, from: data)
        return posts
    }
    
    // Create post
    func createPost(title: String, content: String, token: String) async throws -> Post {
        guard let url = URL(string: "\(baseURL)/posts") else {
            throw NetworkError.invalidURL
        }
        
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        
        let body: [String: Any] = [
            "title": title,
            "content": content
        ]
        request.httpBody = try JSONSerialization.data(withJSONObject: body)
        
        let (data, _) = try await URLSession.shared.data(for: request)
        let post = try JSONDecoder().decode(Post.self, from: data)
        return post
    }
    
    // Login
    func login(email: String, password: String) async throws -> AuthResponse {
        guard let url = URL(string: "\(baseURL)/auth/login") else {
            throw NetworkError.invalidURL
        }
        
        var request = URLRequest(url: url)
        request.httpMethod = "POST"
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        
        let body: [String: Any] = [
            "email": email,
            "password": password
        ]
        request.httpBody = try JSONSerialization.data(withJSONObject: body)
        
        let (data, _) = try await URLSession.shared.data(for: request)
        let response = try JSONDecoder().decode(AuthResponse.self, from: data)
        return response
    }
}

// Models
struct Post: Codable {
    let id: String?
    let title: String
    let content: String
    let userId: String
    let createdAt: String?
}

struct AuthResponse: Codable {
    let token: String
    let user: User
}

struct User: Codable {
    let id: String
    let username: String
    let email: String
}
```

---

## Deployment

### Deploy to Heroku

```bash
# Install Heroku CLI
# Login
heroku login

# Create app
heroku create your-app-name

# Add MongoDB (if using Atlas, skip this)
heroku addons:create mongolab:sandbox

# Set environment variables
heroku config:set JWT_SECRET=your_secret_key

# Deploy
git push heroku main

# View logs
heroku logs --tail
```

### Deploy to Railway

1. Go to railway.app
2. Connect GitHub repo
3. Add environment variables
4. Deploy automatically

### Production Considerations

```javascript
// Add security headers
const helmet = require('helmet');
app.use(helmet());

// Rate limiting
const rateLimit = require('express-rate-limit');
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});
app.use('/api/', limiter);

// Compression
const compression = require('compression');
app.use(compression());
```

---

## Complete Server Example

```javascript
// src/server.js
require('dotenv').config();
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');

const authRoutes = require('./routes/auth');
const postsRoutes = require('./routes/posts');

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(cors());
app.use(express.json());

// Connect to MongoDB
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB error:', err));

// Routes
app.get('/', (req, res) => {
  res.json({ message: 'iOS API Server' });
});

app.use('/api/auth', authRoutes);
app.use('/api/posts', postsRoutes);

// Error handling
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: err.message });
});

// Start server
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

---

## Quick Reference

### HTTP Status Codes

- 200 - OK
- 201 - Created
- 204 - No Content
- 400 - Bad Request
- 401 - Unauthorized
- 404 - Not Found
- 500 - Internal Server Error

### Common Headers

```javascript
// JSON
'Content-Type': 'application/json'

// Authentication
'Authorization': 'Bearer TOKEN'

// CORS
'Access-Control-Allow-Origin': '*'
```

### Environment Variables

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/dbname
JWT_SECRET=your_secret_key
NODE_ENV=production
```

---

This gives you a complete backend API for your iOS apps!
