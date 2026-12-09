# clinicnotifications.co.uk

The web address of Digi Clinic Starter's sending domain. Served by GitHub Pages; every page sends the visitor on to
Digi Clinic's page about these emails.

- Target: `https://www.digiclinic.co.uk/` until DigiClinic's `/emails` page is live (branch `clinicnotifications-page`,
  held until the domain's mailbox reads), then `https://www.digiclinic.co.uk/emails` in `index.html` and `404.html`
  (the refresh, the script and the canonical link).
- DNS is in Wix (the domain is in the owner's Wix account): the bare domain's A and AAAA records point at GitHub Pages,
  `www` is a CNAME to `markpadam.github.io`. Mail records (MX, SPF, DKIM, DMARC) are separate and stay in Wix.
- Why not a Wix redirect domain: Wix keeps the path when it redirects, so the bare domain landed on digiclinic.co.uk's
  home page (9 December 2026). Background: DCM's STARTER.md, "The notifications site".
