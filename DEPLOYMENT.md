# 🚀 Free Deployment Options for Your Portfolio

## 1. **GitHub Pages** (Recommended)
**Best for:** Simple, reliable, custom domain support

### Steps:
1. Create a GitHub account at https://github.com
2. Create a new repository named `your-username.github.io`
3. Upload all your portfolio files
4. Go to Settings → Pages
5. Select main branch as source
6. Your site will be live at `https://your-username.github.io`

**Pros:**
- 100% free with custom domain
- Built-in CI/CD
- Fast CDN
- Version control included

**Cons:**
- Public repository only (for free)

---

## 2. **Netlify**
**Best for:** Easy drag-and-drop, automatic deployments

### Steps:
1. Go to https://netlify.com
2. Sign up with email or GitHub
3. Drag and drop your `portfolio` folder
4. Site goes live instantly with a random URL like `random-name.netlify.app`
5. Can customize the subdomain or add custom domain

**Pros:**
- Super easy deployment
- Automatic HTTPS
- Form handling
- Continuous deployment from GitHub
- Free custom domain

**Cons:**
- Build minutes limited on free tier

---

## 3. **Vercel**
**Best for:** Best performance, modern hosting

### Steps:
1. Go to https://vercel.com
2. Sign up with GitHub, GitLab, or Bitbucket
3. Import your GitHub repository
4. Vercel auto-detects and deploys
5. Live at `your-project.vercel.app`

**Pros:**
- Excellent performance
- Edge network
- Free SSL
- Easy GitHub integration
- Analytics included

**Cons:**
- Primarily focused on frameworks (but works with static sites)

---

## 4. **Cloudflare Pages**
**Best for:** Speed and global CDN

### Steps:
1. Go to https://pages.cloudflare.com
2. Connect your GitHub account
3. Select your repository
4. Configure build settings (leave empty for static site)
5. Deploy

**Pros:**
- Cloudflare's global CDN
- Unlimited bandwidth
- Free SSL
- Lightning fast

**Cons:**
- Setup slightly more technical

---

## 5. **Render**
**Best for:** All-in-one platform

### Steps:
1. Go to https://render.com
2. Sign up and create a new Static Site
3. Connect GitHub repository
4. Deploy

**Pros:**
- Simple interface
- Auto-deploy from Git
- Free SSL
- No sleep time (unlike Heroku free tier)

**Cons:**
- Slower than competitors on free tier

---

## 🏆 My Recommendation

### **Option 1: GitHub Pages** (Easiest)
Quick start without Git knowledge:
```bash
1. Go to https://github.com/new
2. Name it: your-username.github.io
3. Upload all files from your portfolio folder
4. Wait 2-3 minutes
5. Visit https://your-username.github.io
```

### **Option 2: Netlify** (Fastest)
1. Go to https://app.netlify.com/drop
2. Drag your entire `portfolio` folder
3. Done! Instant deployment

---

## 📝 Before Deployment Checklist

- [x] Photo added to assets folder
- [x] All links working
- [x] Contact information correct
- [ ] Test on mobile devices
- [ ] Check all social media links
- [ ] Add favicon (optional)
- [ ] Update meta tags for SEO (optional)

---

## 🌐 Custom Domain (Optional)

All platforms above support custom domains for free. If you buy a domain (e.g., from Namecheap, Google Domains):

1. Buy domain (~$10-15/year)
2. In your hosting platform, add custom domain
3. Update DNS records (platform will provide instructions)
4. Wait for DNS propagation (up to 48 hours)

**Recommended Domains:**
- `neilalcabasa.com`
- `neiltristan.dev`
- `alcabasa.tech`

---

## 🚀 Quick Deploy with GitHub Pages

Want to deploy right now? Run these commands:

```bash
# Initialize Git (if not already)
cd "c:\Users\alcab\Documents\portfolio"
git init
git add .
git commit -m "Initial portfolio commit"

# Create GitHub repo first at github.com, then:
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git branch -M main
git push -u origin main
```

Then enable GitHub Pages in repository Settings → Pages.

---

## 💡 Pro Tips

1. **Use Netlify or GitHub Pages** - Both are industry standard
2. **Connect to Git** - Allows you to update easily
3. **Add Analytics** - Google Analytics or Plausible (privacy-friendly)
4. **SEO** - Add meta descriptions and Open Graph tags
5. **Performance** - All images are optimized, you're good!

---

## Need Help?

If you need help deploying, let me know which platform you prefer and I can guide you through it step-by-step!
