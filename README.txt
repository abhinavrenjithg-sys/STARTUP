NAMEPLATE WEBSITE: HOW TO PUT IT ONLINE

1. Add your contact details
   Open index.html in any text editor and search for:  const CONTACT=
   Fill in your WhatsApp number (country code, digits only, e.g. 919876543210),
   your phone and your email. Then the sign-up form sends enquiries straight to
   your WhatsApp (or email if there is no WhatsApp), and the footer shows them.

2. Host it (free options)
   - Netlify: go to app.netlify.com/drop and drag this whole folder in.
   - Cloudflare Pages or GitHub Pages also work. It is a plain static site,
     no server or database needed.

3. Connect your domain
   In the host's dashboard, add your domain (e.g. yourname.com) and follow the
   DNS steps it shows at your domain registrar. HTTPS is set up automatically.

4. After it is live
   - In index.html, change og:image to the full address, e.g.
     https://yourname.com/assets/pond-day.webp (for nice WhatsApp/Facebook previews).
   - Add the site to Google Search Console and create a Google Business Profile.

Files: index.html (whole page), assets/ (koi 3D model 1.2 MB, pond video 0.9 MB, 2 pond images).
