# Yashi Kulshresth — Portfolio

A responsive, immersive personal portfolio built with plain HTML, CSS and JavaScript. It is ready for free GitHub Pages hosting.

## Files
- `index.html` — portfolio content and structure
- `style.css` — responsive visual design
- `script.js` — scroll reveals and mobile navigation
- `assets/Yashi-Kulshresth-CV.pdf` — supplied CV used by the Download CV button

## Publish with GitHub Pages
1. Create a **public** repository named `YOUR-GITHUB-USERNAME.github.io`.
2. Upload all files and folders from this project (keep the `assets` folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. In **Custom domain**, enter `yashikulshresth.cv` and Save.
6. At your domain registrar, configure these DNS records:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | YOUR-GITHUB-USERNAME.github.io |

7. Wait for DNS verification in GitHub Pages, then enable **Enforce HTTPS**.

Do not remove existing mail-related MX/TXT records if you use email on this domain. Remove only conflicting website records for `@` or `www`.

## Before publishing
- Confirm the email address and phone number shown on the site.
- Add the correct GitHub and LinkedIn profile URLs if you want them linked. They were not included as clickable URLs in the supplied CV, so this version does not guess them.
- The CV PDF is included as provided.
