# nanobot (Docker image)

Docker image of [HKUDS/nanobot](https://github.com/HKUDS/nanobot), built automatically from upstream releases and published as a public package on GHCR.

```bash
docker pull ghcr.io/sernafa/nanobot:latest
```

## How it works

The [`.github/workflows/build-image.yml`](.github/workflows/build-image.yml) workflow runs **daily** (cron `17 4 * * *`) and can also be triggered manually (`workflow_dispatch`):

1. Resolves the latest stable tag of `HKUDS/nanobot` using `git ls-remote` — no clone, no GitHub API quota.
2. Checks whether `ghcr.io/sernafa/nanobot:<tag>` already exists in GHCR (anonymous manifest query).
3. If it doesn't, builds the image **directly from the remote context** `https://github.com/HKUDS/nanobot.git#<tag>` (BuildKit fetches the source; the upstream repo is never checked out) and publishes it.

## What the image includes

| Parameter | Value |
|---|---|
| Platform | `linux/amd64` |
| `NANOBOT_EXTRAS` | `api,documents,langfuse,pdf` |
| `NANOBOT_CHANNELS` | `email,telegram,websocket,whatsapp` |
| Tags | `v<version>` for every upstream release + `latest` |

To change platforms, channels or extras, edit the *Build and push image* step of the workflow.

## Usage

The image runs `nanobot` as a non-root user (`nanobot`, UID 1000) and exposes ports `18790` (WebUI) and `8765`. Mount a volume for data:

```bash
docker run -d --name nanobot \
  -p 18790:18790 -p 8765:8765 \
  -v nanobot-data:/home/nanobot/.nanobot \
  ghcr.io/sernafa/nanobot:latest
```

For everything else (AI providers, channels, gateway), see the official documentation: <https://nanobot.wiki/>.

## Upstream project

nanobot is developed by [HKUDS](https://github.com/HKUDS) and its contributors.

- GitHub: <https://github.com/HKUDS/nanobot>
- PyPI: <https://pypi.org/project/nanobot-ai/>
- Documentation: <https://nanobot.wiki/>

Please refer to the upstream project for nanobot documentation, configuration, issues, and feature requests.

## License

The Dockerfile, GitHub Actions workflow, documentation, and other original files in this repository are licensed under the [MIT License](LICENSE).

nanobot itself is a separate upstream project licensed under the MIT License. See the [upstream repository](https://github.com/HKUDS/nanobot) for its copyright and license information.

> **Note**: unofficial image maintained by [sernafa](https://github.com/sernafa).
