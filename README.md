# SmartSwitch Compatibility Checker

A professional static website for analyzing smart switch compatibility.

## Folder Structure
```
smartswitch-checker/
├── index.html              # Main page with compatibility tool
├── privacy.html            # Privacy policy
├── terms.html              # Terms of service
├── disclosure.html         # Affiliate disclosure
└── guides/
    ├── neutral-wires.html  # Guide on neutral wires
    ├── 3-way-circuits.html # Guide on 3-way circuits
    └── led-loads.html      # Guide on LED compatibility
```

## Deployment Instructions

### Option 1: Netlify Drag & Drop
1. Go to https://app.netlify.com/drop
2. Drag the entire `smartswitch-checker` folder onto the page
3. Your site will be live instantly with a random URL

### Option 2: Git + Netlify (Recommended)
1. Install Git: https://git-scm.com/downloads
2. Open Terminal/Command Prompt in this folder
3. Run these commands:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   ```
4. Create a GitHub repository at https://github.com/new
5. Follow GitHub's instructions to push your code
6. Go to https://app.netlify.com
7. Click "Add new site" → "Import an existing project"
8. Connect your GitHub account and select the repository
9. Click "Deploy site"

## Customization Checklist
- [ ] Replace `YOURTAG-20` in index.html with your Amazon Associates tag
- [ ] Update contact email in privacy.html
- [ ] Add Google Analytics tracking code (optional)
- [ ] Connect custom domain in Netlify settings

## Tech Stack
- Pure HTML/CSS/JavaScript (no build process)
- Tailwind CSS (via CDN)
- Google Fonts (Cormorant Garamond + Inter)
