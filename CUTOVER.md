# Shades website production — built Dec 10, 2026
Preview build, old Squarespace site untouched. No DNS, no custom domain, nothing cancelled.

## Publish preview (needs authenticated GitHub browser session)
This VM has no GitHub login (gh: not logged in; SSH blocked). In browser as shadesofhueHP:
create public repo `shades-of-hue-website`, upload CONTENTS of this folder (not CUTOVER.md if unwanted), Settings > Pages > deploy from main/root. Expected preview: https://shadesofhuehp.github.io/shades-of-hue-website/ (verify, do not assume). Test phone before sharing.

## At DNS cutover (after Israel, Jan 2027)
1. Sarah verifies Formspree (shadesofhueofficial@gmail.com); replace mailto form handler with endpoint, test submission arrives.
2. Remove preview `<meta name="robots" content="noindex">`, restore index,follow; robots.txt Allow all + sitemap.
3. Screenshot Squarespace DNS panel first. Keep domain auto-renew ON.
4. GitHub custom domain www.shades-of-hue.com first, then Squarespace DNS: four GitHub A records + www CNAME shadesofhuehp.github.io. Touch no MX/TXT.
5. Verify cellular, HTTPS, form, Calendly, old paths. Enforce HTTPS.
6. Stable a few days: turn OFF $192 website auto-renew only.
Full plan: ~/workspace/research_notes/shades-website-golive-dec10/plan.md
