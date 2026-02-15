# SmartSwitch Compatibility Checker - V2 (Lightwire Style)

Professional dark-themed static website for smart switch wiring analysis.

## Design Features
- Dark industrial theme with yellow accent (#FDB913)
- Bold typography (Rajdhani + Roboto)
- Full-screen hero sections with background images
- High-contrast UI elements
- Professional electrical/smart home photography
- Stats bar, problem section, enhanced CTAs

## Folder Structure
```
smartswitch-checker-v2/
├── index.html              # Main page with compatibility tool
├── privacy.html            # Privacy policy
├── terms.html              # Terms of service
├── disclosure.html         # Affiliate disclosure
└── guides/
    ├── neutral-wires.html  # Guide on neutral wires
    ├── 3-way-circuits.html # Guide on 3-way circuits
    └── led-loads.html      # Guide on LED compatibility
```

## Deployment to Netlify

### Update Your Existing Site
1. Navigate to your existing `smartswitch-checker` folder
2. Replace `index.html` with the new version
3. Replace the `guides/` folder with the new versions
4. Replace legal pages (privacy.html, terms.html, disclosure.html)
5. Run:
   ```
   git add .
   git commit -m "Redesign: Lightwire industrial style with images"
   git push
   ```
6. Netlify will auto-deploy in ~30 seconds

## Customization Checklist
- [ ] Replace `YOURTAG-20` in index.html with your Amazon Associates tag
- [ ] Update contact email in privacy.html
- [ ] Add Google Analytics tracking code (optional)
- [ ] Consider replacing Unsplash images with your own (optional)

## Image Sources
All images are from Unsplash (free, no attribution required):
- Hero: Smart home electrical panel
- Guides: Electrical wiring, circuits, LED bulbs
- About: Electrical panel close-up

## Tech Stack
- Pure HTML/CSS/JavaScript (no build process)
- Tailwind CSS (via CDN)
- Google Fonts (Rajdhani + Roboto)
- Font Awesome icons
- Unsplash images
