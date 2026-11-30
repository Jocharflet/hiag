# HIAG website

Static site for the Human Intelligence Advocacy Group, served at https://hiag.online through GitHub Pages.

## Pages

- `index.html`: home and mission
- `playbook.html`: The AI Governance Playbook download and license terms (CC BY-NC 4.0)
- `support.html`: voluntary contributions through Ko-fi (not tax-deductible)

Shared styles are in `css/style.css`. There is no build step.

## View locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Deploy

GitHub Pages publishes the `main` branch root. The `CNAME` file sets the custom domain to `hiag.online`. DNS is managed at Wix (registrar):

- Apex `@` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `www` CNAME: `jocharflet.github.io`

After DNS resolves, turn on **Enforce HTTPS** in Settings > Pages.

## Open items

- Replace the Ko-fi placeholder link in `support.html`.
- Add the final playbook PDF to `downloads/` and update the link in `playbook.html`.
