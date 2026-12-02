BEEJAK — DESIGN & PLANNING STUDIO
Static portfolio website derived from the company-profile PDF supplied by the client.

DEPLOY TO CLOUDFLARE WORKERS / PAGES
1. Upload the CONTENTS of this folder as static assets, or upload the ZIP using your Cloudflare static-assets deploy flow.
2. The index.html, script.js, style.css, projects.json and assets directory must be at the deployment root.
3. If you already have a Worker connected to beejakdesigns.com, publish the new static site to THAT EXISTING WORKER to keep domain routing. Creating a new project does not automatically replace the currently connected Worker.
4. Verify both beejakdesigns.com and www.beejakdesigns.com (if both are connected).

CONTENT
- Beejak company identity and details from pages 1–5, 49–50.
- Project summaries and images drawn from the supplied portfolio pages. Project photos are embedded images extracted from that PDF, including some conceptual renders.
- A contact section using the phone, email, address, and Instagram from PDF page 50.
- No backend, analytics, external database, or paid subscription.
- Project portfolio depends on projects.json loading over HTTP; for local testing use a simple local static server rather than double clicking index.html.

REVIEW BEFORE CLIENT LAUNCH
- Confirm company name and all contact information.
- Confirm permission to publish the photos and clients/projects shown in the company profile.
- Confirm ongoing/completed status and naming with client, particularly 2025 projects.
- Google Fonts and Instagram require internet; core site is otherwise hosted entirely from static files..


OCTOBER 2026 LOGO UPDATE
========================
The real Beejak logo from page one of the provided company profile replaces the
former stylised "b." placeholder mark. The original symbol, BEEJAK lettering,
and DESIGN & PLANNING STUDIO strapline are preserved as artwork from that page.

assets/beejak-logo-vertical.png   — true original stacked lockup for footer
assets/beejak-logo-horizontal.png — adapted arrangement of same original artwork for navigation
assets/beejak-symbol.png          — standalone original symbol, used by loading screen
assets/beejak-favicon.png         — favicon with original symbol

This ZIP can be deployed using the same Cloudflare application/domain configuration.
Do not upload the PDF; its essential published website imagery is already included.
