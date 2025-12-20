# 🚀 Complete Deployment Guide - Explosive Chess

This guide will walk you through deploying your Explosive Chess application with a **React frontend on Vercel** and a **Flask backend on Render** (both free tiers).

## 📋 Pre-Deployment Checklist

- [ ] Code is working locally
- [ ] All dependencies are listed correctly
- [ ] Git repository is initialized
- [ ] GitHub account created
- [ ] Vercel account created (using GitHub login)
- [ ] Render account created (using GitHub login)

---

## Part 1: Prepare Your Git Repository

### 1. Initialize Git (if not already done)

```bash
cd C:\Users\Talha\atomic-chess
git init
git add .
git commit -m "Initial commit - Explosive Chess game"
```

### 2. Create a GitHub Repository

1. Go to https://github.com/new
2. Repository name: `explosive-chess` (or your choice)
3. Description: "Explosive Chess game with React and Flask"
4. Keep it **Public** (required for free tier)
5. **Don't** initialize with README (you already have one)
6. Click "Create repository"

### 3. Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/explosive-chess.git
git branch -M main
git push -u origin main
```

---

## Part 2: Deploy Backend to Render (Free)

### Why Render?
- ✅ **Completely FREE** (750 hours/month on free tier)
- ✅ Supports Flask/Python out of the box
- ✅ Auto-deploys from GitHub
- ✅ Provides HTTPS

### Steps:

#### 1. Go to Render
Visit https://render.com and sign up/login with GitHub

#### 2. Create New Web Service
- Click "New +" → "Web Service"
- Connect your GitHub account if not already connected
- Select your `explosive-chess` repository

#### 3. Configure the Service

**Basic Settings:**
- **Name**: `explosive-chess-backend` (or your choice)
- **Region**: Choose closest to you
- **Branch**: `main`
- **Root Directory**: `backend`
- **Runtime**: `Python 3`

**Build & Deploy Settings:**
- **Build Command**: 
  ```
  pip install -r requirements.txt
  ```

- **Start Command**: 
  ```
  gunicorn app:app --bind 0.0.0.0:$PORT
  ```

**Environment:**
- **Instance Type**: `Free`

#### 4. Environment Variables (Optional)
Add these if needed:
- `FLASK_ENV`: `production`
- `PYTHON_VERSION`: `3.11.0`

#### 5. Deploy!
- Click "Create Web Service"
- Wait 2-5 minutes for deployment
- You'll get a URL like: `https://explosive-chess-backend.onrender.com`
- **Save this URL!** You'll need it for the frontend

#### 6. Test Backend
Open: `https://your-backend-url.onrender.com/api/health`

You should see: `{"status": "ok", "message": "Chess API is running"}`

---

## Part 3: Deploy Frontend to Vercel (Free)

### Why Vercel?
- ✅ **Completely FREE** for personal projects
- ✅ Optimized for React apps
- ✅ Instant deployments
- ✅ Free HTTPS and custom domains

### Steps:

#### 1. Update Frontend Environment Variable

Before deploying, update your production environment file:

**File**: `frontend/.env.production`

```env
REACT_APP_API_URL=https://your-backend-url.onrender.com
```

**Replace** `your-backend-url.onrender.com` with the actual Render URL from Part 2!

#### 2. Commit the Change

```bash
git add frontend/.env.production
git commit -m "Update production API URL"
git push
```

#### 3. Go to Vercel
Visit https://vercel.com and sign up/login with GitHub

#### 4. Import Project
- Click "Add New" → "Project"
- Import your `explosive-chess` repository from GitHub
- Vercel will auto-detect it's a React app

#### 5. Configure Project

**Framework Preset**: `Create React App`

**Root Directory**: Click "Edit" → Select `frontend`

**Build Settings** (auto-detected):
- **Build Command**: `npm run build`
- **Output Directory**: `build`
- **Install Command**: `npm install`

**Environment Variables**:
Add this variable:
- **Name**: `REACT_APP_API_URL`
- **Value**: `https://your-backend-url.onrender.com` (your Render URL)

#### 6. Deploy!
- Click "Deploy"
- Wait 1-2 minutes
- You'll get a URL like: `https://explosive-chess.vercel.app`

#### 7. Test Your App
Open the Vercel URL and start playing!

---

## Part 4: Update CORS Settings

Your backend needs to allow requests from your Vercel domain.

**File**: `backend/app.py` (around line 22)

```python
# Update this line:
CORS(app, resources={r"/*": {"origins": "*"}}, supports_credentials=True)

# Or for better security, specify your Vercel domain:
CORS(app, resources={r"/*": {"origins": ["https://explosive-chess.vercel.app", "http://localhost:3000"]}}, supports_credentials=True)
```

Commit and push:
```bash
git add backend/app.py
git commit -m "Update CORS for Vercel"
git push
```

Render will auto-deploy the update!

---

## 🎉 You're Live!

Your app is now deployed:
- **Frontend**: `https://explosive-chess.vercel.app`
- **Backend**: `https://explosive-chess-backend.onrender.com`

---

## 🔧 Troubleshooting

### Backend Issues

**Problem**: Backend not responding
- Check Render logs: Dashboard → Your Service → Logs
- Ensure `gunicorn` is in `requirements.txt`
- Verify start command is correct

**Problem**: `ModuleNotFoundError`
- Check all Python packages are in `requirements.txt`
- Redeploy from Render dashboard

### Frontend Issues

**Problem**: Can't connect to backend
- Check browser console for errors (F12)
- Verify `REACT_APP_API_URL` environment variable is set in Vercel
- Check backend is running (visit the health endpoint)

**Problem**: Environment variable not working
- In Vercel: Settings → Environment Variables → Add/Update
- Redeploy after adding variables

### CORS Errors

**Problem**: "CORS policy" error in browser
- Update CORS settings in `backend/app.py` to include your Vercel URL
- Push changes to GitHub
- Render will auto-redeploy

---

## 🆓 Alternative Free Backend Hosting Options

If Render doesn't work for you:

### 1. **Railway** (railway.app)
- Free $5 credit monthly
- Similar setup to Render
- Root Directory: `backend`
- Start Command: `gunicorn app:app`

### 2. **PythonAnywhere** (pythonanywhere.com)
- Free tier available
- Manual setup required
- Good for learning

### 3. **Fly.io** (fly.io)
- Free tier: 3 VMs
- Requires Docker knowledge
- Global deployment

### 4. **Heroku** (heroku.com)
- No longer has free tier (requires credit card)
- Worth mentioning for reference

---

## 📊 Monitoring Your App

### Render Dashboard
- View logs, metrics, and deployment history
- Free tier has 90-day log retention

### Vercel Dashboard
- Analytics (page views, performance)
- Deployment history
- Build logs

---

## 🔄 Making Updates

### To Update Frontend:
```bash
# Make your changes
git add .
git commit -m "Update: description of changes"
git push
```
Vercel auto-deploys!

### To Update Backend:
```bash
# Make your changes in backend/
git add .
git commit -m "Backend update: description"
git push
```
Render auto-deploys!

---

## 💡 Tips

1. **Free Tier Limitations**:
   - Render: Apps sleep after 15 min of inactivity (first request may be slow)
   - Vercel: Unlimited bandwidth for personal projects
   
2. **Custom Domain** (Optional):
   - Both Vercel and Render support custom domains
   - Configure in respective dashboards
   
3. **HTTPS**:
   - Both platforms provide free HTTPS automatically
   
4. **Environment Variables**:
   - Never commit `.env` files with secrets
   - Use platform dashboards to add sensitive variables

---

## 📞 Support

If you face issues:
1. Check the logs in Render/Vercel dashboard
2. Test locally first
3. Check browser console (F12)
4. Verify environment variables are set correctly

---

**Good luck with your deployment! 🚀**

If you need help, the Render and Vercel documentation is excellent:
- Render Docs: https://render.com/docs
- Vercel Docs: https://vercel.com/docs
