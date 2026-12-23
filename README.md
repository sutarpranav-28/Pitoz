# PITOZ — AI & Automation
Responsive, dependency-free website for an automation agency, with the supplied PITOZ logo.

## Deploy on Vercel
1. Extract the ZIP. Open the `pitoz-website` folder.
2. Create a GitHub repository, then upload or commit the contents of this folder at the repository root (index.html, styles.css, script.js, assets/, api/, vercel.json, etc.).
3. In Vercel, create a New Project and import that repository. Framework Preset: **Other**. Set root to the directory containing index.html and api/. Leave build command empty and output directory at its default (project root). Deploy.
4. To send enquiries, create a Resend account, add and verify your sending domain, and create an API key. In Vercel Project Settings → Environment Variables, add the following for Production (and Preview as desired):
   - RESEND_API_KEY — private Resend API key.
   - CONTACT_FROM — verified sender, e.g. PITOZ <hello@your-domain.example>.
   - CONTACT_TO — your actual agency enquiry inbox.
5. Redeploy to apply environment variables and submit a test enquiry. Confirm it arrives in your inbox. Until configured, the form reports that it has not been sent and offers a downloadable summary.
6. Optional: add your domain under Vercel Project Settings → Domains and follow Vercel's verification instructions.

## Local preview
Open index.html in a browser; or run `python3 -m http.server 8000` in this directory and visit http://localhost:8000. The interactive demos work without internet. To test the actual serverless enquiry handler, use the Vercel CLI (`npx vercel dev`) with your environment variables. Do not commit secrets.

## What is real?
- All page navigation, responsive menu, the scripted business demo, FAQs, solution selection, enquiry validation and downloadable enquiry summary work.
- The demo uses predefined sample replies, not an actual language model, hotel inventory, appointment calendar or WhatsApp integration.
- The optional serverless endpoint sends enquiry emails using Resend only when configured.
- Tech names describe intended integrations, not official partnerships.
- No client testimonials, business results or customer metrics are claimed.

## Before going live
Add your actual registered business details, contact details, privacy notice and applicable legal terms. Confirm that the advertised services match your offering. Add production anti-spam controls (e.g. server-side CAPTCHA and durable rate limiting) before promoting the public form. Check accessibility, performance and email delivery on your deployed domain. Update metadata, domain and canonical URLs once known.
