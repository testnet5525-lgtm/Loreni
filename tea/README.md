# Loreni Herbal Tea

## Deployment Instructions

### Vercel Deployment

1. **Install Vercel CLI** (if not already installed):
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy to Vercel**:
   ```bash
   vercel --prod
   ```

### Alternative: Deploy via Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Connect your GitHub repository or upload files
3. Vercel will automatically detect the static site
4. Deploy!

## Files Structure
- `tea.html` - Main HTML file with embedded CSS
- `logo.jpg` - Logo image (used for favicon and display)
- `package.json` - Project configuration
- `vercel.json` - Vercel deployment configuration

## Notes
- This is a static HTML site with no build process required
- All CSS is embedded in the HTML file
- The site is fully responsive and mobile-friendly
- Logo is used as favicon
