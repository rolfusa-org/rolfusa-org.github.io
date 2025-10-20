# PWA Icons

This directory contains icons for the Progressive Web App (PWA) installation.

## Required Icons

You need to create the following icon files:

### 1. `icon-192x192.png` (Required)
- **Size**: 192 × 192 pixels
- **Format**: PNG with transparency
- **Purpose**: Standard app icon for most devices
- **Used for**: Home screen icon, app drawer

### 2. `icon-512x512.png` (Required)
- **Size**: 512 × 512 pixels
- **Format**: PNG with transparency
- **Purpose**: High-resolution icon for splash screens and larger displays
- **Used for**: Splash screen, app store listings

## Optional Icons (Recommended)

For better compatibility across all devices:

- `icon-72x72.png` - For older Android devices
- `icon-96x96.png` - For standard Android devices
- `icon-144x144.png` - For high-density displays
- `icon-384x384.png` - Additional high-res option

## Design Guidelines

### Icon Content
- Use a **camera** or **QR code** symbol
- Keep design simple and recognizable at small sizes
- Use colors matching the app theme (blue #007bff)
- Ensure good contrast for visibility

### Technical Requirements
- **Background**: Can be transparent or solid color (#f8f9fa recommended)
- **Safe area**: Keep important content within 80% of canvas (avoid edges)
- **Format**: PNG-24 with alpha channel
- **Color space**: sRGB

## Creating Icons

### Option 1: Use Online Generator (Easiest)
1. Visit **https://realfavicongenerator.net/**
2. Upload a single high-res image (at least 512×512)
3. Download generated icon pack
4. Copy PNG files to this directory

### Option 2: Use Design Tool
- **Figma**: Create artboards at required sizes
- **Photoshop**: Export as PNG with transparency
- **GIMP**: Free alternative to Photoshop
- **Inkscape**: For vector-based icons

### Option 3: Use PWA Asset Generator
```bash
npm install -g pwa-asset-generator
pwa-asset-generator source-icon.png ./icons --icon-only
```

## Quick Start with Placeholder

If you need a quick placeholder for testing:

1. Use a free icon from:
   - https://icons8.com/ (search "QR code" or "camera")
   - https://www.flaticon.com/
   - https://fontawesome.com/icons

2. Download at 512×512
3. Resize to create 192×192 version
4. Name files as specified above

## Testing Your Icons

After adding icons:

1. **Deploy to GitHub Pages**
2. **Visit your site on mobile**
3. **Check browser for "Install" prompt**:
   - Chrome/Edge: Install icon in address bar
   - Safari iOS: Share → Add to Home Screen
4. **Install the app**
5. **Verify icon appears correctly** on home screen

## Current Status

- [ ] icon-192x192.png
- [ ] icon-512x512.png

Once you add these files, the PWA will be fully functional!

## Need Help?

If you're stuck:
1. Use a simple camera emoji as a starting point
2. Take a screenshot of your QR generator output
3. Use any square logo/image you have
4. The app will work without icons, but won't look as professional when installed

---

**Note**: Icons are referenced in `/manifest.json`. If you change filenames, update the manifest accordingly.

