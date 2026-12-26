# Website Move Skill for Claude

A free Claude skill that moves a small business website from WordPress.com to Cloudflare's free hosting. Built by [Deuteronix](https://deuteronix.com).

Claude prepares the files and checks each stage. You stay in control of your accounts and approve a preview before anything on your live site changes.

| Skill | What it does |
|---|---|
| **WordPress to Cloudflare** (`wordpress-to-cloudflare`) | Copies your site into plain files, replaces the contact form, gives you a preview, then guides you through the domain switch, optional email forwarding and final checks. Includes a way back at each stage. |

## Is it right for your site?

It suits a site with a few pages that rarely change. It does not suit online shops, customer logins, bookings or a blog you update often.

## What you need

- A Claude plan that supports skills.
- A free Cloudflare account.
- Access to the company where your domain is registered.

## Install

1. Download `wordpress-to-cloudflare.skill` from the [`dist`](dist) folder.
2. Upload the file in the Skills section of Claude's settings. (On work accounts, your organization may control whether you can add skills.)
3. Ask, for example:
   - "Move my WordPress site to Cloudflare."
   - "Is my website a good fit for free hosting?"

You can also read or adapt the instructions directly in [`skills/`](skills).

## Read more

[Case study: free website hosting with Cloudflare](https://deuteronix.com/2026/12/25/free-website-hosting-cloudflare-case-study/)

## Disclaimer

Changing DNS can take a website or email offline. Keep your old hosting active until the final check passes. Cloudflare's menus, limits and prices can change. This project is not affiliated with Cloudflare, WordPress.com or Web3Forms.

## License

MIT. See [LICENSE](LICENSE).
