ATHIRA R PORTFOLIO — DEPLOYMENT GUIDE

1. Extract this ZIP.
2. Replace YOUR-VERCEL-DOMAIN.vercel.app in:
   - index.html (canonical URL and Open Graph image URL)
   - sitemap.xml
   - robots.txt
3. Push the folder contents to a GitHub repository.
4. In Vercel, choose Add New -> Project, import the repository, and deploy.
   Framework preset: Other. Build command: leave empty. Output directory: . (root).
5. After deployment, open https://YOUR-VERCEL-DOMAIN.vercel.app and check the site.
6. In Google Search Console, add a URL-prefix property using the deployed HTTPS URL.
   Verify with the HTML tag method if needed: add Google's verification meta tag inside <head> in index.html.
7. Submit https://YOUR-VERCEL-DOMAIN.vercel.app/sitemap.xml in Search Console.
8. Use URL Inspection for the homepage and request indexing.

CONTACT FORM:
The form opens the visitor's email app using mailto. It does not send mail silently or store messages.
For a true website form, connect a form service or backend later.

DOWNLOADS INCLUDED:
- assets/athira-resume.pdf
- assets/lecturer-experience-certificate.jpg

IMPORTANT CONTENT CHECK:
The uploaded resume says current employment is Client Partner - US Medical Billing at Access Healthcare from 3 Nov 2025 to present. The uploaded APT certificate says part-time Lecturer from March 2024 to May 2025, teaching C, C++, Java and Python. Confirm these dates and role descriptions before publishing.
