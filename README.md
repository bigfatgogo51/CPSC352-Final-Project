# CPSC 352 Final Project: Signed Software Releases

A GitHub repository whose releases are built, checksummed and signed
automatically by GitHub Actions, triggered only by a version tag signed with a
trusted developer key. Anyone can verify that a downloaded release is authentic
and unmodified.

## Group members

| Name | Contributions |
| --- | --- |
| Brandon Li | Repository and workflow setup, GPG key setup, GitHub secrets, testing |
| Alex Alvarez Trujillo | GPG key setup, GitHub secrets, testing |
| Michael Paredes | GPG key setup, GitHub secrets, testing |

## Repository contents

| Path | Purpose |
| --- | --- |
| `hello.cpp` | The program being released |
| `.github/workflows/release.yml` | Release workflow: verify tag, build, checksum, sign, publish |
| `keys/release-signing-key.asc` | Release public key, used by users to verify releases |
| `keys/brandon.asc` | Developer public key (record; the trusted copy is the `TRUSTED_DEVELOPER_KEYS` variable) |
| `keys/alex.asc` | Developer public key (record; the trusted copy is the `TRUSTED_DEVELOPER_KEYS` variable) |
| `keys/michael.asc` | Developer public key (record; the trusted copy is the `TRUSTED_DEVELOPER_KEYS` variable) |
| `RELEASING.md` | Instructions for developers creating new releases |

## How it works

1. A developer signs a version tag (`git tag -s v1.0.0`) and pushes it.
2. The workflow verifies the tag against the trusted developer keys stored in
   the `TRUSTED_DEVELOPER_KEYS` repository variable. An unsigned or untrusted
   tag stops the workflow.
3. It builds `hello` from the tagged commit and writes its SHA-256 hash to
   `SHA256SUMS`.
4. It signs `SHA256SUMS` with the release key, read from the encrypted secrets
   `RELEASE_SIGNING_KEY` and `RELEASE_SIGNING_PASSPHRASE`, producing
   `SHA256SUMS.asc`.
5. It publishes a GitHub release with `hello`, `SHA256SUMS` and `SHA256SUMS.asc`.

## How to run

### Create a release

See [RELEASING.md](RELEASING.md). In short:

```bash
git tag -s v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

### Verify a release

Requires Git Bash (Windows) or any terminal with `gpg` and `sha256sum`.

```bash
BASE=https://github.com/bigfatgogo51/CPSC352-Final-Project
curl -LO $BASE/releases/download/v1.0.0/hello
curl -LO $BASE/releases/download/v1.0.0/SHA256SUMS
curl -LO $BASE/releases/download/v1.0.0/SHA256SUMS.asc
curl -LO https://raw.githubusercontent.com/bigfatgogo51/CPSC352-Final-Project/main/keys/release-signing-key.asc

gpg --import release-signing-key.asc
gpg --fingerprint release@cpsc352.example
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS
```

The fingerprint must be `1330 3916 FB7E 5FB6 CF2C  B178 E6DB 95E3 47F9 9E0F`,
`gpg --verify` must report `Good signature`, and `sha256sum -c` must report
`hello: OK`.

### Repository setup (admins)

Under **Settings → Secrets and variables → Actions**:

| Name | Type | Value |
| --- | --- | --- |
| `RELEASE_SIGNING_KEY` | Secret | ASCII-armored release private key |
| `RELEASE_SIGNING_PASSPHRASE` | Secret | Release key passphrase |
| `TRUSTED_DEVELOPER_KEYS` | Variable | Public keys of developers allowed to release |

## Notes

- Platform: GitHub Actions `ubuntu-latest`. The release artifact is a Linux
  executable.
- Keys: Ed25519 (OpenPGP), one-year expiry.
- The release private key is never committed; it exists only as a GitHub secret.
