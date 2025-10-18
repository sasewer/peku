# Deployment Guide
## Public Holidays & Working Days API

This Express.js API can be deployed to any platform that supports Node.js applications. Below are recommended platforms with simple deployment steps.

---

## Recommended Platforms

### Option 1: Render (Easiest - Free Tier Available)

**Why Render:**
- Free tier available
- Automatic deploys from Git
- Built-in PostgreSQL support
- Easy environment variable management

**Steps:**

1. **Create account** at https://render.com

2. **Create PostgreSQL database** (optional, or use existing Neon):
   - Click "New +" → "PostgreSQL"
   - Note the connection string

3. **Deploy the API**:
   - Click "New +" → "Web Service"
   - Connect your Git repository
   - Configure:
     - **Build Command**: `npm install`
     - **Start Command**: `npm start`
     - **Environment Variables**:
       ```
       NODE_ENV=production
       DATABASE_URL=your_postgresql_connection_string
       WEBHOOK_SECRET_KEY=your_32_char_secret
       ALLOWED_ORIGINS=https://yourdomain.com
       PORT=5000
       ```

4. **Deploy**: Click "Create Web Service"

Your API will be live at: `https://your-app-name.onrender.com`

---

### Option 2: Railway (Modern & Fast)

**Why Railway:**
- Simple setup
- Great developer experience
- Built-in database provisioning
- Generous free tier

**Steps:**

1. **Create account** at https://railway.app

2. **New Project**:
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Select your repository

3. **Add PostgreSQL** (optional):
   - Click "+ New"
   - Select "Database" → "PostgreSQL"
   - Railway will automatically set `DATABASE_URL`

4. **Configure Environment Variables**:
   - Go to your service → "Variables"
   - Add:
     ```
     NODE_ENV=production
     WEBHOOK_SECRET_KEY=your_32_char_secret
     ALLOWED_ORIGINS=https://yourdomain.com
     ```

5. **Configure Build**:
   - Railway auto-detects Node.js
   - Build command: `npm install && npm run build`
   - Start command: `npm start`

Your API will be live at: `https://your-app.up.railway.app`

---

### Option 3: Fly.io (Global Edge Network)

**Why Fly.io:**
- Global deployment
- Good performance
- Docker-based (flexible)

**Steps:**

1. **Install Fly CLI**:
   ```bash
   curl -L https://fly.io/install.sh | sh
   ```

2. **Login**:
   ```bash
   fly auth login
   ```

3. **Create fly.toml** in your project root:
   ```toml
   app = "your-app-name"
   primary_region = "iad"

   [build]
   
   [env]
   NODE_ENV = "production"
   PORT = "8080"

   [[services]]
   internal_port = 8080
   protocol = "tcp"

   [[services.ports]]
   handlers = ["http"]
   port = 80

   [[services.ports]]
   handlers = ["tls", "http"]
   port = 443
   ```

4. **Set secrets**:
   ```bash
   fly secrets set DATABASE_URL="your_connection_string"
   fly secrets set WEBHOOK_SECRET_KEY="your_32_char_secret"
   fly secrets set ALLOWED_ORIGINS="https://yourdomain.com"
   ```

5. **Deploy**:
   ```bash
   fly deploy
   ```

Your API will be live at: `https://your-app-name.fly.dev`

---

### Option 4: Vercel (Serverless)

**Why Vercel:**
- Automatic HTTPS
- Global CDN
- Zero config deployment

**Steps:**

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Create vercel.json** in your project root:
   ```json
   {
     "version": 2,
     "builds": [
       {
         "src": "server/index.ts",
         "use": "@vercel/node"
       }
     ],
     "routes": [
       {
         "src": "/(.*)",
         "dest": "server/index.ts"
       }
     ]
   }
   ```

3. **Deploy**:
   ```bash
   vercel
   ```

4. **Set environment variables** in Vercel dashboard:
   - Go to your project → Settings → Environment Variables
   - Add: `DATABASE_URL`, `WEBHOOK_SECRET_KEY`, `ALLOWED_ORIGINS`

Your API will be live at: `https://your-app.vercel.app`

---

## Environment Variables Required

For all platforms, you need these environment variables:

```bash
# Required
DATABASE_URL=postgresql://user:password@host:port/database
WEBHOOK_SECRET_KEY=your_32_character_secret_key
NODE_ENV=production

# Optional
ALLOWED_ORIGINS=https://yourdomain.com,https://app.yourdomain.com
PORT=5000
```

**Generate WEBHOOK_SECRET_KEY**:
```bash
openssl rand -hex 32
```

---

## Database Setup

### Option A: Use Neon (Recommended)

1. Create account at https://neon.tech
2. Create new project
3. Copy connection string
4. Use as `DATABASE_URL`

### Option B: Use Platform Database

- **Render**: Built-in PostgreSQL
- **Railway**: Built-in PostgreSQL
- **Fly.io**: `fly postgres create`

---

## After Deployment

### 1. Run Database Migrations

```bash
npm run db:push
```

### 2. Populate Data (if needed)

```bash
tsx server/scripts/quickPopulate.ts
tsx server/scripts/addTranslations.ts
```

### 3. Test Your Deployment

```bash
# Health check
curl https://your-app-url/api/health

# Sandbox endpoint (no auth)
curl https://your-app-url/api/sandbox/holidays
```

---

## Why Cloudflare Workers Won't Work

Cloudflare Workers requires a different architecture than Express.js:
- Workers use the Fetch API, not Node.js HTTP
- Workers need `export default { fetch() }` format
- Workers have limited Node.js compatibility

To use Cloudflare Workers, you would need to:
1. Rewrite the app using Hono or similar Workers framework
2. Create a fetch handler wrapper
3. Adapt all middleware and routes

**Bottom line**: Use Render, Railway, Fly.io, or Vercel for hassle-free Express.js deployment.

---

## Questions?

- Check logs in your platform dashboard
- Verify environment variables are set correctly
- Ensure DATABASE_URL is accessible from your deployment
