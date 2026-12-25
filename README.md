ຄັງຮູບພາບ — ວົງວິໄລ ໃສສະທອນ (Vongvilay Saisathone)

Web-based photo gallery and vault deployed at https://photos.saisathomevongvilay.workers.dev/.

Features

Gallery & Search: Responsive grid layout with instant client-side search by photo title or tags.

Lightbox Viewer: Full-screen preview with direct URL copying and a link to open the original file.

Admin Upload Panel: Built-in image compression (JPEG) and password-protected upload/delete via Google Apps Script.

SEO Ready: Configured with canonical, Open Graph tags, JSON-LD ImageGallery schema, sitemap.xml, and robots.txt.

Self-Contained Styling: Uses inline CSS instead of external Tailwind CDN scripts to avoid redirect issues and improve crawler rendering.

Repository Structure

index.html — Single-file frontend (HTML, CSS, JavaScript).

sitemap.xml — XML sitemap for Google Search Console.

robots.txt — Crawler instructions pointing to the sitemap.

google*.html — Google Search Console verification files.

Setup & Deployment

Upload or push changes to the main branch.

Ensure your Cloudflare Worker serves index.html, sitemap.xml, robots.txt, and the Google verification HTML file at the root path without redirecting them.

Submit https://photos.saisathomevongvilay.workers.dev/sitemap.xml in Google Search Console → Sitemaps.

Notes on Image Hosting

Photos fetched from drive.google.com/thumbnail may be blocked by Google Drive's robots.txt during Googlebot crawls.

For best Google Images indexing, consider storing public image assets directly on Cloudflare R2 or another crawler-accessible static host.

Author

ວົງວິໄລ ໃສສະທອນ (Vongvilay Saisathone / วงวิไล ใสสะทอน)
