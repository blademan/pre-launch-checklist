# Pre-launch checklist

One page to run before any client site goes live. Written for design studios and the people who build their sites. Stack-agnostic.

Copy it, adapt it, pass it on to your team. If you want a second pair of eyes on a site before it goes live, see the [pre-launch review](https://unbrandedcode.com/pre-launch-review/) at unbrandedcode.com.

## Backups and rollback

- [ ] Full backup taken, and a restore tested on a separate environment
- [ ] Rollback path agreed: who decides, and how long it takes

## Domain, DNS and SSL

- [ ] Current DNS records exported before any change (A, CNAME, MX, TXT)
- [ ] TTL lowered ahead of the switch
- [ ] Email records (SPF, DKIM, DMARC) verified, not assumed
- [ ] HTTPS valid on every hostname; www and non-www resolve to one

## Redirects and indexing

- [ ] Old URLs mapped to new ones (301) and the list actually tested
- [ ] Noindex removed on production; robots.txt and sitemap checked
- [ ] A 404 page exists and sends people somewhere useful

## Forms and email

- [ ] Every form submitted end to end; the notification reaches the right inbox
- [ ] Transactional email sent from an authenticated sender

## Integrations and tracking

- [ ] Integrations register: each service, its account owner, where credentials live
- [ ] Analytics and consent banner working; no test data left in production

## Access and ownership

- [ ] Admin accounts belong to the client; shared logins removed
- [ ] Staging closed or password-protected after launch

## First week after launch

- [ ] A named owner for week one, with a contact path
- [ ] Uptime alerts on; a check scheduled for day 1, day 3 and day 7
- [ ] A written definition of "done", signed off by the client

## About

Maintained by [Eduards Leimanis](https://github.com/blademan), founder of [UnbrandedCode](https://unbrandedcode.com). I write about this kind of thing in [The Unbranded Stack](https://unbrandedstack.substack.com).

Suggestions welcome: open an issue or a pull request.
