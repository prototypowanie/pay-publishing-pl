# AGENTS.md — prototypowanie/pay-publishing-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-publishing-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/publishing.pl/pay-publishing-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
