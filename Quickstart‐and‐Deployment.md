# Quickstart and Deployment

## Docker (GHCR, `linux/amd64` + `linux/arm64`)
Non-loopback binds (`0.0.0.0:9000` inside a container) refuse default dev credentials. Supply explicit keys:

```sh
docker run -d --name s3-hive -p 9000:9000 -v s3hive-data:/data \
  -e S3_HIVE_ACCESS_KEY=my-access-key \
  -e S3_HIVE_SECRET_KEY=my-secret-key \
  -e S3_HIVE_CLUSTER_SECRET=my-cluster-secret \
  -e S3_HIVE_WEB_PASSCODE=my-web-passcode \
  ghcr.io/samarthmahendraneu/s3-hive:latest --virtual-peers 9 --disable-iroh
```

## Cargo & Homebrew
```sh
cargo install --git https://github.com/samarthmahendraneu/s3-hive --locked s3-hive
# or once tap is published:
brew install samarthmahendraneu/tap/s3-hive
```

## macOS Unsigned App Note
If macOS Gatekeeper warns when opening `S3-Hive.app` from GitHub Releases:
```sh
xattr -cr /Applications/S3-Hive.app
```