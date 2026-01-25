# 🤖 Hiriya Chatbot Backend

<div align="center">

![Hiriya Chatbot Screenshot](./hero.png)

[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?style=for-the-badge&logo=github)](https://github.com/natnaelesk/hiriya_Chatbot_Backend)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green?style=for-the-badge&logo=node.js)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.18-black?style=for-the-badge&logo=express)](https://expressjs.com/)
[![Railway](https://img.shields.io/badge/Deployed%20on-Railway-blue?style=for-the-badge&logo=railway)](https://rag-server-production.up.railway.app)

**RAG-Powered Backend API for Ambo University Chatbot**

Built with **Node.js** and **Express.js** • Powered by **@xenova/transformers** for semantic embeddings

[Live Demo](https://hiriya-chat-bot.vercel.app) • [API Health Check](https://rag-server-production.up.railway.app/api/health) • [Documentation](#-api-documentation)

</div>

---

> **Note:** This backend is built with **Node.js** and **Express.js** (JavaScript/ES6), not Python frameworks like FastAPI or Django. The RAG system uses `@xenova/transformers`, a JavaScript port of Hugging Face transformers that runs entirely in Node.js.

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [🏗️ Architecture](#️-architecture)
- [🚀 Quick Start](#-quick-start)
- [📦 Installation](#-installation)
- [⚙️ Configuration](#️-configuration)
- [🔌 API Documentation](#-api-documentation)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🌐 Deployment](#-deployment)
- [🤝 Contributing](#-contributing)
- [📝 License](#-license)

---

## ✨ Features

- 🧠 **RAG (Retrieval-Augmented Generation)** - Semantic search powered by `Xenova/all-MiniLM-L6-v2` transformer model
- 🔍 **Hybrid Search** - Combines vector similarity (cosine) and keyword matching for accurate results
- 📚 **Knowledge Base** - Comprehensive JSON-based database of Ambo University Q&A information
- 🎯 **Smart Context Retrieval** - Retrieves top-K relevant chunks from university knowledge base
- 🚀 **Fast & Efficient** - In-memory vector store with optimized cosine similarity calculations
- 🌐 **CORS Enabled** - Configured for Vercel frontend and local development
- 🏥 **Health Monitoring** - Built-in health check endpoint with RAG initialization status
- 📊 **Source Attribution** - Returns sources with relevance scores and metadata
- ⚡ **ES6 Modules** - Modern JavaScript with native import/export syntax

---

## 🏗️ Architecture

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Frontend  │ ──────> │   Express    │ ──────> │     RAG     │
│  (Vercel)   │         │    Server    │         │   System    │
└─────────────┘         └──────────────┘         └─────────────┘
                               │                         │
                               │                         ▼
                               │                  ┌──────────────┐
                               │                  │   Vector     │
                               │                  │    Store     │
                               │                  └──────────────┘
                               │                         │
                               ▼                         ▼
                        ┌──────────────┐         ┌──────────────┐
                        │  Knowledge   │         │  Embeddings  │
                        │     Base     │         │ (@xenova)    │
                        └──────────────┘         └──────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18+ 
- **npm** or **yarn**
- **Git**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/natnaelesk/hiriya_Chatbot_Backend.git
   cd hiriya_Chatbot_Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   npm start
   ```

4. **Verify it's running**
   ```bash
   curl http://localhost:3001/api/health
   ```

The server will start on `http://localhost:3001` (or the port specified in `PORT` environment variable).

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file (optional):

```env
PORT=3001
NODE_ENV=production
```

### CORS Configuration

The server is configured to allow requests from:

- `https://hiriya-chat-bot.vercel.app` (Production Frontend)
- `https://rag-server-production.up.railway.app` (Railway Deployment)
- `http://localhost:5173` (Local Vite Dev Server)
- `http://localhost:3000` (Local Development)

To add more origins, edit `server.js`:

```javascript
const allowedOrigins = [
  'https://your-frontend-domain.com',
  // ... existing origins
];
```

---

## 🔌 API Documentation

### Base URL

- **Production**: `https://rag-server-production.up.railway.app`
- **Local**: `http://localhost:3001`

### Endpoints

#### 1. **Health Check**

Check if the server and RAG system are operational.

```http
GET /api/health
```

**Response:**
```json
{
  "status": "ok",
  "ragInitialized": true,
  "timestamp": "2024-01-15T10:30:00.000Z",
  "message": "Hiriya RAG Server for Ambo University",
  "endpoints": {
    "query": "POST /api/rag/query",
    "health": "GET /api/health"
  }
}
```

**Try it:**
```bash
curl https://rag-server-production.up.railway.app/api/health
```

---

#### 2. **Query Endpoint**

Query the RAG system with a question about Ambo University.

```http
POST /api/rag/query
Content-Type: application/json
```

**Request Body:**
```json
{
  "query": "What programs are available at Woliso Campus?"
}
```

**Response:**
```json
{
  "success": true,
  "retrievedContext": "[Source: knowledge.json | Topic: Academic Programs]...",
  "sources": [
    {
      "type": "academic",
      "topic": "Academic Programs",
      "campus": "Woliso",
      "place": null,
      "score": "0.892"
    }
  ],
  "stats": {
    "chunks": 150,
    "indexed": true,
    "dimensions": 384
  },
  "processedAt": "2024-01-15T10:30:00.000Z"
}
```

**Example with cURL:**
```bash
curl -X POST https://rag-server-production.up.railway.app/api/rag/query \
  -H "Content-Type: application/json" \
  -d '{"query": "What is Ambo University?"}'
```

**Example with JavaScript:**
```javascript
const response = await fetch('https://rag-server-production.up.railway.app/api/rag/query', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    query: 'What programs are available at Woliso Campus?'
  })
});

const data = await response.json();
console.log(data);
```

---

#### 3. **Root Endpoint**

Get basic information about the API.

```http
GET /
```

**Response:**
```json
{
  "service": "Hiriya RAG Server",
  "university": "Ambo University, Ethiopia",
  "version": "1.0.0",
  "status": "operational",
  "endpoints": {
    "health": "GET /api/health",
    "query": "POST /api/rag/query"
  },
  "frontend": "https://hiriya-chat-bot.vercel.app",
  "documentation": "Contact developer club for support"
}
```

---

## 🛠️ Tech Stack

### Backend Framework
| Technology | Purpose | Version |
|------------|---------|---------|
| **Node.js** | JavaScript Runtime Environment | 18+ |
| **Express.js** | Web Framework & API Server | 4.18.2 |
| **CORS** | Cross-Origin Resource Sharing | 2.8.5 |

### AI/ML Libraries
| Technology | Purpose | Details |
|------------|---------|---------|
| **@xenova/transformers** | Transformer Models for Embeddings | Uses `Xenova/all-MiniLM-L6-v2` model |
| **Custom Vector Store** | Semantic Search & Similarity | Cosine similarity with hybrid search |

### Core Features
- **ES6 Modules** - Modern JavaScript imports/exports
- **In-Memory Vector Store** - Fast semantic search without external DB
- **Hybrid Search** - Combines vector similarity + keyword matching
- **384-Dimensional Embeddings** - High-quality semantic representations

---

## 📁 Project Structure

```
hiriya_Chatbot_Backend/
│
├── 📂 data/                    # Knowledge base data
│   ├── knowledge.json          # University Q&A knowledge base
│   ├── locations.json          # Campus and location data
│   └── ambo-logo.png          # University logo
│
├── 📂 rag/                     # RAG system modules
│   ├── index.js               # Main RAG class and exports
│   ├── documentLoader.js      # Loads and chunks documents
│   ├── embedder.js            # Text embedding generation
│   ├── vectorStore.js         # Vector storage and search
│   └── initRAG.js             # RAG initialization utilities
│
├── 📄 server.js               # Express server and API routes
├── 📄 package.json            # Dependencies and scripts
├── 📄 package-lock.json       # Locked dependency versions
└── 📄 README.md               # This file
```

---

## 🌐 Deployment

### Railway Deployment

This backend is deployed on [Railway](https://railway.app).

**Deployment URL:** `https://rag-server-production.up.railway.app`

**Environment Variables:**
- `PORT` - Automatically set by Railway
- `NODE_ENV` - Set to `production`

### Local Development

```bash
# Install dependencies
npm install

# Start development server
npm start

# Server runs on http://localhost:3001
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
   ```bash
   git fork https://github.com/natnaelesk/hiriya_Chatbot_Backend.git
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Make your changes** and test thoroughly

4. **Commit your changes**
   ```bash
   git commit -m 'Add some amazing feature'
   ```

5. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```

6. **Open a Pull Request** on GitHub

---

## 📊 Project Status

- ✅ **RAG System** - Fully operational
- ✅ **API Endpoints** - Implemented and tested
- ✅ **Vector Store** - Optimized and working
- ✅ **CORS** - Configured for production
- ✅ **Deployment** - Live on Railway
- 🔄 **Knowledge Base** - Continuously updated

---

## 🎓 About Ambo University

Ambo University is a public national university located in Ambo town, Oromia Region, Ethiopia. Established officially on May 11, 2011, with roots dating back to 1947 as an agricultural school.

**Key Statistics:**
- 📚 **25,150 students** (19,000 undergraduates, 6,000 postgraduates, 150 doctoral)
- 👨‍🏫 **1,800 academic staff**
- 🏛️ **4 main campuses**
- 📍 **114 km west of Addis Ababa**

---

## 📝 License

This project is part of the Hiriya Chatbot initiative for Ambo University.

---

## 🔗 Links

- **Frontend**: [https://hiriya-chat-bot.vercel.app](https://hiriya-chat-bot.vercel.app)
- **Backend API**: [https://rag-server-production.up.railway.app](https://rag-server-production.up.railway.app)
- **GitHub Repository**: [https://github.com/natnaelesk/hiriya_Chatbot_Backend](https://github.com/natnaelesk/hiriya_Chatbot_Backend)
- **Health Check**: [https://rag-server-production.up.railway.app/api/health](https://rag-server-production.up.railway.app/api/health)

---

<div align="center">

**Built with ❤️ for Ambo University**

[⬆ Back to Top](#-hiriya-chatbot-backend)

</div>

