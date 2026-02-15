# 🌐 FRONTEND DEPLOYMENT ON VERCEL

## Step 1: Update API URL
1. Open `index.html`
2. Find line: `const API_URL = 'http://localhost:5000';`
3. Change to your Render backend URL:
   ```javascript
   const API_URL = 'https://YOUR-API-NAME.onrender.com';
   ```
4. Save file

## Step 2: Deploy on Vercel
1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "Add New" → "Project"
4. Click "Import" (if GitHub repo)
   OR
   Drag & drop the frontend folder

## Step 3: Configure
- **Framework Preset:** Other
- **Build Command:** (leave empty)
- **Output Directory:** (leave empty)
- Click "Deploy"

## Step 4: Done!
You'll get a URL like:
```
https://medical-analyzer.vercel.app
```

---

# ALTERNATIVE: Netlify
1. Go to https://netlify.com
2. Drag & drop folder
3. Done! You get a URL

---

# FILES:
- index.html - Single-page application
- (All CSS and JavaScript inline)

---

# TESTING:
1. Visit your Vercel URL
2. Try manual entry
3. Try file upload
4. Check browser console (F12) for errors
