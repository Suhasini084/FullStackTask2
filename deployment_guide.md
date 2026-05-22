# Deployment & Production Architecture Guide

This guide details the procedures for compiling and deploying the **GlassMarket** application to production environments.

---

## 1. Production Architecture Overview
In a production deployment, the application is divided into three distinct hosting tiers:

1. **Frontend (Static Hosting)**: The React app is compiled into static assets (HTML, CSS, JS) and hosted on a global Content Delivery Network (CDN) like Vercel, Netlify, or AWS S3.
2. **Backend (App Server Container)**: The Express Node.js server runs as a managed container or process service on Render, Heroku, AWS ECS, or a DigitalOcean Droplet.
3. **Database (Cloud Cluster)**: Structured data resides in a managed MongoDB Atlas cloud cluster (or a managed MySQL instance if adapted).

---

## 2. Backend Deployment (Express.js API)

### 2.1 Configuration Variables
Create a production `.env` file on your server environment with the following fields:
```env
PORT=5000
NODE_ENV=production
JWT_SECRET=your_complex_rotating_production_secret_key
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/glassmarket?retryWrites=true&w=majority
USE_MOCK_DB=false
```

### 2.2 Hosting on Render (Recommended)
1. Log in to Render and create a new **Web Service**.
2. Link your GitHub repository.
3. Configure the following parameters:
   - **Environment**: `Node`
   - **Build Command**: `cd backend && npm install`
   - **Start Command**: `cd backend && node server.js`
4. Add the environment variables defined in step 2.1 under the **Env Groups** section.
5. Deploy. Render will provide a public URL like `https://glassmarket-api.onrender.com`.

---

## 3. Frontend Deployment (React + Vite)

### 3.1 Pointing to Production API
Before compiling the production bundle, ensure the frontend points to the production server.
In `frontend/src/context/AuthContext.jsx`, replace the local endpoint with your production service endpoint:
```javascript
// Change this:
export const API_URL = 'http://localhost:5000/api';

// To your production URL:
export const API_URL = 'https://glassmarket-api.onrender.com/api';
```

### 3.2 Compilation Command
Compile the React code by running:
```bash
cd frontend
npm run build
```
This produces a compiled, optimized, and minified production build directory in `frontend/dist/`.

### 3.3 Hosting on Vercel
1. Install the Vercel CLI (`npm install -g vercel`) or sign up at vercel.com.
2. Link your repository.
3. Configure the build parameters:
   - **Framework Preset**: `Vite`
   - **Root Directory**: `frontend`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
4. Deploy. Vercel will host your static assets globally and provide an SSL-secured URL.

---

## 4. Production Security Hardening Checklist

- [ ] **HTTPS Enforcements**: Enforce SSL on both API calls and static content.
- [ ] **CORS Restrictions**: In `backend/server.js`, replace the open origin wildcard `origin: '*'` with your specific frontend domain:
  ```javascript
  origin: 'https://glassmarket.vercel.app'
  ```
- [ ] **Rate Limiting**: Integrate `express-rate-limit` middleware on auth/booking endpoints to restrict abuse.
- [ ] **Stripe Live Credentials**: When transitioning to live transactions, replace the mock Stripe responses with official Stripe SDK tokens, loading secret keys strictly from the server-side environment variables.
- [ ] **MongoDB IP Access Rules**: Configure MongoDB Atlas IP access lists to permit traffic exclusively from your backend app server's static IP.
