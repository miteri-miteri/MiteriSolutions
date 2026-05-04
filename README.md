# Miteri Solutions Website

A modern, responsive business landing page for Miteri Solutions - your trusted partner for innovative digital and printing services.

## Services

- **Printing Services**: High-quality printing solutions
- **Software Development**: Custom software solutions
- **IT Consulting**: Expert technology guidance
- **Computer Repair**: Professional laptop and computer repair
- **Digital Subscriptions**: Convenient access to streaming and digital services
- **Game Top-Ups**: Fast and reliable game credits

## Features

- Fully responsive design
- Mobile-friendly navigation
- Smooth scrolling
- Google Forms contact integration
- Modern UI with CSS variables
- SVG icons (no external dependencies)

## Project Structure

```
website/
├── index.html
├── CNAME
├── assets/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   └── script.js
│   └── images/
└── README.md
```

## Deployment to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it `your-username.github.io` (recommended) or any name you prefer
3. Make it public

### Step 2: Push Your Code

```bash
cd website
git init
git add .
git commit -m "Initial commit: Business landing page"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository **Settings** > **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Select **main** branch and **/ (root)** folder
4. Click **Save**

### Step 4: Configure Custom Domain

1. In the same Pages settings, enter `miterisolutions.dpdns.org` in the **Custom domain** field
2. Click **Save**
3. Check **Enforce HTTPS** (wait for SSL certificate to provision)

### Step 5: Configure DNS

Add a **CNAME** record in your DNS provider settings:

| Type   | Name | Value                   |
|--------|------|-------------------------|
| CNAME  | @    | YOUR-USERNAME.github.io |
| CNAME  | www  | YOUR-USERNAME.github.io |

For subdomains like `miterisolutions.dpdns.org`, add:

| Type   | Name             | Value                   |
|--------|------------------|-------------------------|
| CNAME  | miterisolutions  | YOUR-USERNAME.github.io |

## Customization

- **Business name**: Already set to "Miteri Solutions" in `index.html`
- **Colors**: Edit CSS variables in `assets/css/styles.css` (`:root` section)
- **Services**: Edit the services section in `index.html`
- **Contact email**: Update `hello@miterisolutions.com` in both `index.html` and `assets/js/script.js`
- **Images**: Replace the placeholder in the about section with your image
