# Looksmaxxing Health Check

An interactive self-assessment tool for [looksmaxxing.guide](https://looksmaxxing.guide) â€” a 2-minute health check that scores users across 6 areas (sleep, skincare, fitness, diet, grooming, mindset) and generates personalized recommendations with links to relevant guides.

## Use case

The site has strong content but no interactive tools. This drives engagement, increases internal linking, and gives first-time visitors a personalized entry point into the content library. Aligns with the site's harm-reduction editorial stance.

## How it works

1. User answers 6 multiple-choice questions (one per area)
2. Score animates in with a circular progress indicator
3. Breakdown shows relative strengths and weaknesses
4. Priority recommendations link to specific looksmaxxing.guide articles

## Deploy

Single static HTML file. No build step required.

- **Netlify**: drag `index.html` into the deploy UI
- **Vercel**: `vercel --prod`
- **GitHub Pages**: push to a repo, enable Pages from root
- **Cloudflare Pages**: connect the repo, deploy