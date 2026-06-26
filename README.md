# Sub2API FreeBSD Builder

Builds FreeBSD amd64 binaries for [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api).

## Usage

1. Open **Actions**.
2. Run **Build FreeBSD Release**.
3. Enter an upstream tag such as `v0.1.139`, or leave it blank to use the latest upstream release.
4. Download the generated release asset: `sub2api_<version>_freebsd_amd64.tar.gz`.

The scheduled workflow checks upstream every Monday at 02:00 UTC and publishes a new FreeBSD release when the upstream release tag changes.
