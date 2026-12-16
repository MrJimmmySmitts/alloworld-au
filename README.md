# alloworld-au

Sends visitors from `alloworld.au` (and `www.alloworld.au`) on to AlloWorld's site,
<https://alloworld.com.au>, over HTTPS, keeping the page asked for:
`alloworld.au/support/` opens `alloworld.com.au/support/`.

GitHub Pages serves it at `alloworld.au` (the `CNAME` file), with its own certificate,
so the domain needs no forwarding at the registrar. The site itself is
[alloworld-site](https://github.com/MrJimmmySmitts/alloworld-site).

The DNS for `alloworld.au` (at VentraIP): four `A` records for the bare domain
(185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153), a `CNAME`
sending `www` to `mrjimmmysmitts.github.io`, and the `TXT` record that verifies the
domain in the GitHub account.

`index.html` answers the domain's front page and `404.html` every other path; both
are the same page.

© 2026 AlloWorld (ABN 74 158 953 936), all rights reserved.
