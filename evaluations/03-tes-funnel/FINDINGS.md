# Findings

Add your own section below. Copy the template, and don't edit other people's sections. Roll conclusions up into the [scorecard summary](../README.md#summary-fill-in-as-evaluations-complete).

## Template: Name, date

- **Machine / OS / Docker version:**
- **Component version / commit / image tag:**
- **Time spent (vs. time box):**
- **Got as far as:** (step number)

| # | Question | Answer |
|---|---|---|
| Q1 | APIs and versions (from `service-info`) | |
| Q2 | Write-back / DRS input: what worked, exact calls | |
| Q3 | Minutes to first successful call; arm64 or emulation | |
| Q4 | Maintained? Last release; contact | |
| Q5 | Recommendation (use / use with caveats / don't use) | |
| | Auth model | |

**Commands and requests that worked** (paste them; they become the compose file and scripts):

```
```

**Where it broke, and how far you got:**

**API gaps filed:** (links)

## Siddhant Rajhans, December 30, 2026

- **Machine / OS / Docker version:** Linux x86_64 cluster node (Rocky Linux 9.3) without Docker: rootless Podman 4.9.4 under the name `docker`, in a private network without internet, images pulled beforehand
- **Component version / commit / image tag:** Funnel 0.12.3, commit 738ab75a, `funnel-linux-amd64-v0.12.3.tar.gz`
- **Time spent (vs. time box):** scripted, so no by-hand time; steps 2 to 5 ran in under a minute once the software was there
- **Got as far as:** step 5, all of it

| # | Question | Answer |
|---|---|---|
| Q1 | APIs and versions (from `service-info`) | TES 1.1.0 |
| Q2 | Write-back / DRS input: what worked, exact calls | `s3://` input and output through MinIO work. A `drs://` input is accepted at submission, then the task ends in `SYSTEM_ERROR`: "Input download not supported by storage: could not find matching storage system for: drs://localhost:8080/..." The caller has to resolve the object to a signed URL first, which works (see [08](../08-round-trip/FINDINGS.md)) |
| Q3 | Minutes to first successful call; arm64 or emulation | Answers within a second of starting; the hello task finished 0.4 s after submission. The release has native arm64 binaries for Linux and macOS; I ran amd64 |
| Q4 | Maintained? Last release; contact | 0.12.3 on November 9, 2026 (0.11.14 in June), last commit on `develop` November 30. Contact: GitHub issues |
| Q5 | Recommendation (use / use with caveats / don't use) | Use with caveats: turn on its login, and decide who may read task records, because they contain the signed input URLs |
| | Auth model | None in the default config or the kit's. Basic auth and OIDC are available (`Server.BasicAuth`, `Server.OidcAuth`), and `Server.TaskAccess` decides who sees a task, by default everyone; not tried |

**Commands and requests that worked** (paste them; they become the compose file and scripts): the README's. I ran them from its text with two changes for my machine: host networking instead of the `fl-eval` network, and MinIO as root inside its container.

**Where it broke, and how far you got:**

- The install address returned 404, because Funnel's repository no longer has a `main` branch. The README now has the address Funnel documents.
- Funnel runs `docker pull` before every task. For an image that only exists locally that logs an error and costs time (3 seconds per task for `fl-train:dev` on this offline node), then the task runs normally.
- Task containers get a read-only root filesystem and a temporary `/tmp` (`docker run --read-only --tmpfs /tmp`). A training image can only write there and to its declared outputs and volumes, so a cache in the home folder, for example, won't work.

**API gaps filed:** none new; the `drs://` result confirms [#27](https://github.com/ga4gh/gif-project-federated-learning/issues/27).
