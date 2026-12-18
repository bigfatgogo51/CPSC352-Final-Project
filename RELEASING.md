# How to publish a signed release of `hello`

Releases are built and signed automatically by GitHub Actions. You only push a
**signed version tag**. A tag that is unsigned, or signed by a key that is not
on the trusted list, is rejected and nothing is published.

## One-time setup

1. Install [Git for Windows](https://git-scm.com/download/win) (includes GnuPG
   and Git Bash). On macOS: `brew install git gnupg`. On Linux: `sudo apt install git gnupg`.
   Run every command below in **Git Bash** (Windows) or your normal terminal.

2. Create your signing key. Use the same email as your GitHub account, and
   pick a passphrase you will remember (store it in a password manager):

   ```bash
   gpg --quick-gen-key "Your Name <you@example.com>" ed25519 sign 1y
   ```

3. Tell Git to sign with it:

   ```bash
   MYEMAIL="you@example.com"
   FPR=$(gpg --list-secret-keys --with-colons "$MYEMAIL" | awk -F: '/^fpr/{print $10; exit}')
   git config --global user.signingkey "$FPR"
   git config --global gpg.format openpgp
   git config --global user.email "$MYEMAIL"
   ```

4. Export your public key and send it to the repository admin:

   ```bash
   gpg --armor --export "$MYEMAIL" > keys/<yourname>.asc
   ```

   The admin adds it to the `TRUSTED_DEVELOPER_KEYS` repository variable.
   Your tags are rejected until this is done.

## Publishing a release

1. Update your copy of `main`:

   ```bash
   git checkout main
   git pull
   ```

2. Create a signed tag with the next version number (`vMAJOR.MINOR.PATCH`):

   ```bash
   git tag -s v1.0.1 -m "Release v1.0.1"
   ```

3. Check the signature. It must say `Good signature`:

   ```bash
   git verify-tag v1.0.1
   ```

4. Push only the tag:

   ```bash
   git push origin v1.0.1
   ```

5. Open the repository's **Actions** tab and watch the **Signed Release** run.
   When it is green, the release appears under **Releases** with `hello`,
   `SHA256SUMS` and `SHA256SUMS.asc`.

## If the workflow fails

| Failed step | Likely cause | Fix |
| --- | --- | --- |
| Verify the tag signature | Tag unsigned, or your key is not trusted yet | Delete the tag (below), make sure your key was added, re-tag with `git tag -s` |
| Sign SHA256SUMS | Release key secrets are wrong | Contact the repository admin |
| Publish the GitHub release: "already exists" | The job was re-run after it already succeeded | Nothing to fix; the release is already published |

Delete a bad tag:

```bash
git push origin --delete v1.0.1
git tag -d v1.0.1
```

## Verifying a release (for users)

Release signing key fingerprint. Check it matches before trusting any release:

```
1330 3916 FB7E 5FB6 CF2C  B178 E6DB 95E3 47F9 9E0F
```

```bash
gpg --import release-signing-key.asc
gpg --fingerprint release@cpsc352.example
gpg --verify SHA256SUMS.asc SHA256SUMS   # expect: Good signature
sha256sum -c SHA256SUMS                  # expect: hello: OK
```

## Rules

- Never share your private key or commit any file containing `PRIVATE KEY`.
- Never reuse or delete a version number that has been published.