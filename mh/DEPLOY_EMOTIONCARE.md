# Deploy EmotionCare.ai

## Step 1: Buy Domain emotioncare.ai

### Domain Registrars for .ai domains:
- **Namecheap** - https://www.namecheap.com (~$80-100/year for .ai)
- **GoDaddy** - https://www.godaddy.com
- **Porkbun** - https://porkbun.com (cheaper option)

## Step 2: Deploy to Render.com (Free)

1. **Create GitHub Repository**
   ```bash
   cd c:\mh
   git init
   git add .
   git commit -m "Initial commit - EmotionCare.ai"
   git remote add origin https://github.com/YOUR_USERNAME/emotioncare-ai.git
   git push -u origin main
   ```

2. **Deploy on Render**
   - Go to https://render.com
   - Sign up with GitHub
   - Click "New +" → "Web Service"
   - Connect your GitHub repo
   - Render will auto-detect settings from render.yaml
   - Click "Create Web Service"
   - Wait 5-10 minutes for deployment

3. **You'll get free subdomain:**
   - `emotioncare-ai.onrender.com`

## Step 3: Connect Custom Domain

1. **In Render Dashboard:**
   - Go to your service
   - Click "Settings" → "Custom Domain"
   - Add: `emotioncare.ai` and `www.emotioncare.ai`
   - Render will show DNS records

2. **In Domain Registrar (Namecheap/GoDaddy):**
   - Go to DNS settings
   - Add these records:
   ```
   Type: A
   Host: @
   Value: [IP from Render]
   
   Type: CNAME
   Host: www
   Value: emotioncare-ai.onrender.com
   ```

3. **Wait 24-48 hours** for DNS propagation

## Step 4: Make it Searchable on Google

1. **Google Search Console**
   - Go to https://search.google.com/search-console
   - Add property: emotioncare.ai
   - Verify ownership
   - Submit sitemap

2. **Share on Social Media**
   - Reddit: r/mentalhealth, r/anxiety
   - Twitter/X with hashtags: #mentalhealth #AI
   - LinkedIn

3. **Get Listed**
   - Product Hunt
   - AI tool directories
   - Mental health resource lists

## Alternative: Quick Deploy (No Domain Purchase)

**Deploy to Railway.app (Free $5 credit):**
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

Get instant URL: `emotioncare-ai.railway.app`

## Your App is Ready! 🚀

**Current Local Access:**
- http://localhost:5000
- http://192.168.1.103:5000

**After Deployment:**
- https://emotioncare.ai (with custom domain)
- https://emotioncare-ai.onrender.com (free subdomain)
