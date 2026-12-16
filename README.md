# janiceparenting.com

The Janice Parenting website, moved off Squarespace. It's plain HTML and CSS with no build step: edit a file, push,
and it's live.

| File | Page |
|---|---|
| `index.html` | Home (`/`) |
| `services.html` | Services (`/services`) |
| `contact.html` | Contact form (`/contact`) |
| `404.html` | Page not found |
| `style.css` | All the styling (colours and fonts are at the top) |
| `images/` | Every picture, downloaded from the old site |
| `_redirects` | Sends the old Squarespace addresses (`/home`, `/contact-form`, ...) to the new ones |

To preview it locally: `python3 -m http.server`, then open http://localhost:8000.

## What changed from the Squarespace site

- **Same words, pictures and look**: the Home and Services text is copied word for word. The headings use Crimson Pro,
  a free font close to Squarespace's Adonis (that one is licensed only on Squarespace).
- **Dropped two unused template pages**: "Our approach" (still Squarespace's sample text, with a made-up "Clove"
  testimonial and placeholder FAQs) and "Get started" (an empty booking page). Neither was in the menu. Their old
  addresses redirect.
- **Contact form**: there's no server, so pressing Send opens the visitor's email app with the message already
  addressed to info@janiceparenting.com. A form that sends without the email app needs a form service
  (e.g. Formspree) or a Cloudflare Pages Function. Either can be added later.

## Hosting it (free): Cloudflare Pages

1. In Cloudflare (free account): **Workers & Pages → Create → Pages → Connect to Git**, pick this repository, branch
   `main`. Leave the build command empty and the output directory as `/`. It's published at
   `janice-parenting.pages.dev`; check it there first.
2. **Custom domains → Add** `janiceparenting.com` and `www.janiceparenting.com`.

## Moving the domain off Squarespace, without breaking email

The domain is registered through Squarespace and paid through **2027-12-31**. Its email runs on **Google Workspace**
(the MX records point to `aspmx.l.google.com`), and those records must come along.

1. Add the site to Cloudflare (Add a site → `janiceparenting.com`, Free plan). Before going further, check that the
   imported DNS has **all five Google MX records** (`aspmx.l.google.com` priority 1, `alt1`/`alt2` priority 5,
   `alt3`/`alt4` priority 10) and any TXT records (SPF `v=spf1 include:_spf.google.com ~all`, Google's DKIM and
   site-verification records). Copy any that are missing from Squarespace's DNS settings.
2. Delete the Squarespace A records (`198.185.159.x`, `198.49.23.x`) and the `www → ext-sq.squarespace.com` CNAME.
   Step 2 of the hosting section replaces them.
3. In Squarespace → Domains → janiceparenting.com, switch the nameservers to the two Cloudflare gives you.
4. Once the site loads from Cloudflare and email still arrives, turn off auto-renew for the **website** subscription
   before Dec 30, 2026. Keep the **domain** until you move it, or transfer it to Cloudflare Registrar (at cost, about
   $10 a year): unlock it and get the transfer code in Squarespace, then start the transfer in Cloudflare.
