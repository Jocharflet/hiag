# HIAG website

Static site for the Human Intelligence Advocacy Group, served at https://hiag.online through GitHub Pages.

## Pages

- `index.html`: home and mission
- `regulatory-tracker.html`: dated status of AI laws, frameworks, and standards with primary sources. Re-verify each item on schedule, update its "Last verified" date and labels, the summary tables, and add an entry to the "What changed" list near the top. Filters read the data-juris, data-topic and data-status attributes on each section.item; set them for any new item.
- `playbook.html`: The AI Governance Playbook download and license terms (CC BY-NC 4.0)
- `support.html`: voluntary contributions through Ko-fi (https://ko-fi.com/hiagonline) (not tax-deductible)

Shared styles are in `css/style.css`. There is no build step.

## View locally

Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Deploy

GitHub Pages publishes the `main` branch root. The `CNAME` file sets the custom domain to `hiag.online`. DNS is managed at Wix (registrar):

- Apex `@` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `www` CNAME: `jocharflet.github.io`

After DNS resolves, turn on **Enforce HTTPS** in Settings > Pages.

## Open items

- None.
