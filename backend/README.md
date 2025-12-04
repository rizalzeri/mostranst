Backend (Node.js Express) - Simple login API

How to run:
1. npm install
2. npm start
The server listens on port 4000 by default.

Endpoints:
POST /api/login
  Request JSON: { "username": "alice", "password": "password123" }
  Response: { "success": true, "user": { "id": 1, "username": "alice" } }

GET /api/health
  Response: { "status": "ok" }

testing9