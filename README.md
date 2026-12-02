# Northstar Client Portal CRM

A responsive, frontend-only Client Portal CRM built with HTML5, CSS3 and vanilla JavaScript for the Data Alcott Systems web development internship task (WD-CRM-006).

## Run locally
1. Download and extract the project.
2. Open `index.html` in a modern browser. No installation, build step, database or server is required.
3. Use the demo login details below.

## Demo access
- Client: `client@northstar.demo` / `demo1234` (choose **Client**)
- Administrator: `admin@northstar.demo` / `demo1234` (choose **Administrator**)

The demo login is intentionally frontend-only. It is not secure authentication and must not be used for real client data.

## Features
- Client dashboard with overview metrics, activity feed, project progress chart and quick actions
- Role-based client and admin views
- Profile management saved in browser localStorage
- Project tracking with status, owner, due date and progress
- Document centre with file selection and locally stored file metadata
- Support ticket creation and admin resolution workflow
- Invoice list, totals and printable invoice view
- Messaging interface with locally persisted demo messages
- Responsive layout for desktop, tablet and mobile

## Technology
- HTML5 for semantic page structure
- CSS3 for layout, responsive styling and visual components
- Vanilla JavaScript for rendering, event handling and demo data
- `localStorage` for persistence in the current browser

## Important demo limitations
This project follows the assignment's no-database/frontend-only requirement. Data is stored only in the browser's localStorage. Document upload stores file metadata (not file bytes); the download action creates a demo record, not the original uploaded file. Login is a role-selection demonstration, not production-grade authentication. Invoices and messages are sample data.

## Deployment
- **GitHub Pages:** Create a public repository, upload the contents of this folder, then go to Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
- **Netlify:** Drag the extracted project folder into Netlify Drop, or connect the GitHub repository.
- **Vercel:** Import the repository as a static project; no build command is required and the output directory is `.`.

## Suggested Git commands
```bash
git init
git add .
git commit -m "Initial client portal CRM"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/client-portal-crm.git
git push -u origin main
```

## Suggested screenshots for submission
Capture these screens at desktop width (around 1440px) and one mobile width (around 390px):
1. Client dashboard
2. Admin dashboard (sign out, select Administrator)
3. Projects page
4. Documents page
5. Mobile dashboard (browser responsive/device mode)

## Internship submission checklist
- [ ] Push the source code to a public GitHub repository
- [ ] Add screenshots to a `screenshots/` folder
- [ ] Complete and export the project report
- [ ] Record a 3–5 minute walkthrough and upload it as Public or Unlisted on YouTube
- [ ] Deploy the site to GitHub Pages, Netlify or Vercel
- [ ] Test the live link on desktop and mobile
