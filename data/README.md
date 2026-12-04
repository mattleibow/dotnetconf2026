# Conference data

An offline snapshot of [.NET Conf 2026 Community Edition South Africa](https://cptmsdug.dev/dotnet-conf-2026.html), held in Durban, Cape Town and Bloemfontein. The app is built from this folder, so the demo doesn't need the website.

```text
conference/
  conference.json      # structure and links: cities, agenda, speakers, venues, sponsors
  sessions/{id}.md
  speakers/{id}.md     # plus {id}.png or {id}.jpg
  venues/{id}.md       # plus image
  sponsors/{id}.md     # plus logo
```

## conference.json

- `cities`: ID, name, date, venue and registration link (`null` when the website no longer provides one).
- `sessions`: one entry per scheduled session **per city**, so a talk given in two cities has two IDs (such as `durban-…` and `cape-town-…`). Repeated titles within a city receive a start-time and track suffix to keep their IDs unique. Each has `start`/`end` (ISO 8601 with a `+02:00` offset), `track`, `speakerIds`, and `kind` (`session` for talks, `general` for registration, lunch and so on). Each talk in a lightning round is its own session.
- `speakers`: name, tagline, social links, and the cities they speak in.
- `venues`: one per city, with address, latitude/longitude, and map link.
- `sponsors`: tier and the cities they sponsor.

Every entity has a `content` path to its Markdown, and most have an `image` path. Paths are relative to `conference/`.

## Markdown

Each file is an `# H1` with the title or name, then the published abstract, bio or description. There's no front matter; the JSON holds the structured data.

Some files are only a heading, because the website has no text for them (for example, lunch). `hasAbstract` and `hasBio` in the JSON say which ones have text.

## Refreshing

From the repository root, with the .NET 11 SDK:

```sh
dotnet run data/ImportConference.cs
```

It deletes and rewrites `conference/`. Review the changes with `git diff`; if a run fails or the site is down, `git restore data/conference` brings the previous snapshot back.

Completed cities show "Event Completed" instead of a ticket link, so their `registrationUrl` is `null`. Lightning-talk end times use each talk's published duration (`· 15 min`); without one, a talk ends when the next starts.

Venue Markdown is the address followed by any extra venue paragraphs (rooms, speakers' room, parking) and extra links such as the parking entrance. Full-width agenda entries keep non-speaker lines as the `note` (for example `Lecture 4` or `Room 1: Engineering Technology Building (ETB)`), and a `Room 1: …` line also sets the `track`.

Speaker references and biographies use exact name matches first, then a unique case-insensitive contains match (in either direction) to tolerate differences such as a `Dr` prefix. Contains matches are logged; ambiguous matches stop the import.

The site has one AVIF logo, which the importer converts to PNG using macOS `sips`, so refresh on a Mac. The snapshot itself works everywhere.
