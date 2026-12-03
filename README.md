# nomadicspaces.github.io

Static pages for Nomadic Spaces apps, served by GitHub Pages.

- `/scratchmail/t/#<ticket>`: opens a Scratchmail ticket link. The ticket travels in the part after `#`, which browsers never send to a server. With the app installed, iOS opens the link in the app instead.
- `/scratchmail/privacy/` and `/scratchmail/support/`: Scratchmail's privacy policy and support page (English and Spanish).
- Support: [Issues](https://github.com/nomadicspaces/nomadicspaces.github.io/issues/new?template=scratchmail.yml) with the `scratchmail` template and label. Issues are public.
- `/.well-known/apple-app-site-association`: lets iOS open those links in the app (team EP9GA36X8K).
- `.nojekyll`: serves `.well-known` as is.

No analytics, cookies, or external requests.
