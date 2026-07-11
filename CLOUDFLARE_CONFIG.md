# Cloudflare Configuration Guide

## Current Setup (Maintenance Mode)

### DNS Record
- **Type:** CNAME
- **Name:** maintenance
- **Target:** msfx07.github.io
- **Proxy Status:** Proxied (orange cloud)
- **TTL:** Auto

### Page Rules

**Rule 1: Redirect root domain**
- **URL:** `sandbox99.cc/*`
- **Setting:** Forwarding URL, 301 Permanent Redirect
- **Destination:** `https://maintenance.sandbox99.cc/$1`

**Rule 2: Redirect www subdomain**
- **URL:** `www.sandbox99.cc/*`
- **Setting:** Forwarding URL, 301 Permanent Redirect
- **Destination:** `https://maintenance.sandbox99.cc/$1`

---

## Revert Procedure (Restore Main Site)

When maintenance is complete and you want to restore sandbox99.cc:

### Step 1: Delete Page Rules
1. Go to Cloudflare Dashboard → Rules → Page Rules
2. **Delete** both page rules listed above
3. Wait ~30 seconds for rules to propagate

### Step 2: Verify Main Site
- Visit `https://sandbox99.cc` — should now load your main site
- Visit `https://www.sandbox99.cc` — should also load main site

### Step 3: Optional Cleanup
- **Keep** the `maintenance` CNAME record if you plan to use it again in the future
- **Delete** the `maintenance` CNAME record if you no longer need the maintenance subdomain

---

## Quick Reference

| Action | What to Do |
|--------|-----------|
| **Enable maintenance mode** | Create 2 page rules (see above) |
| **Disable maintenance mode** | Delete the 2 page rules |
| **Check maintenance page** | Visit `https://maintenance.sandbox99.cc` |
| **GitHub repo** | https://github.com/msfx07/sandbox99-maintenance |

---

## Notes

- The maintenance page is hosted on GitHub Pages
- SSL is handled by Cloudflare (proxy enabled)
- Analytics tracker: `https://analytics.sandbox99.cc/static/analitika.js`
- Accent color: `#3fb950` (matches sandbox99.cc green)
- Expected downtime displayed: 8-12 hours

---

## Emergency Contact

If something breaks:
- GitHub repo: https://github.com/msfx07/sandbox99-maintenance
- Edit files locally and push to update the page
- GitHub Pages deploys automatically within 1-2 minutes
