# Social London Orchestra website — v4 review build

Static HTML and CSS; no build or hosting subscription required. Each page has its own index.html. Shared visual styling is in style.css; images are local assets, deduplicated without recompression. Original user-supplied artwork was retained, except the approved home concert change. The original website is untouched.

## Before switching the domain
- Confirm the contact form destination. The review build opens a drafted email to s.abel@sociallondonorchestra.com (the published sponsorship contact). It is NOT a server-side form, does not automatically send, and no email is sent during testing. A proper form endpoint requires a confirmed destination and provider or an existing email form.
- Verify donation destinations and actual form delivery; no payments were made. Confirm remaining past-concert dates, which have not been guessed. The old site did not provide dates for all entries.
- The YouTube footer link points to the existing concert recording until the official channel URL is confirmed. No unverified channel handle invented.
- Keep Wix active until the temporary GitHub Pages site is approved; keep domain/email DNS unchanged until cutover.
- The privacy page reproduces the existing published June 2026 policy; confirm it still reflects your actual data handling before launch.

## Local preview
Open index.html in a browser, or run `python -m http.server 8000` in this folder and visit http://localhost:8000. Internal links work on GitHub Pages and under a project repository path. On Windows, use the HTML files in the extracted folder or the preview server.
