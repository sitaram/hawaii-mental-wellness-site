# Telehealth psychiatry website

This version is compact, professional, and styled with:

- Bootstrap 5 layout/components
- Bootstrap Icons
- custom dark premium theme

## 1) Configure portal links

In `index.html`, update `siteLinks`:

- `bookConsult`
- `createAccount`
- `portalLogin`
- `startSession`

## 2) Preview locally

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## 3) Recommended hosting (best options)

### Option A (recommended): Netlify

- easiest custom domain setup and SSL
- drag-and-drop deploy from this folder
- point your domain DNS to Netlify

### Option B: Vercel

- excellent performance and global CDN
- simple Git-based deployments

### Option C: GitHub Pages

- free static hosting
- good if you want minimal operations

## 4) Domain connection notes

For `hawaiimentalwellnessllc.com`:

- buy/register first (if not already registered)
- connect domain in your hosting dashboard
- update GoDaddy DNS records to host-provided values
- wait for DNS propagation (typically minutes to 24h)

## 5) Production checklist

- SSL enabled
- privacy policy + telehealth consent pages
- HIPAA-safe intake/contact workflow
- analytics (optional)
