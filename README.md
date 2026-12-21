# Shannuinfinitytech website

A responsive static business website built with HTML, CSS and vanilla JavaScript.

## Files
- `index.html` — homepage and Netlify contact form
- `styles.css` — responsive styling
- `script.js` — mobile navigation and current year
- `success.html` — form confirmation page

## Before publishing
1. Replace `hello@shannuinfinitytech.com` in `index.html` with your real business email (or change it once you have one).
2. Review the service descriptions and company claims so they accurately represent your business.
3. The contact form uses Netlify Forms. It will be processed after the site is deployed to Netlify and form detection is enabled. Submit a test enquiry after deployment and check the Netlify dashboard's Forms area.
4. This is a static site. It does not include a database, user accounts or a backend.

## Deploy to Netlify (free plan)
1. Create/sign in to GitHub at https://github.com.
2. Create a new public repository named `shannuinfinitytech-website`.
3. Upload all files in this folder to the repository root (not the containing folder).
4. Create/sign in to Netlify at https://app.netlify.com.
5. Choose **Add new site** → **Import an existing project** → **GitHub**.
6. Authorise Netlify, select `shannuinfinitytech-website`, and deploy.
7. Build command: leave blank. Publish directory: `.` (the repository root).
8. After deployment, open the generated `*.netlify.app` address. In Netlify, check **Forms** and enable form detection if prompted, then redeploy if required.
9. Submit a test contact form and confirm it appears in Netlify Forms.

## Keep it free
Use the free Netlify subdomain. A custom domain is optional and usually costs money. Free-plan limits and features can change, so check Netlify's current pricing before relying on a particular allowance.
