# Claude Counter

A minimal browser extension that shows token count, cache timer, and usage bars on claude.ai.

![Claude Counter screenshot](./screenshot.png)

## Features

- **Token count** — Approximate token count for the current conversation, with a mini progress bar against the 200k context limit
- **Cache timer** — Countdown showing how long the conversation remains cached (cheaper to continue)
- **Usage bars** — Session (5-hour) and weekly (7-day) usage from Claude's native API, with progress bars and reset countdowns (more accurate than the rounded /usage page)

## Installation

**Chrome / Edge / Chromium**

1. Download [`claude-counter-0.4.2.zip`](../../releases/download/v0.4.2/claude-counter-0.4.2.zip)
2. Go to `chrome://extensions` and enable **Developer mode**
3. Drag and drop the zip onto the page

**Firefox**

1. Download [`claude-counter-0.4.2.xpi`](../../releases/download/v0.4.2/claude-counter-0.4.2.xpi)
2. Drag it into any Firefox window and click **Add**

**Userscript**

1. Install the userscript from [`claude-counter.user.js`](./userscript/claude-counter.user.js)

## How it works

- Intercepts Claude's API responses to read conversation data and usage info
- Uses a vendored tokenizer (`o200k_base`) for approximate token counting
- Uses Claude’s `/usage` plus live SSE `message_limit` data; the SSE provides exact, unrounded utilization fractions, so the progress bars are more accurate than the rounded percentages shown on Claude’s native /usage page
- Watches for DOM changes to inject UI elements as you navigate

## Privacy

- All data stays local — no external servers, no tracking
- Reads your `lastActiveOrg` cookie to query Claude's `/usage` endpoint
- Makes requests only to `claude.ai`

## Credits

- Token counting via [gpt-tokenizer](https://github.com/niieani/gpt-tokenizer) (MIT)
- Inspired by [Claude Usage Tracker](https://github.com/lugia19/Claude-Usage-Extension) by lugia19

## License

MIT


## Release Checklist

For maintainers — steps to cut a new release.

### Pre-Release
- [ ] All merged PRs have CHANGELOG entry
- [ ] GitHub Actions green on `main`
- [ ] `./mvnw clean verify` passes locally
- [ ] Staging env smoke-tested against production-like data

### Tag & Publish
- [ ] Update `pom.xml` version (semver)
- [ ] Update CHANGELOG header with date
- [ ] `git commit -am 'Release v1.3.0' && git tag v1.3.0`
- [ ] `git push && git push --tags`
- [ ] GitHub Release created with auto-generated changelog
- [ ] Docker images pushed and tagged

### Post-Release
- [ ] Announcement in Discord + newsletter
- [ ] Changelog tweet/LinkedIn
- [ ] Update roadmap backlog
- [ ] Celebrate 🎉


## Run with Docker

### Single command
```bash
docker run -d \
  --name claude-counter \
  -p 8080:8080 \
  -e claude-counter_DATABASE_URL=jdbc:sqlite:/data/claude-counter.db \
  -e claude-counter_JWT_SECRET=changeme \
  -v $(pwd)/data:/data \
  barnettashley651/claude-counter:latest
```

### Docker Compose (recommended)
```yaml
version: '3.8'
services:
  claude-counter:
    image: barnettashley651/claude-counter:latest
    environment:
      claude-counter_DATABASE_URL: jdbc:postgresql://db:5432/claude-counter
      claude-counter_JWT_SECRET: secret
    ports: ["8080:8080"]
    depends_on: [db]
  db:
    image: postgres:16
    environment: { POSTGRES_PASSWORD: secret }
    volumes: [pgdata:/var/lib/postgresql/data]
volumes: { pgdata: }
```

```bash
docker compose up -d
```
