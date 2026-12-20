# protonmail-bridge-docker

A self-maintained Docker image of [Proton Mail Bridge](https://github.com/ProtonMail/proton-bridge) built from source for **ARM64 (Raspberry Pi)**. Automatically built and pushed to GitHub Container Registry via GitHub Actions whenever a new commit is pushed.

Built for use with [paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) on a Raspberry Pi, but works for any use case that needs headless Proton Mail IMAP/SMTP access in a container.

---

## Why this exists

Proton Mail Bridge has no official ARM64 Docker image. Community images exist but are unmaintained. This repo builds directly from the official Proton Bridge source and tracks the latest upstream release tag in CI.

---

## Requirements

- Raspberry Pi running 64-bit OS (arm64)
- Docker + Docker Compose
- A **paid** Proton Mail plan (Mail Plus, Proton Unlimited, or Business) — Bridge does not work with free accounts

---

## How credentials work

You log in **once**. The bridge stores credentials in a `pass` password store backed by a GPG key, both of which live in the Docker volume mounted at `/root`. As long as that volume is not deleted, the bridge authenticates automatically on every restart — including after Pi reboots or image updates.

You only need to re-run the login (`init`) if you:
- Delete the volume
- Change your Proton Mail password
- Revoke bridge sessions from the Proton web UI

---

## Setup

### 1. Pull the image

```bash
docker pull ghcr.io/YOURREPO/protonmail-bridge-docker:latest
```

If the package is private, log in to GHCR first (one-time):
```bash
echo YOUR_GITHUB_PAT | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```
Create a PAT at: GitHub → Settings → Developer settings → Personal access tokens → with `read:packages` scope.

---

### 2. Log in to Proton Mail (one-time only)

```bash
docker run --rm -it \
  -v protonmail-data:/root \
  ghcr.io/YOURREPO/protonmail-bridge-docker:latest init
```

If you use Docker Compose for `init`, make sure a TTY is allocated or Bridge will exit with `EOF`:

```bash
docker compose run --rm --service-ports -it protonmail-bridge init
```

If your Compose plugin does not support `-it` on `run`, add this to the service:

```yaml
stdin_open: true
tty: true
```

This drops you into the Proton Bridge interactive CLI. Run:

```
>>> login
```

Follow the prompts (email, password, 2FA if enabled). When done:

```
>>> info
```

**Copy the generated IMAP/SMTP password** — this is what your mail client or paperless-ngx uses. It is not your Proton account password.

```
>>> exit
```

---

### 3. Add to your docker-compose.yml

```yaml
services:

  protonmail-bridge:
    image: ghcr.io/YOURREPO/protonmail-bridge-docker:latest
    container_name: protonmail-bridge
    restart: unless-stopped
    volumes:
      - protonmail-data:/root

volumes:
  protonmail-data:
```

Start it:

```bash
docker compose up -d
```

---

## Connecting paperless-ngx

Bridge listens only on loopback. A shared Docker network or published ports
do not reach these listeners. For Compose, add `network_mode: "service:protonmail-bridge"`
to the mail client service instead of `networks` or `ports`; publish any required
client UI ports on the namespace owner. In Kubernetes, use a proxy sidecar in
the same pod and expose only the proxy's TLS ports.

For a client sharing Bridge's network namespace, use the port shown by `info`
in the paperless-ngx admin UI under **Mail Accounts**:

| Setting       | Value                                      |
|---------------|--------------------------------------------|
| IMAP server   | `127.0.0.1`                                |
| IMAP port     | `1143` by default                          |
| Username      | `yourname@proton.me`                       |
| Password      | The bridge-generated password from `info`  |
| Security      | STARTTLS                                   |

---

## Updating the image

Whenever you want to pick up a newer version of Proton Bridge upstream, just push a commit to `main` (even a README change). GitHub Actions will rebuild from the latest upstream release tag and push a new `latest` tag to GHCR.

On the Pi, pull and restart:

```bash
docker compose pull
docker compose up -d
```

Your credentials in the volume are untouched by updates.

---

## Rebuilding locally on the Pi

If you want to build directly on the Pi instead of pulling from GHCR:

```bash
git clone https://github.com/YOURREPO/protonmail-bridge-docker.git
cd protonmail-bridge-docker
docker build -t protonmail-bridge:local .
```

Then replace the image name in your `docker-compose.yml` with `protonmail-bridge:local`.

---

## Troubleshooting

**Bridge exits immediately on startup**
Check the logs: `docker logs protonmail-bridge`. Most commonly caused by a missing or corrupted volume. Re-run the `init` step.

**paperless-ngx can't connect**
- Confirm the bridge container is running: `docker ps`
- Check that the client shares Bridge's network namespace or uses a same-pod proxy.
- Verify you're using the bridge-generated password, not your Proton account password
- Try `docker exec -it protonmail-bridge /protonmail/proton-bridge --cli` then `>>> info` to confirm credentials are still valid

**Need to re-authenticate**
```bash
docker run --rm -it \
  -v protonmail-data:/root \
  ghcr.io/YOURREPO/protonmail-bridge-docker:latest init
```

**"Unable to use a TTY" or immediate `EOF` in init mode**
- Cause: `init` was started without an interactive TTY.
- Fix: run with `-it` (`docker run` or `docker compose run`) or set `stdin_open: true` and `tty: true` in Compose.

---

## How it's built

- Source: official [ProtonMail/proton-bridge](https://github.com/ProtonMail/proton-bridge) repository, cloned at the latest upstream release tag in CI (or `master` for local builds without `BRIDGE_VERSION`)
- Build target: `make build-nogui` — compiles the bridge without any Qt/GUI dependencies
- The upstream loopback binding is preserved for both IMAP and SMTP.
- Multi-stage build: Go toolchain and source are discarded, only the compiled binary + runtime libs end up in the final image
- CI: GitHub Actions using a native `ubuntu-24.04-arm` runner (no QEMU emulation)

---

## License

GPL-3.0 — same as upstream [Proton Mail Bridge](https://github.com/ProtonMail/proton-bridge/blob/master/LICENSE).