# zizmor container images

[zizmor](https://github.com/woodruffw/zizmor), the static analysis tool for GitHub Actions workflows, packaged as a multi-arch container image. Built from source on Alpine, and rebuilt for every upstream release.

## Usage

```
docker run --rm -v "$PWD:/work" -w /work ghcr.io/its-me/zizmor:latest .
```

To run it in GitHub Actions, use [its-me/action.zizmor](https://github.com/its-me/action.zizmor), which runs zizmor from this image.

## Tags

| Tag | Description |
|-----|-------------|
| `latest` | Latest zizmor release |
| `<version>` | Specific zizmor release (e.g. `1.33.1`) |

## Platforms

`linux/amd64` · `linux/arm64` · `linux/ppc64le`

## Registries

| Registry | Image |
|----------|-------|
| GitHub Container Registry | [`ghcr.io/its-me/zizmor`](https://ghcr.io/its-me/zizmor) |
| Docker Hub | [`1tsme/zizmor`](https://hub.docker.com/r/1tsme/zizmor) |
| Quay.io | [`quay.io/itsme/zizmor`](https://quay.io/repository/itsme/zizmor) |

## How it's built

- A daily check (00:00 UTC) dispatches the release workflow for every stable [zizmor release](https://github.com/woodruffw/zizmor/releases) that has no tag in this repository yet
- The release workflow builds each platform, pushes it by digest to GHCR, assembles a multi-arch manifest, then copies it to Docker Hub and Quay.io
- The repository tag is created once the release is published everywhere, so a failed release is retried by the next check
- `latest` only moves when the built version is the newest upstream release

## License

[MIT](LICENSE)
