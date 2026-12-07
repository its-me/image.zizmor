<!-- zizmor container images: static analysis tool for GitHub Actions workflows -->

# zizmor container images

[zizmor](https://github.com/woodruffw/zizmor), the static analysis tool for GitHub Actions workflows, packaged as a multi-arch container image. Built from source on Alpine, and rebuilt for every upstream release.

Source: [github.com/its-me/image.zizmor](https://github.com/its-me/image.zizmor)

## Usage

```
docker run --rm -v "$PWD:/work" -w /work 1tsme/zizmor:latest .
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

## License

[MIT](https://github.com/its-me/image.zizmor/blob/main/LICENSE)
