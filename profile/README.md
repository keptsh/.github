<img src="https://raw.githubusercontent.com/keptsh/.github/main/profile/kept-192.png" alt="" width="88" height="88">

# kept

**Open source that doesn't get shut down.**

[Website](https://keptsh.vercel.app) · [Help](https://keptsh.vercel.app/help)

AWS retires services. When it does, everything built on them has to move, usually on someone else's schedule. kept rebuilds those retired services as small, self-hostable, open-source programs: same jobs, similar APIs, running on your own machine, and nobody can switch them off.

Each service is one small Go program with no cloud dependencies. It runs as a single binary or container, is configured with environment variables, and speaks JSON over HTTP.

## Services

| Service | Replaces | Retired |
|---|---|---|
| [transcode](https://github.com/keptsh/transcode) | Amazon Elastic Transcoder | Nov 13, 2025 |
| [watch](https://github.com/keptsh/watch) | Amazon Lookout for Metrics | Oct 10, 2025 |
| [flags](https://github.com/keptsh/flags) | Amazon CloudWatch Evidently | Oct 17, 2025 |
| [rules](https://github.com/keptsh/rules) | AWS IoT Events | May 20, 2026 |
| [button](https://github.com/keptsh/button) | AWS IoT 1-Click | Jan 29, 2025 |
| [inspect](https://github.com/keptsh/inspect) | Amazon Lookout for Vision | Oct 31, 2025 |
| [send](https://github.com/keptsh/send) | Amazon Pinpoint (email) | Oct 30, 2026 |
| [starter](https://github.com/keptsh/starter) | AWS CodeStar | Jul 25, 2024 |
| [kept](https://github.com/keptsh/kept) | — | the gateway, app and Compose file that run them all |

## Quick start

Run every service behind one gateway with Docker Compose:

```sh
mkdir keptsh && cd keptsh
for r in kept transcode watch flags rules button inspect send; do
  git clone https://github.com/keptsh/$r
done
cd kept
cp .env.example .env    # optional: API key, SMTP, webhooks
docker compose up -d --build
```

Then open http://localhost:8080 for the app, where you can manage every service. Each service lives at `http://localhost:8080/<service>/`.

Want only one? Every repo runs on its own with `docker run` or `go run .`; its README shows how.

## Licence

Every kept service is licensed under the **AGPL-3.0**. You can run it, change it and self-host it freely. If you offer a modified version to others over a network, you share your changes too, so kept stays open for everyone.

## Contributing

Bug reports and pull requests are welcome: see [CONTRIBUTING](https://github.com/keptsh/.github/blob/main/CONTRIBUTING.md). Found a security problem? Follow [SECURITY](https://github.com/keptsh/.github/blob/main/SECURITY.md) instead of opening a public issue with the details.

---

If kept saves you a migration, **star the repos and sponsor the project** so it stays maintained.
