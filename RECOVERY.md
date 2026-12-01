# INFIGHTSTYLE Fight League website: recovery

Last checked: 2026-11-30. No passwords or keys are written here.

## What it runs on

| Service | Holds | If it is lost |
|---|---|---|
| GitHub `Muaythaishopuk/infightstyle-website` (**public**) | The whole site. GitHub Pages serves it from `main`, root folder. **A push to `main` is live in a minute or two** | The Mac has a full copy |
| The domain `infightstylefightleague.co.uk` | Moved from GoDaddy towards Fasthosts in November 2026 | Its records are listed in `DNS-RECORDS.md` |
| Livemail (Fasthosts) | The league's email | Not part of this site. **Never change the MX record** |
| Mailchimp | Newsletter sending | Its two DKIM records are in `DNS-RECORDS.md` |

No database and no private data. The repository is public, so nothing private may go in it.

## Rebuild from nothing

1. If the repository is lost, make a new public repository from the Mac's copy and push `main`
   (with `CNAME` at the top level).
2. In the repository: Settings, Pages, deploy from `main`, root folder. Custom domain
   `www.infightstylefightleague.co.uk`.
3. Check the domain's DNS against `DNS-RECORDS.md` ("Website"): four A records for `@` and the
   `www` CNAME to `muaythaishopuk.github.io`. Leave every email record alone.
4. When the address shows the site, tick "Enforce HTTPS" in GitHub Pages.
5. Open the site and check the next event and the gallery.

Never practised; about 20 minutes plus DNS waiting time.

## Common problems

| Problem | Likely cause |
|---|---|
| The site shows a 404 | `CNAME` was deleted or renamed, or Pages was switched off |
| An event is in the wrong list | Its date in `events.js` is wrong. Add `?today=YYYY-MM-DD` to the address to test |
| League email stops | Someone changed the MX record |
