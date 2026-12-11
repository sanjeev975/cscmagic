# Project Rules & Safeguards (CLAUDE.md)

## 🚨 CRITICAL LAWS (Never Violate)
1. **Never Remove Functional Code**: You are strictly prohibited from deleting, commenting out, or stripping any core functionality, processing scripts, logic, Firebase integrations, PDF.js/pdf-lib code, or tool features when modifying files.
2. **Design-Only Updates**: When updating styles or themes, modify *only* the CSS, Tailwind classes, or layout wrappers (`<header>`, `<footer>`, containers). Never touch script blocks (`<script>...</script>`) unless explicitly requested.
3. **Bug-Free Guarantee**: Every piece of code provided must be fully tested, syntax-error-free, and operational.
4. **Memory & Tracking**: Maintain complete awareness of edits. Use git commits to track changes so rollbacks are instantaneous if anything fails.

---

## Git & GitHub Management
- **What to Ignore (`.gitignore`)**:
  - Node modules (`node_modules/`), Vercel cache (`.vercel/`), Tailwind CLI tools (`tools/tailwindcss`).
  - Environment files (`.env`, `.env.*`, keys, `.pem`, `credentials.json`, service accounts).
  - OS metadata (`.DS_Store`, `Thumbs.db`).
- **What to Upload**:
  - All source HTML pages (`index.html`, `pdf-cropper.html`, `passport-photo.html`, legal pages, `admin.html`).
  - Client scripts (`app.js`, `ui.js`, `admin.js`, `access.js`, `legal.js`).
  - Serverless functions & backend helpers (`api/`, `lib/`).
  - Configuration files (`vercel.json`, `tailwind.config.js`, `.gitignore`, `CLAUDE.md`).

---

## Admin Panel Security Policy
- **Isolation**: `admin.html` and `api/admin.js` are strictly protected administrative endpoints.
- **Access Control**: They are invisible (returning `404 Not Found`) unless `PAYMENTS_ENABLED=1` and a secure `ADMIN_TOKEN` (24+ characters) are configured.
- **Protection**: Never expose admin tokens in client-side code, public repositories, or client bundles. All administrative verification must remain server-side or token-authenticated via Bearer headers (`api/admin.js`).
