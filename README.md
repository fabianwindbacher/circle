# Circle

A yearly life plan drawn as concentric rings: a purpose in the centre, then values, aspirations, goals and initiatives. Review it during the year, tick things off, and carry what's unfinished into next year.

## What it does

- **Automatic radial layout.** You edit the content; Circle keeps the structure. Every ring is one level, every value gets its own slice and colour.
- **Keyboard-first editing.** `Tab` adds inside, `Enter` adds next to, `Space` ticks off, typing renames, arrows navigate, `Ctrl+Z` undoes. Drag a card onto another to move it; `Shift`-drag to link it to a second goal it also serves.
- **Priorities.** Mark any card except the centre as a priority with `*` or the button in its details. It gets a gold outline and a star on the map, in the outline and in the exported poster.
- **Three kinds of goal.** Milestones (done or not), numbers with a target, and habits scored by consistency.
- **Reviews.** Quarterly check-ins walk through every goal. The year-end review then moves inward: you reflect on each value and finally on the year as a whole, and finish with your year in numbers. Notes are stored per card as you type. You can continue a review you stopped, or add reflections to one you already finished.
- **Next year.** Starts a new plan from the current one, carrying over unfinished items and habits.
- **draw.io import.** Reads the structure of an existing `.drawio` mind map, including arrows that weren't attached, and lays it out in rings.
- **Print.** *Print or save as PDF* (or `Ctrl+P`) fits the whole plan on one landscape page, light even in dark mode, with your purpose in the middle and the branches running left and right. *Print goal checklist* lists every goal to tick off by hand.
- **Export.** An SVG poster or a JSON backup.

## Running it

It's a single static file (`index.html`) with no build step and no dependencies apart from Google Fonts. Open it in a browser, or serve it from any static web server.

It's hosted on GitHub Pages at https://fabianwindbacher.github.io/circle/. Every push to `main` redeploys it.

## Where data is stored

- **Inside claude.ai** (as an Artifact), plans are saved privately to your account and sync across devices.
- **Anywhere else** (a local file or your own server), plans are saved in the browser's `localStorage`. They stay on that one browser and device. Use *Export backup (.json)* to move them, and *Import* to load them elsewhere.

## Deploying behind an existing Caddy (Docker)

Circle runs as its own Compose project. It is reached through a shared Docker network called `web`, so it publishes no ports and leaves the other project's containers alone.

**One-time setup on the server**

1. Point DNS for the subdomain (for example `circle.example.com`) at the server's IP.
2. Create the shared network:
   ```bash
   docker network create web
   ```
3. Start Circle:
   ```bash
   git clone <this repo> circle && cd circle
   docker compose up -d --build
   ```
4. In the **other project**, connect its Caddy service to the network. This is the only change there:
   ```yaml
   services:
     caddy:
       # ...existing config...
       networks: [default, web]

   networks:
     web:
       external: true
   ```
   If the Caddy service already lists `networks:`, add `web` to that list, keep the rest, and declare `web` as external as above.
   Then add a site block to its Caddyfile:
   ```
   circle.example.com {
   	reverse_proxy circle-app:80
   }
   ```
   Apply both with `docker compose up -d caddy` in that project. This recreates only the Caddy container, briefly. Caddy issues the HTTPS certificate on the first request.

**Updating Circle**

```bash
git pull && docker compose up -d --build
```

This never touches the other project. If Circle is down, Caddy returns a 502 for the subdomain only.
