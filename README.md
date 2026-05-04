# How to Create a GitHub Pages Website

This guide will walk you through creating and deploying your own website using GitHub Pages - a free hosting service provided by GitHub.

## 📚 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1: Create a GitHub Account](#step-1-create-a-github-account)
3. [Step 2: Create a Repository](#step-2-create-a-repository)
4. [Step 3: Set Up Your Repository](#step-3-set-up-your-repository)
5. [Step 4: Create Your Website Files](#step-4-create-your-website-files)
6. [Step 5: Enable GitHub Pages](#step-5-enable-github-pages)
7. [Step 6: Access Your Website](#step-6-access-your-website)
8. [Step 7: Customize Your Site](#step-7-customize-your-site)
9. [Using Jekyll Themes](#using-jekyll-themes)
10. [Troubleshooting](#troubleshooting)

## Prerequisites

- A GitHub account (free)
- Git installed on your computer
- A text editor (VS Code, Sublime Text, etc.)
- Basic knowledge of HTML/CSS (optional, but helpful)

## Step 1: Create a GitHub Account

1. Visit [https://github.com](https://github.com)
2. Click **Sign up**
3. Enter your email, create a strong password, and choose a username
4. Complete the verification process
5. Choose the free plan

## Step 2: Create a Repository

1. Log in to your GitHub account
2. Click the **+** icon in the top right corner
3. Select **New repository**
4. Name your repository: `username.github.io`
   - Replace `username` with your actual GitHub username
   - **Important:** The repository name must follow this exact format
5. Add a description (optional): "My personal website"
6. Choose **Public** (required for free GitHub Pages)
7. Check **Add a README file**
8. Click **Create repository**

## Step 3: Set Up Your Repository

### Option A: Using GitHub Web Interface (Easiest)

1. Go to your newly created repository
2. Click **Add file** → **Create new file**
3. Name the file `index.html`
4. Add your HTML content (see Step 4)

### Option B: Using Git (Recommended for Development)

1. Open your terminal/command prompt
2. Clone your repository:
   ```bash
   git clone https://github.com/username/username.github.io.git
   cd username.github.io
   ```
3. Create an `index.html` file in this directory

## Step 4: Create Your Website Files

### Basic HTML Template

Create an `index.html` file with the following content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to My Website</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f4;
        }
        
        header {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 2rem 0;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        h1 {
            margin: 0;
        }
        
        nav {
            background-color: #444;
            padding: 1rem;
            text-align: center;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            margin: 0 1rem;
            transition: color 0.3s;
        }
        
        nav a:hover {
            color: #4CAF50;
        }
        
        .container {
            max-width: 1000px;
            margin: 2rem auto;
            padding: 0 20px;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            padding: 2rem;
        }
        
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 1rem 0;
            margin-top: 2rem;
        }
    </style>
</head>
<body>
    <header>
        <h1>Welcome to My Website</h1>
        <p>Powered by GitHub Pages</p>
    </header>
    
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
    
    <div class="container">
        <h2>Hello! 👋</h2>
        <p>This is my personal website created using GitHub Pages. You can customize this content with your own information.</p>
        
        <h3>What is GitHub Pages?</h3>
        <p>GitHub Pages is a free static site hosting service that takes HTML, CSS, and JavaScript files from a GitHub repository and publishes them as a website.</p>
        
        <h3>How to Customize</h3>
        <ul>
            <li>Edit the HTML to add your own content</li>
            <li>Modify the CSS to change colors and styling</li>
            <li>Add more pages by creating new HTML files</li>
            <li>Add images by uploading them to your repository</li>
        </ul>
    </div>
    
    <footer>
        <p>&copy; 2026 Your Name. All rights reserved.</p>
    </footer>
</body>
</html>
```

### Project Structure

Organize your files like this:

```
username.github.io/
├── index.html              # Main page
├── about.html              # About page
├── contact.html            # Contact page
├── css/
│   └── style.css           # Stylesheets
├── js/
│   └── script.js           # JavaScript files
├── images/
│   └── (your images here)
└── README.md              # Documentation
```

## Step 5: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (or ⚙️ icon)
3. Scroll down to **Pages** section (left sidebar)
4. Under **Source**, select:
   - Branch: `main` (or `master`)
   - Folder: `/ (root)`
5. Click **Save**
6. GitHub will provide your site URL

## Step 6: Access Your Website

Your website will be available at:
```
https://username.github.io
```

**Note:** It may take 1-2 minutes for your site to be published after pushing changes.

## Step 7: Customize Your Site

### Push Changes Using Git

1. Make changes to your files locally
2. Open terminal and navigate to your repository:
   ```bash
   cd username.github.io
   ```

3. Add your changes:
   ```bash
   git add .
   ```

4. Commit your changes:
   ```bash
   git commit -m "Add my website content"
   ```

5. Push to GitHub:
   ```bash
   git push origin main
   ```

6. Your website updates automatically!

### Using GitHub Web Interface

1. Go to your repository
2. Click on a file to edit
3. Click the ✏️ (Edit) icon
4. Make changes
5. Click **Commit changes**

## Using Jekyll Themes

GitHub Pages supports Jekyll themes for a professional look without coding:

1. Go to **Settings** → **Pages**
2. Click **Change theme**
3. Browse available themes
4. Select one and click **Select theme**
5. Your site automatically applies the theme

### Create a `_config.yml` File

Add this file to your repository root:

```yaml
title: Your Site Title
description: A brief description of your site
theme: jekyll-theme-minimal
```

## Adding Multiple Pages

Create new HTML files for additional pages:

### about.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>About Me</title>
</head>
<body>
    <h1>About Me</h1>
    <p>Tell your story here...</p>
    <a href="index.html">Back to Home</a>
</body>
</html>
```

Link to it from your `index.html`:
```html
<a href="about.html">About</a>
```

## Troubleshooting

### Site Not Appearing

- **Wait 1-2 minutes:** GitHub Pages needs time to build and deploy
- **Check repository name:** Must be `username.github.io`
- **Repository must be public:** Private repositories don't work with free GitHub Pages
- **Check Pages settings:** Ensure main/master branch is selected

### Changes Not Updating

- **Clear browser cache:** Press Ctrl+Shift+Delete (Cmd+Shift+Delete on Mac)
- **Hard refresh:** Ctrl+F5 (Cmd+Shift+R on Mac)
- **Wait for deployment:** GitHub Pages takes a few moments to rebuild

### Git Push Issues

- **Check SSH/HTTPS:** Make sure you're using correct authentication
- **Pull before push:** 
  ```bash
  git pull origin main
  git push origin main
  ```

## Advanced Tips

### Custom Domain

1. Buy a domain name (e.g., from Namecheap, GoDaddy)
2. Go to **Settings** → **Pages**
3. Under **Custom domain**, enter your domain
4. Update your domain registrar's DNS settings to point to GitHub Pages

### Using Markdown

GitHub Pages supports Markdown. Create files with `.md` extension:

```markdown
# My Title

This is **bold** and this is *italic*.

- List item 1
- List item 2
```

### Contact Form

For a simple contact form, use services like:
- Formspree
- Basin
- Netlify Forms (if migrating to Netlify)

## Useful Resources

- [GitHub Pages Official Documentation](https://pages.github.com)
- [Jekyll Documentation](https://jekyllrb.com)
- [GitHub Pages Themes](https://pages.github.com/themes/)
- [HTML/CSS Tutorial](https://www.w3schools.com)

## Common Git Commands

```bash
# Clone a repository
git clone https://github.com/username/username.github.io.git

# Check status
git status

# Add all changes
git add .

# Commit changes
git commit -m "Your commit message"

# Push to GitHub
git push origin main

# Pull latest changes
git pull origin main

# Create a new branch
git branch my-feature

# Switch branches
git checkout my-feature

# View commit history
git log
```

## Security Tips

- Keep your repository public for GitHub Pages to work
- Don't commit sensitive information (API keys, passwords)
- Use environment variables for sensitive data
- Enable two-factor authentication on your GitHub account

## Next Steps

1. ✅ Create your GitHub account
2. ✅ Set up your `username.github.io` repository
3. ✅ Create your first `index.html`
4. ✅ Push your changes
5. ✅ Visit your live website
6. ✅ Keep improving and customizing!

---

**Happy coding! 🚀**

For questions or issues, visit [GitHub Community](https://github.community/) or check the [GitHub Pages Status](https://www.githubstatus.com/).
