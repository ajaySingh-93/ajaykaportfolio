# 🚀 Quick Deployment Guide

## Step 1: Push to GitHub (If not done already)

```bash
git add .
git commit -m "Restructure project to root"
git push origin main
```

## Step 2: Deploy to Render (Easiest - Recommended)

1. **Go to [render.com](https://render.com)** and sign up/login (FREE)

2. **Click "New +" → "Web Service"**

3. **Connect GitHub**:
   - Click "Connect GitHub"
   - Authorize Render
   - Select repository: `ajaySingh-93/web-portfolio`

4. **Configure Service**:
   - **Name**: `expert-stacker-portfolio` (or any name you like)
   - **Environment**: `Node`
   - **Region**: Choose closest to you
   - **Branch**: `main`
   - **Root Directory**: Leave **EMPTY** (repo root is now the project root)
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`

5. **Environment Variables** (Optional - Render sets PORT automatically):
   - `NODE_ENV` = `production`

6. **Click "Create Web Service"**

7. **Wait 5-10 minutes** for build and deployment

8. **Your portfolio will be live at**: `https://expert-stacker-portfolio.onrender.com`

## Step 3: Deploy to Railway (Alternative)

1. **Go to [railway.app](https://railway.app)** and sign up (FREE)

2. **Click "New Project" → "Deploy from GitHub repo"**

3. **Select**: `ajaySingh-93/web-portfolio`

4. **Configure**:
   - Root Directory: Leave empty (root)
   - Build Command: `npm install && npm run build`
   - Start Command: `npm start`

5. **Environment Variables**:
   - `NODE_ENV` = `production`

6. Railway will auto-deploy on every push!

---

**Need Help?** Check the full [DEPLOYMENT.md](./DEPLOYMENT.md) guide.
