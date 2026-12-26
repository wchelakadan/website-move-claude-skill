---
name: wordpress-to-cloudflare
description: Move a small brochure website from WordPress.com (or similar paid hosting) to Cloudflare's free static hosting without losing the domain, email or contact form. Use for cutting website hosting costs, leaving WordPress hosting, or switching a domain to a Cloudflare Worker or Pages site.
---

# Move a small website from WordPress to Cloudflare

Copy a small business website into plain files, host it free on Cloudflare, and switch the domain over with a quick way back. The site owner does the dashboard steps. You prepare the files, give short instructions and check each result.

## Rules

- **Never change the live domain, DNS, nameservers or routes until the owner has seen a preview and said yes.** Uploading a preview is safe. Pointing the domain at it is not.
- **Keep the old hosting active** until the final check passes. It is the way back.
- **Do not break email.** Record the existing mail records before any DNS change. Never change the owner's Google Workspace, Microsoft 365 or other mail account.
- **Never ask for passwords or sign-in codes.** Ask the owner to do the step, or to send a screenshot.
- Give one stage at a time and wait for the result before the next.
- Cloudflare's menus change often. If the owner sees different options, ask for a screenshot, check the current docs (linked at the end) and adapt.

## 1. Check that the site is a good fit

Good fit: a few pages that rarely change, with a contact form at most.

Stop and explain if the site has a shop, customer logins, memberships, bookings, comments, on-site search, or a blog the owner updates often. Those need WordPress or a rebuild, not this move. Also tell the owner that after the move, edits mean changing files and uploading again, because there is no WordPress editor.

Then find out:

1. The domain, and where it is **registered**. This can be a different company from the web host.
2. Whether anyone receives email at the domain.
3. When the hosting plan and the domain registration each renew.
4. Whether they have a Cloudflare account. The free plan is enough.
5. The inbox that should receive contact form messages.

Save the current public DNS answers for the root domain, `www` and `_dmarc`: A, AAAA, CNAME, MX, TXT and NS. Public lookups cannot list every subdomain or mail signing (DKIM) record, so also ask the owner for an export or screenshot of the full DNS list. Note whether DNSSEC is on.

## 2. Build the static copy

Work from the live public pages, or the WordPress connector if there is one. Confirm that the owner has the right to reuse the text, photos and fonts.

Put everything in one folder with `index.html` at its top level:

- Every page, with its original title, description, headings, alt text and social sharing tags.
- Local copies of images, styles and fonts. Nothing should load from the old host.
- Canonical links that use the real domain, so the preview address does not compete in search. Remove any `noindex` tag.
- `404.html`, `robots.txt` and `sitemap.xml`.
- `_redirects`, which sends old addresses to new ones. Include old media addresses. Example:

  ```
  /old-page /new-page 301
  /old-page/ /new-page 301
  /wp-content/uploads/2026/01/* /images/:splat 301
  ```

- `_headers`, for example:

  ```
  /*
    X-Content-Type-Options: nosniff
    Referrer-Policy: strict-origin-when-cross-origin
  ```

Leave out WordPress scripts, trackers the owner does not need, and private files. Everything in the folder becomes public.

### Contact form

WordPress and Jetpack forms stop working off WordPress. Use a form service that accepts a plain HTML form. Web3Forms is one example: its free plan covered 250 messages a month with no file uploads when last checked. Tell the owner that messages pass through that company.

The owner signs up with the inbox that should receive messages and sends you the access key. That key is meant to be visible in the page, so it is not a password.

```html
<form id="contact" action="https://api.web3forms.com/submit" method="post">
  <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY">
  <input type="checkbox" name="botcheck" hidden tabindex="-1" autocomplete="off">
  <label>Name <input name="name" autocomplete="name" required></label>
  <label>Email <input type="email" name="email" autocomplete="email" required></label>
  <label>Message <textarea name="message" required></textarea></label>
  <button type="submit">Send</button>
  <p id="contact-status" role="status"></p>
</form>
<script>
const form = document.getElementById('contact');
form.addEventListener('submit', async (event) => {
  event.preventDefault();
  const status = document.getElementById('contact-status');
  const button = form.querySelector('button');
  button.disabled = true;
  try {
    const response = await fetch(form.action, {
      method: 'POST',
      headers: { Accept: 'application/json' },
      body: new FormData(form),
    });
    const result = await response.json();
    if (!response.ok || !result.success) throw new Error(result.message);
    form.reset();
    status.textContent = 'Thanks, we got your message.';
  } catch (error) {
    status.textContent = 'Sorry, your message could not be sent. Please call us instead.';
  } finally {
    button.disabled = false;
  }
});
</script>
```

### Check before handing over

- Every local link, image, style and font in the pages exists in the folder.
- Nothing still points to the old host, except links the owner wants to keep.
- The pages match the live site at desktop and phone widths.
- No file is over 25 MiB, and there are fewer than 20,000 files (free plan limits when last checked).

Zip the folder's **contents**, so that `index.html` is at the top of the zip and not inside a subfolder.

## 3. Upload a preview

Ask the owner to:

1. Open the [Cloudflare dashboard](https://dash.cloudflare.com), then **Workers & Pages**, then **Create application**.
2. Choose **Upload your static files** (some accounts show **Drag and drop your files**) and add the zip. If it refuses the zip, unzip it and drag in everything inside.
3. Skip any offer to connect a domain.
4. Send you the address it gives.

An address ending in `.workers.dev` is a Worker. One ending in `.pages.dev` is a Pages project. Both serve static files free. **Note which one it is, because stage 5 differs.**

A new address can show a security error for several minutes while its certificate is made. Wait and try again before uploading anything twice.

Check on the preview: every page, images, fonts, an old address from `_redirects`, and a made-up address, which should show your 404 page with status 404. If a made-up address does not show it on a Worker, look at the `not_found_handling` setting.

Then ask the owner to send a **real** message through the form and confirm that it reached the inbox, including the spam folder. A simulated send does not prove delivery.

Ask for a clear yes to the preview replacing the live site. Do not continue without it.

## 4. Move DNS to Cloudflare

Skip this if the domain already uses Cloudflare nameservers. The website stays on the old host during this stage.

1. The owner adds the domain in Cloudflare on the free plan.
2. Compare Cloudflare's imported records with the list from stage 1. The scan can miss some. Add what is missing, above all MX, SPF, DKIM and DMARC.
3. Set the root and `www` records to **DNS only** (grey cloud) for now. Visitors then go straight to the old host, which still has a valid certificate. If these records are proxied before Cloudflare has issued its certificate, secure visits fail and the site looks down.
4. If DNSSEC is on at the registrar, turn it off first and wait for the old DS record to expire. Changing nameservers with it on can make the domain unreachable.
5. At the **registrar**, replace all the old nameservers with the two that Cloudflare gives, copied exactly.
6. Wait until Cloudflare shows the domain as active and the certificate under **SSL/TLS**, **Edge Certificates** as active. This often takes minutes but can take a day.
7. Set the encryption mode to **Full (strict)** if the old host has a valid certificate. **Flexible** can cause endless redirects.
8. Switch the root and `www` records to **Proxied** (orange cloud), and check that both still load the old site securely.

**If the site goes down here**, set the root and `www` records back to DNS only. That is quicker than changing the nameservers back.

Test email in both directions if the domain uses it.

## 5. Switch the site over

Confirm that the owner approved the preview and that the old hosting is still active.

### If it is a Worker: use routes

Routes sit in front of the existing DNS records. No record has to be deleted, and deleting the routes brings the old site back.

1. Open the Worker, then **Settings**, **Domains & Routes**, **Add**, **Route**.
2. Choose the domain's zone and add `example.com/*`.
3. Add a second route, `www.example.com/*`.

- `*.example.com/*` does not cover the root domain, so the root always needs its own route. The wildcard also catches every other proxied subdomain, so prefer `www` when others are in use.
- Do not use `*example.com/*`. It also matches other hostnames that end in the same letters.
- The root and `www` DNS records must exist and stay **Proxied**, or the routes do nothing.
- **Custom Domain** is the other choice. It cannot be added while the hostname has a CNAME record, so it means deleting a record first and has a slower way back.

### If it is a Pages project

Open the project's **Custom domains** and add the root domain and `www`. Cloudflare changes the DNS records, so save the old values first. Restoring them is the way back.

### Check the live site

Check the root and `www`, over http and https: pages, images, an old address, a made-up address and a real form message. Confirm that you are seeing the **new** site, by looking for something only the new version has.

Some visitors can see the old site for up to about two days, because their internet provider remembers the old nameservers. That is expected, and it is why the old hosting stays on.

## 6. Email forwarding (optional)

**Only for a domain with no working mailboxes.** If MX records point to Google, Microsoft or another provider, leave email alone. Cloudflare Email Routing needs the domain's MX records to itself, so turning it on would stop the existing mailboxes.

If the owner only wants, say, `info@` to arrive in an inbox they already have:

1. Look at the TXT records. A domain may have only one SPF record (`v=spf1 …`) and one DMARC record at `_dmarc`. Old hosts often leave duplicates. Show the owner exactly which records to remove and why, and keep the stricter DMARC record. If something still sends mail for the domain, merge its SPF entry instead of deleting it.
2. In Cloudflare, open **Compute**, **Email Service**, **Email Routing**, **Onboard Domain**, and choose the domain.
3. Add the destination inbox and have the owner select the link in the verification email.
4. Create a rule that sends the address to that inbox.
5. Test from a **different** email account. Gmail can hide a message you send to yourself.

This only receives mail. Replies come from the owner's existing address.

## 7. Finish

At least two days after the nameserver change, check the live site again from several public DNS resolvers. When they all reach the new site, tell the owner:

- The old **hosting plan** can end.
- The **domain registration** must not end. If it is with the old host, keep paying for it there or transfer it as a separate job. Check its renewal date, and whether it was free only with the plan.
- Leave the root and `www` DNS records in place. The routes still need them, even though the old host is gone.
- After the old hosting ends, deleting the routes no longer brings the old site back. Keep an export of the old site and a copy of the new files.
- To update the site, change the files and upload a new version to the same Worker or project.

Give the owner a short summary: what moved, what it now costs, where each account is, the renewal dates and what is left to do. Claim a cost saving only from prices they gave you, and a speed gain only if you measured before and after.

## If something goes wrong

| What you see | Likely cause | What to do |
|---|---|---|
| Security error right after the nameserver change | Cloudflare's certificate is not ready | Set root and `www` to DNS only, or wait |
| Security error on a new preview address | Same, for the preview | Wait several minutes |
| Too many redirects | Encryption mode is Flexible | Use Full (strict) |
| Old site still shows after the switch | Cached nameservers, or records not proxied | Check that the records are proxied, then wait up to two days |
| `www` works but the root does not | Only a wildcard route exists | Add `example.com/*` |
| Custom Domain is refused | A CNAME record exists | Use a route |
| Email Routing is refused | Another provider's MX records exist | Stop, because the domain has a mail provider |
| Form says sent, nothing arrives | Wrong key or spam folder | Check both and send a real message |

## Current documentation

- [Workers static assets](https://developers.cloudflare.com/workers/static-assets/) and [limits](https://developers.cloudflare.com/workers/platform/limits/)
- [Routes](https://developers.cloudflare.com/workers/configuration/routing/routes/) and [Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)
- [Change your nameservers](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)
- [Too many redirects](https://developers.cloudflare.com/ssl/troubleshooting/too-many-redirects/)
- [Email Routing domains](https://developers.cloudflare.com/email-service/configuration/domains/)
- [Web3Forms pricing](https://web3forms.com/pricing)
