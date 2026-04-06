# Domain Setup Guide

## Quick Deploy Options (Get Free Subdomain)

### 1. Render.com (Recommended - Free)
1. Push code to GitHub
2. Go to https://render.com
3. Connect GitHub repo
4. Deploy automatically
5. Get free subdomain: `your-app.onrender.com`
6. Add custom domain in settings

### 2. Railway.app (Free $5 credit)
1. Push to GitHub
2. Go to https://railway.app
3. Deploy from GitHub
4. Get subdomain: `your-app.railway.app`
5. Add custom domain

### 3. Vercel (Free)
1. Push to GitHub
2. Import at https://vercel.com
3. Get subdomain: `your-app.vercel.app`

## Buy Custom Domain

### Domain Registrars:
- **Namecheap** - $8-12/year
- **Google Domains** - $12/year
- **GoDaddy** - $10-15/year

### Recommended Domains:
- mindfulchat.com
- emotioncare.ai
- mentalhealthbot.com
- empathyai.chat
- wellbeingchat.com

## Connect Custom Domain

1. Buy domain from registrar
2. In your hosting platform (Render/Railway):
   - Go to Settings → Custom Domain
   - Add your domain
3. Update DNS records at registrar:
   ```
   Type: CNAME
   Name: www
   Value: your-app.onrender.com (or provided value)
   ```
4. Wait 24-48 hours for DNS propagation

## SEO Optimization

Add to `index.html` <head>:
```html
<meta name="description" content="Free AI mental health chatbot providing emotional support and helpful suggestions">
<meta name="keywords" content="mental health, chatbot, emotional support, AI therapy, anxiety help">
<title>MindfulChat - AI Mental Health Support</title>
```

## Make it Searchable on Google

1. Deploy with custom domain
2. Submit to Google Search Console: https://search.google.com/search-console
3. Create sitemap.xml
4. Add robots.txt
5. Share on social media
6. Get backlinks from mental health forums
