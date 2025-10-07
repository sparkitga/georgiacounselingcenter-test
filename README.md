# Georgia Counseling Center Website

A modern, responsive website for Georgia Counseling Center, Inc. built with Next.js and ready for deployment on Netlify via GitHub.

## Features

- 🎨 Clean, professional design with sage green color scheme
- 📱 Fully responsive layout
- ⚡ Static site generation for fast loading
- 🚀 Easy deployment to Netlify
- ♿ Accessible navigation and content

## Pages

- **Home** - Hero section with call-to-action and service overview
- **Adults** - Adult counseling services
- **Children & Adolescents** - Youth counseling services
- **Staff** - Information about Ben Neal, LPC
- **Contact** - Contact information and service areas

## Deployment Instructions

### Deploy to Netlify via GitHub

1. **Push to GitHub:**
   \`\`\`bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   \`\`\`

2. **Connect to Netlify:**
   - Go to [Netlify](https://app.netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Choose GitHub and select your repository
   - Build settings:
     - Build command: `npm run build`
     - Publish directory: `out`
   - Click "Deploy site"

3. **Custom Domain (Optional):**
   - In Netlify dashboard, go to "Domain settings"
   - Add your custom domain (e.g., gacounselingcenter.com)
   - Follow DNS configuration instructions

## Local Development

\`\`\`bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm start
\`\`\`

## Tech Stack

- **Framework:** Next.js 15
- **Styling:** Tailwind CSS v4
- **UI Components:** shadcn/ui
- **Deployment:** Netlify (static export)
- **Hosting:** GitHub

## Contact

For questions about the website, contact:
- **Phone:** (678) 231-2031
- **Email:** benneallpc@gmail.com

---

© 2025 Georgia Counseling Center, INC. All Rights Reserved.
